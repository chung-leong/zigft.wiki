One of the nicest things about programming in Zig is the clean manner by which we can handle 
errors. When we have to interact with a C API though, we lose this nicety. We end up forced to 
program more in a C manner. That's one of the reason why my project, 
[Zigar](https://github.com/chung-leong/zigar), still uses on C for in some parts. The payoff 
from rewriting everything to Zig just hasn't seemed large enough. 

Recently I decided to bite the bullet and get rid of the C stuff. I had just published the Zigft 
library. I know that "Zigifying" a C API can be a lot easier with the help of function transform.

## What is function transform?

Function transform is a way of generating wrapper functions automatically using Zig comptime
programming. Suppose we have an API consisting of functions returning `true` on success and 
`false` on failure. We want functions that return `void` on success and `error.Unexpected` 
on failure. Here's how the transform function would look:

```zig
const std = @import("std");
const fn_transform = @import("zigft/fn-transform.zig");

const Error = error{Unexpected};

fn Translated(comptime FT: type) type {
    var f = @typeInfo(FT).@"fn";
    f.return_type = Error!void;
    f.calling_convention = .auto;
    return @Type(.{ .@"fn" = f });
}

fn translate(comptime func: anytype) Translated(@TypeOf(func)) {
    const NewFn = Translated(@TypeOf(func));
    const ns = struct {
        fn call(args: std.meta.ArgsTuple(NewFn)) Error!void {
            if (!@call(.auto, func, args)) return error.Unexpected;
        }
    };
    return fn_transform.spreadArgs(ns.call, .auto);
}
```

So we start with a function that accepts a 
[ArgsTuple](https://ziglang.org/documentation/0.14.1/std/#std.meta.ArgsTuple) as its only
argument. We give this function to Zigft's `spreadArgs()`, which returns a new function where the
tuple items are spread across the argument list. Here's the code in action:

```zig
extern fn c_do_something(c_uint, c_uint) callconv(.c) bool;
extern fn c_do_something_else(*c_uint, *c_uint, *c_uint) callconv(.c) bool;

const doSomething = translate(c_do_something);
const doSomethingElse = translate(c_do_something_else);

test {
    @compileLog(doSomething);
    @compileLog(doSomethingElse);
}
```
```
Compile Log Output:
@as(fn (c_uint, c_uint) error{Unexpected}!void, (function 'call2'))
@as(fn (*c_uint, *c_uint, *c_uint) error{Unexpected}!void, (function 'call3'))
```

In the example above the new function has the same arguments as the old function, so we can simply
pass `args` to `@call()`. When we change the argument list, we would need to a construct a new
`ArgsTuple`, mapping items from the new tuple to the old.

## Code generation

While comptime allows us to "translate" a function from C to Zig, it is not enough when we want to 
translate a whole API. The immediate problem is that Zig currently does not allow us to attach 
decls to a struct type through `@Type()`. We cannot create a new namespace with callable functions. 
And even if we could, such a solution would be too difficult to use since this new namespace 
would essentially be a mystery box. We need actual code that tells us what functions are available, 
code from which we can generate autodoc.

In addition to a comptime API translator, Zigft provides a code generator. It generates code that 
sets up the translator. It also adjusts naming conventions and produces hints for programmers. 
The rest of this article is going to be about using the code generator. As an exercise, we're going
to Zigify the [Node API](https://nodejs.org/api/n-api.html). You're welcomed to follow along. It's 
the best way to learn how you may make use of the process in your own projects.

## Getting started

Create an empty directory and grab the necessary code from Github:

```sh
mkdir napi
cd napi
git clone https://github.com/nodejs/node-api-headers.git
git clone https://github.com/chung-leong/zigft.git
```

Then add `gen-napi.zig`:

```zig
const std = @import("std");
const api_translator = @import("zigft/api-translator.zig");

pub fn main() !void {
    // create instance of generator
    var gpa: std.heap.DebugAllocator(.{}) = .init;
    var generator: *api_translator.CodeGenerator(.{
        .include_paths = &.{"node-api-headers/include"},
        .header_paths = &.{"node_api.h"},
        .zigft_path = "zigft/",
        .c_error_type = "napi_status",
        .filter_fn = filter,
        .type_name_fn = getTypeName,
        .fn_name_fn = getFnName,
        .enum_name_fn = getEnumName,
        .error_name_fn = getErrorName,
    }) = try .init(gpa.allocator());
    defer generator.deinit();
    // analyze the headers
    try generator.analyze();
    // save translated code to file
    const path = try std.fs.path.resolve(generator.allocator, &.{
        generator.cwd,
        "gen-napi-output.zig",
    });
    var file = try std.fs.createFileAbsolute(path, .{});
    defer file.close();
    var write_buffer: [4096]u8 = undefined;
    var file_writer = output_file.writer(&write_buffer);
    try generator.print(&file_writer.interface);
}

const camelize = api_translator.camelize;
const snakify = api_translator.snakify;
const prefix = "napi_";

fn filter(name: []const u8) bool {
    return std.mem.startsWith(u8, name, prefix);
}

fn getFnName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return camelize(allocator, name, prefix.len, false);
}

fn getTypeName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return camelize(allocator, name, prefix.len, true);
}

fn getEnumName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return snakify(allocator, name, prefix.len);
}

fn getErrorName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return getTypeName(allocator, name);
}
```

The code above represent our initial attempt. Node API is fairly large so we're not going to get
everything right on the first try. Translating it is going to be an incremental process.

`CodeGenerator` is a parameterized type that accepts an option struct. The options for the most
part are self-explanatory. One key option is `c_error_type`, which is the enum type returned by 
the API's functions. In the present case it's 
[napi_status](https://nodejs.org/api/n-api.html#napi_status). The `filter_fn` callback is also
important. Because C has no concept of namespace, we need a way to filter out types and functions
from header files that the API header file includes. Here, we simply look for the `napi_` prefix.

The other callbacks are used to change the names of various things. In Zig, the convention is 
camelCase for functions, CamelCase for types and errors, and snake_case for enum items. Two 
functions are provided to help you make these changes: `camelize()` and `snakify()`.

Callbacks are also available for names of struct fields and function parameters. The convention
for these in C will generally match the one used by Zig, so they're omitted here.

After setting up the code generator, it's just a matter of callings its `analyze()` method to 
process the header file and `print()` to save its output to a file.

## Examining the results

When you open `gen-napi-output.zig`, the first thing you'll notice is the error set derived 
from [napi_status](https://nodejs.org/api/n-api.html#napi_status):

```zig
pub const Error = error{
    InvalidArg,
    ObjectExpected,
    StringExpected,
    NameExpected,
    FunctionExpected,
    NumberExpected,
    BooleanExpected,
    ArrayExpected,
    GenericFailure,
    PendingException,
    Cancelled,
    EscapeCalledTwice,
    HandleScopeMismatch,
    CallbackScopeMismatch,
    QueueFull,
    Closing,
    BigintExpected,
    DateExpected,
    ArraybufferExpected,
    DetachableArraybufferExpected,
    WouldDeadlock,
    NoExternalBuffersAllowed,
    CannotRunJs,
    Unexpected,
};
```

The code generator uses the `enum_is_error_fn` callback to decide whether an enum item represents
an error. The default implementation returns `true` when an item has a non-zero value. Basically,
the first item is assumed to be the one and only positive status, with the rest being errors. 
This is a fairly common scheme.

The API translator is capable of handling scenarios where there're multiple positive statuses.

Scroll down further, you'll see various type definitions. Some of them need adjustments. We'll 
get to that later. Keep scrolling until you see the declaration of `getBoolean()`:

```zig
pub const getBoolean: fn (
    env: Env,
    value: bool,
) Error!Value = c_to_zig.translate("napi_get_boolean", true, false, .{});
```

The [original function](https://nodejs.org/api/n-api.html#napi_get_boolean) has the following 
signature:

```c
napi_status napi_get_boolean(napi_env env, bool value, napi_value* result);
```

In C, we need to provide a pointer for the output value. C APIs oftens employ this convention, 
which isn't very convenient. The translator fixes this. The new function returns the output so 
that instead of this:

```zig
   var args: [2]napi.napi_values = undefined;
   const s1 = napi.napi_get_boolean(env, true, &args[0]);
   if (s1 != napi.napi_ok) return s1;
   const s2 = napi.napi_get_boolean(env, false, &args[1]);
   if (s2 != napi.napi_ok) return s2;
   return foo(&args);
```

We do this:

```zig
    try foo(&.{
        try napi.getBoolean(env, true),
        try napi.getBoolean(env, false),
    });
```

The first argument to `c_to_zig.translate()` is the name of the C function. We use a name here
instead referencing the function directly to allow for late binding.

The second argument, a `bool`, determines whether the new function returns an error union. 
It's usually `true` when the C function returns the type specified by `options.c_error_type`. 
You can make the generator emit `false` here using the `error_union_is_returned_fn` callback
if a particular function is supposed to return a status code. 

The third argument, another `bool`, is only relevant when there're multiple status codes indicating
success. When `true`, the new function will return `void`, discarding the status. The idea here is 
that only a few functions can succeed in multiple ways. You can specify which ones using the 
`status_is_returned_fn` callback.

The fourth argument is a tuple containing the new function's argument types . It's typically empty,
as argument types can be obtained from the translator's global substitution table. If you scroll 
all the way down to the bottom of the file you'll see this table:

```zig
const c_to_zig = api_translator.Translator(.{
    .c_import_ns = c,
    .substitutions = &.{
        .{ .old = ?*anyopaque, .new = *anyopaque },
        .{ .old = ?*c.struct_uv_loop_s, .new = *Anonymous0001 },
        // ...
        .{ .old = c.napi_env, .new = Env },
        // ...
        .{ .old = c.napi_value, .new = Value },
        .{ .old = c.node_api_basic_env, .new = *Anonymous0000 },
        .{ .old = c.node_api_basic_finalize, .new = Finalize },
    },
    .error_scheme = api_translator.BasicErrorScheme(Status, Error, Error.Unexpected),
});
```

Because C enums aren't unique types, they can't be mapped in this fashion. The per-function tuple 
is always used for such arguments: 

```zig
pub const releaseThreadsafeFunction: fn (
    func: ThreadsafeFunction,
    mode: ThreadsafeFunctionReleaseMode,
) Error!void = c_to_zig.translate("napi_release_threadsafe_function", true, false, .{ .@"1" = ThreadsafeFunctionReleaseMode });
```

In the original function, `mode` is simply a `c_uint`. In the new function, it's an enum. That 
allows you specify its value using an enum literal:

```zig
try napi.releaseThreadsafeFunction(func, .release);
```

At the very bottom of the file you'll see a simple sanity check added by the code generator:

```zig
test {
    inline for (comptime std.meta.declarations(@This())) |decl| {
        _ = @field(@This(), decl.name);
    }
}
```

You can run the test using the following command:

```sh
zig test gen-napi-output.zig -Inode-api-headers/include
```

## Improving on the translation

While looking through the substitution table and function listing, you might have noticed that 
some types have "AnonymousXXXX" as their names:

```zig
pub const getLastErrorInfo: fn (
    env: *Anonymous0000,
) Error!*const ExtendedErrorInfo = c_to_zig.translate("napi_get_last_error_info", true, false, .{});
```

This is a sign that our filter function is filtering out types that are actually needed. As it 
turns out, newer types and functions in Node API use the "node_api_" prefix instead of "napi_". 
We need to adjust our code to account for this:

```zig
const prefixes = .{
    "node_api_",
    "napi_",
};

fn filter(name: []const u8) bool {
    return inline for (prefixes) |prefix| {
        if (std.mem.startsWith(u8, name, prefix)) break true;
    } else false;
}

fn getFnName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return inline for (prefixes) |prefix| {
        if (std.mem.startsWith(u8, name, prefix))
            break camelize(allocator, name, prefix.len, false);
    } else name;
}

fn getTypeName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return inline for (prefixes) |prefix| {
        if (std.mem.startsWith(u8, name, prefix))
            break camelize(allocator, name, prefix.len, true);
    } else name;
}

fn getEnumName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return inline for (prefixes) |prefix| {
        if (std.mem.startsWith(u8, name, prefix))
            break snakify(allocator, name, prefix.len);
    } else name;
}

fn getErrorName(allocator: std.mem.Allocator, name: []const u8) ![]const u8 {
    return getTypeName(allocator, name);
}
```

After making the above changes and running the program again, we see that 
[node_api_basic_env](https://nodejs.org/api/n-api.html#node_api_basic_env) is no longer ignored 
and the declaration for `getLastErrorInfo()` has become:

```zig
pub const getLastErrorInfo: fn (
    env: BasicEnv,
) Error!*const ExtendedErrorInfo = c_to_zig.translate("napi_get_last_error_info", true, false, .{});
```

Consistent with the documentation, we also see that `BasicEnv` is simply a variant of `Env`:

```zig
pub const Env = *opaque {};
pub const NogcEnv = *@typeInfo(Env).pointer.child;
pub const BasicEnv = NogcEnv;
```

## Moving everything into @This()

As nearly all Node API functions accept a `napi_env` as their first argument, it'd be more 
convenient if we threat it as these functions' `self` argument. We want to turn them into methods,
in other words. To do this, we add the `c_root_struct` option:

```zig
        .c_root_struct = "napi_env",
```

`napi_env` is actually a pointer to an opaque. The code generator is smart enough to know that 
the target type, namely the opaque, is the type we're referring to. 

After making the change and regenerating the code, we see that `getBoolean()` now accepts 
`*@This()` as its first argument:

```zig
pub const getBoolean: fn (
    env: *@This(),
    value: bool,
) Error!Value = c_to_zig.translate("napi_get_boolean", true, false, .{});
```

So we can call it without specifying the namespace:

```zig
    try foo(&.{
        try env.getBoolean(true),
        try env.getBoolean(false),
    });
```

Variants of `Env` have now become:

```zig
pub const NogcEnv = *@This();
pub const BasicEnv = NogcEnv;
```

While functions that can work in a more limited environment still show that they're different
from other functions in API:

```zig
pub const getLastErrorInfo: fn (
    env: BasicEnv,
) Error!*const ExtendedErrorInfo = c_to_zig.translate("napi_get_last_error_info", true, false, .{});
```

## Redefining enums that actually aren't

So everything is good. Let us now address issues we had noticed earlier. The following enum is 
clearly supposed to be bit-fields. Most of its items have values that are powers of two:

```zig
pub const PropertyAttributes = enum(c_uint) {
    default = 0x0000,
    writable = 0x0001,
    enumerable = 0x0002,
    configurable = 0x0004,
    static = 0x0400,
    default_method = 0x0005,
    default_jsproperty = 0x0007,
    _,
};
```

And this one as well:

```zig
pub const KeyFilter = enum(c_uint) {
    key_all_properties = 0x00,
    key_writable = 0x01,
    key_enumerable = 0x02,
    key_configurable = 0x04,
    key_skip_strings = 0x08,
    key_skip_symbols = 0x10,
    _,
};
```

And its items have the unnecessary "key_" prefix. 

These enums too have items with unwanted prefixes:

```zig
pub const ThreadsafeFunctionReleaseMode = enum(c_uint) {
    tsfn_release,
    tsfn_abort,
    _,
};
pub const ThreadsafeFunctionCallMode = enum(c_uint) {
    tsfn_nonblocking,
    tsfn_blocking,
    _,
};
```

Let us get rid of these first. All we have to do is add them to the list of prefixes:

```zig
const prefixes = .{
    "node_api_",
    "napi_key_",
    "napi_tsfn_",
    "napi_",
};
```

To convert enum types into packed struct, we add a `enum_is_packed_struct_fn` callback:

```zig
        .enum_is_packed_struct_fn = isPackedStruct,
```
```zig
const packed_structs = .{
    "napi_property_descriptor",
    "napi_key_filter",
};

fn isPackedStruct(enum_name: []const u8) bool {
    return inline for (packed_structs) |packed_struct| {
        if (std.mem.eql(u8, enum_name, packed_struct)) break true;
    } else false;
}
```

After these changes `napi_property_attributes` is now translated as follows:

```zig
pub const PropertyAttributes = packed struct(c_uint) {
    writable: bool = false,
    enumerable: bool = false,
    configurable: bool = false,
    _: u7 = 0,
    static: bool = false,
    __: std.meta.Int(.unsigned, @bitSizeOf(c_uint) - 11) = 0,
    
    pub const default: @This() = .{};
    pub const default_method: @This() = .{ .writable = true, .configurable = true };
    pub const default_jsproperty: @This() = .{ .writable = true, .enumerable = true, .configurable = true };
};
```

Items that are power of two become bit-fields while those that are not become constants. And the 
same happens for `napi_key_filter`:

```zig
pub const Filter = packed struct(c_uint) {
    writable: bool = false,
    enumerable: bool = false,
    configurable: bool = false,
    skip_strings: bool = false,
    skip_symbols: bool = false,
    _: std.meta.Int(.unsigned, @bitSizeOf(c_uint) - 5) = 0,
    
    pub const all_properties: @This() = .{};
};
```

## Fixing pointers to many items

Okay, we're almost done. Just a couple more things we need to fix. Our efforts so far have left 
some functions with incorrect pointer types:

```zig
pub const callFunction: fn (
    env: *@This(),
    recv: Value,
    func: Value,
    argc: usize,
    argv: *const Value,
) Error!Value = c_to_zig.translate("napi_call_function", true, false, .{});
```

As there's no distinction between `*` and `[*]` pointers in C, the code generator uses the 
`ptr_is_many_fn` callback to separate the two. By default, pointers are assumed to be single
unless they point to a character type. 

While we could use `ptr_is_many_fn` to change `*const Value` to `[*]const Value`, we're not going 
to do that. Instead, we'll use a different callback, `param_is_slice_len_fn`, to merge `argc` and 
`argv` into a slice pointer. This callback works on a per-function basis and overrides the results 
from `ptr_is_many_fn` (and `ptr_is_null_terminated_fn`).

First, we need to collect the names of functions that we want changed. As Node API is inconsistent 
in argument ordering, we need to divide the functions into two groups: ones where the length comes 
before the pointer and ones where the length comes after:

```zig
const slice_len_before_fns = .{
    "napi_create_external_buffer",
    "napi_create_buffer_copy",
    "napi_call_function",
    "napi_new_instance",
    "napi_make_callback",
};
const slice_len_after_fns = .{
    "napi_create_string_latin1",
    "napi_create_string_utf8",
    "napi_create_string_utf16",
    "napi_create_external_arraybuffer",
    "napi_create_function",
    "napi_get_value_string_latin1",
    "napi_get_value_string_utf8",
    "napi_get_value_string_utf16",
    "napi_define_class",
    "napi_fatal_error",
};
```

Then we add the callback:

```zig
        .param_is_slice_len_fn = getPtrParamIndex,
```
```zig
fn getPtrParamIndex(fn_name: []const u8, _: ?[]const u8, arg_index: usize, type_name: []const u8) ?usize {
    if (!std.mem.eql(u8, type_name, "usize")) return null;
    return inline for (slice_len_before_fns) |before_fn_name| {
        if (std.mem.eql(u8, fn_name, before_fn_name)) break arg_index + 1;
    } else inline for (slice_len_after_fns) |after_fn_name| {
        if (std.mem.eql(u8, fn_name, after_fn_name)) break arg_index - 1;
    } else null;
}
```

The declaration of `callFunction()` now looks like this:

```zig
pub const callFunction: fn (
    env: *@This(),
    recv: Value,
    func: Value,
    argv: []const Value,
) Error!Value = c_to_zig.translateMerge("napi_call_function", true, false, .{}, &.{
    .{ .ptr_index = 4, .len_index = 3 },
});
```

`translateMerge()` performs a secondary transform on the result from `translate()`, merging 
`ptr` and `len` into a single slice pointer. It can handle `void/anyopaque` pointers, which 
become `[]u8`.

## Allowing pointers to be optional

Next, we'll deal with a rather knotty problem--optional arguments. Because C allows pointers to be
null, every pointer argument can potentially be optional. For most functions though, that's not 
really the case. A null pointer would cause a crash more often than not.

The code generator deals with this situation using two callbacks: `ptr_is_optional_fn` works at the 
type level. The default implementation simply returns `false`, making all pointer types 
non-optional. `param_is_optional_fn` works on a per-function basis, meanwhile, allowing you to 
specify more precisely which argument is optional. The latter is the what we'll use:

From looking through the [Node API documentation](https://nodejs.org/api/n-api.html), we know that
arguments with these names are always optional:

```zig
const alway_optional_params = .{
    "finalize_hint",
    "code",
};
```

Other instances need to be specified by function name and argument number:

```zig
const optional_params = .{
    .{ .fn_name = "node_api_post_finalizer", .arg_indices = .{ 2, 3 } },
    .{ .fn_name = "napi_add_finalizer", .arg_indices = .{4} },
    .{ .fn_name = "napi_define_class", .arg_indices = .{4} },
    .{ .fn_name = "napi_wrap", .arg_indices = .{ 3, 4 } },
    .{ .fn_name = "napi_property_descriptor", .arg_indices = .{ 0, 1 } },
    .{ .fn_name = "napi_create_function", .arg_indices = .{ 1, 4 } },
    .{ .fn_name = "napi_create_external", .arg_indices = .{ 2, 3 } },
    .{ .fn_name = "napi_create_external_arraybuffer", .arg_indices = .{ 3, 4 } },
    .{ .fn_name = "napi_create_threadsafe_function", .arg_indices = .{ 6, 7, 8, 9 } },
    .{ .fn_name = "napi_fatal_error", .arg_indices = .{0} },
    .{ .fn_name = "napi_get_cb_info", .arg_indices = .{5} },
    // function pointers
    .{ .fn_name = "napi_finalize", .arg_indices = .{2} },
    .{ .fn_name = "napi_threadsafe_function_call_js", .arg_indices = .{ 2, 3 } },
};
```

And here's the callback itself:

```zig
        .param_is_optional_fn = isParamOptional, 
```
```zig
fn isParamOptional(fn_name: []const u8, param_name: ?[]const u8, param_index: usize, _: []const u8) ?bool {
    return inline for (alway_optional_params) |name| {
        if (std.mem.eql(u8, param_name, name)) break true;
    } else inline for (optional_params) |f| {
        if (std.mem.eql(u8, fn_name, f.fn_name,)) 
            if (std.mem.indexOfScalar(usize, &f.arg_indices, param_index) != null) break true;
    } else null;
}
```

## Fixing in/out pointers

The last issue on our plate is related to non-const pointers. The API translator assumes that 
non-const pointers at the end of the argument list are used for output variables. Sometimes that's
not the case:

```zig
pub const moduleRegister: fn () Module = c_to_zig.translate("napi_module_register", false, false, .{});
```
```c
void napi_module_register(napi_module* mod);
```

The pointer `mod` is used for both input and output. To tell the code generator that, we use the 
`param_is_input_fn` callback:

```zig
        .param_is_input_fn = isParamInput,
```
```zig
const inout_params = .{
    .{ .fn_name = "napi_module_register", .arg_indices = .{0} },
};

fn isParamInput(fn_name: []const u8, _: ?[]const u8, param_index: usize, _: []const u8) ?bool {
    return inline for (inout_params) |f| {
        if (std.mem.eql(u8, fn_name, f.fn_name))
            if (std.mem.indexOfScalar(usize, &f.arg_indices, param_index) != null) break true;
    } else false;
}
```

`moduleRegister()` now becomes:

```zig
pub const moduleRegister: fn (
    mod: *Module,
) void = c_to_zig.translate("napi_module_register", false, false, .{ .@"0" = inout(*Module) });
```

Note that `napi_module_register()` is actually deprecated. This is not how a Node API module 
registers itself. We're only fixing the function for demo purpose.

Another function that suffers from this issue is 
[napi_get_cb_info()](https://nodejs.org/api/n-api.html#node_api_basic_env):

```zig
pub const getCbInfo: fn (
    env: *@This(),
    cbinfo: CallbackInfo,
) Error!std.meta.Tuple(&.{ usize, Value, Value, *anyopaque }) = c_to_zig.translate("napi_get_cb_info", true, false, .{});
```
```c
napi_status napi_get_cb_info(napi_env env,
                             napi_callback_info cbinfo,
                             size_t* argc,
                             napi_value* argv,
                             napi_value* thisArg,
                             void** data) 
```

While `argc` and `argv` are used to retrieve output values, the caller is in a better position to 
provide the buffer since it knows the length. So we add `napi_get_cb_info` to our list:

```zig
const inout_params = .{
    .{ .fn_name = "napi_module_register", .arg_indices = .{0} },
    .{ .fn_name = "napi_get_cb_info", .arg_indices = .{ 2, 3 } },
};
```

`argv` also needs to be a `[*]` pointer. Since we can't use merge `argc` and `argv` into a slice 
here, we have to fix this using the `ptr_is_many_fn` callback:

```zig
        .ptr_is_many_fn = isPointerMany,
```
```zig
fn isPointerMany(ptr_type: []const u8, child_type: []const u8) bool {
    if (api_translator.isTargetChar(ptr_type, child_type)) return true;
    return std.mem.eql(u8, child_type, "napi_value");
}
```

At this point we also notice that the `getCbInfo()` returns an `*anyopaque`. This pointer can 
actually be null, so it needs to be optional. The `param_is_optional_fn` callback is also used 
for this purpose. We just need to add an entry to `optional_params`:

```zig
    .{ .fn_name = "napi_get_cb_info", .arg_indices = .{5} },
```

After these changes, the declaration of `getCbInfo()` becomes:

```zig
pub const getCbInfo: fn (
    env: Env,
    cbinfo: CallbackInfo,
    argc: *usize,
    argv: [*]Value,
) Error!std.meta.Tuple(&.{ Value, ?*anyopaque }) = c_to_zig.translate("napi_get_cb_info", true, false, .{ .@"3" = inout([*]Value), .@"5" = ?*anyopaque });
```

It's not quite to our liking, but we'll come back to it later.

## Adding doc comments

We're basically done at this point. If there're problems remaining, these would have to be fixed 
manually. As a final touch, we'll add some doc comments to our code using the `doc_comment_fn`
callback:

```zig
        .doc_comment_fn = getDocComment,
```
```zig
fn getDocComment(allocator: std.mem.Allocator, old_name: []const u8, _: []const u8) std.mem.Allocator.Error!?[]const u8 {
    return try std.fmt.allocPrint(allocator, "https://nodejs.org/api/n-api.html#{s}", .{old_name});
}
```

We're just linking to the documentation of the original functions. To see what the autodoc looks 
like, run the following command:

```sh
zig build-lib gen-napi-output.zig -lc -Inode-api-headers/include -femit-docs
```

Start an HTTP server:

```sh
npx http-server ./docs
```

And open the link in the browser:

![Zig autodoc](images/autodoc.png)

It's somewhat disappointing that autodoc doesn't recognize our new functions as such. At least
the information is there and we can search for things. Hopefully autodoc will be smarter in the 
future. 

## Seeing the code in action

Time for us to create an actual Node addon. First, save `gen-napi-output.zig` as `napi.zig`.
We're going to make changes to this file. Need to make sure we don't accidentally overwrite 
our work.

At the bottom of `napi.zig` add the following:

```zig
pub const version = c.NAPI_VERSION;

pub fn createAddon(comptime attachExports: anytype) void {
    _ = struct {
        export fn node_api_module_get_api_version_v1() i32 {
            return version;
        }

        export fn napi_register_module_v1(env: Env, exports: Value) ?Value {
            attachExports(env, exports) catch |err| {
                std.debug.print("Unable to register Node API module: {s}", .{@errorName(err)});
            };
            return null;
        }
    };
}
```

This is the actual code for registering an addon. This information is gained from studying the 
header file and deciphering some convoluted C macros. Basically two functions are exported under 
specific names. Node.js will look for these after it loads the shared library containing the 
addon (which has the extension `.node` instead of `.so`, `.dll`, or `.dynlib`).

`napi_register_module_v1()` receives a JavaScript object, to which We're supposed to attach 
functions and classes. That's done here using a function supplied at comptime.

Create `addon.zig` and paste in the following:

```zig
const std = @import("std");
const napi = @import("napi.zig");

const Env = napi.Env;
const Value = napi.Value;
const CallbackInfo = napi.Value;

comptime {
    napi.createAddon(attachExports);
}

fn attachExports(env: Env, exports: Value) !void {
    const callback = try env.createFunction("foo", foo, null);
    try env.setNamedProperty(exports, "foo", callback);
}

fn foo(env: Env, _: CallbackInfo) callconv(.c) Value {
    std.debug.print("Hello world!\n", .{});
    return env.getUndefined() catch unreachable;
}
```

`createFunction()` creates a JavaScript function that calls the supplied callback. We attach it
to the export object using `setNamedProperty()`. 

Use the following command to create the addon:

```sh
zig build-lib addon.zig -lc -Inode-api-headers/include -dynamic -femit-bin=test.node
```

Then start up Node in interactive mode and load the addon using `require()`:

```sh
node
```
```
Welcome to Node.js v20.10.0.
Type ".help" for more information.
> const { foo } = require('./test.node');
```

And call the function:

```
> foo();
Hello world!
undefined
>
```

Yeh! We have just created a Node native-code addon! All it does is print out "Hello world!". Let us
now expand upon our addon's functionalities... Actually, we can't. Our API is basically unusable 
right now. Every function returns an error union and we can't use `try` in the callback. It's hard
to get anything done. In in the above code we had resorted to `catch unreachable`. That's 
obviously not acceptable in real code.

First we need to do more function transform. We want an analog of `createFunction()` that accepts 
regular Zig functions--ones able to return errors. This method should then generate at comptime 
C-convention wrappers with proper error handling.

## More comptime magic

Go back to `napi.zig` and add the following snippet at the bottom:

```zig
pub fn createCallback(
    self: Env,
    utf8name: ?[]const u8,
    comptime func: anytype,
    comptime need_this: bool,
    data: ?*anyopaque,
) Error!Value {
    // TODO
}
```

Our version of `createFunction()` is going to be called `createCallback()`. Instead of a function 
pointer it takes an argument of `anytype`. It also accepts a `bool` indicating whether the function
wants the JavaScript `this` object.

We'll first add some sanity-checking code:

```zig
    const FT = @TypeOf(func);
    const f = switch (@typeInfo(FT)) {
        .@"fn" => |f| f,
        else => @compileError("Function expected, found '" + @typeName(FT) + "'"),
    };
```

Then the following comptime code that examines the argument list:

```zig
    // figure out how many arguments the function has and whether it needs the data pointer
    comptime var need_data = false;
    comptime var need_env = false;
    comptime var arg_count: usize = 0;
    comptime {
        for (f.params, 0..) |param, i| {
            const PT = param.type orelse @compileError("Missing parameter type");
            if (!need_env and PT == Env) {
                if (!need_data and i != 0) @compileError("Env is expected to be the first argument");
                if (need_data and i != 1) @compileError("Env is expected to be the second argument");
                need_env = true;
            } else if (PT == Value) {
                arg_count += 1;
            } else if (!need_data and @typeInfo(PT) == .pointer) {
                if (i != 0) @compileError("Data pointer is expected to be the first argument");
                need_data = true;
            } else @compileError("Unexpected argument '" + @typeName(PT) + "'");
        }
        if (need_this) {
            if (arg_count == 0) @compileError("Missing this argument");
            arg_count -= 1;
        }
    }
```

As variadic functions are rare, it doesn't make sense to let each callback fetch their own arguments. 
Instead, `createCallback()` is going to fetch their arguments for them. The type of functions we 
expect to see look like this:

```zig
fn foo(env: Env, arg0: Value, arg1: Value) !Value
```

or this:

```zig
fn foo(env: Env, this: Value, arg0: Value, arg1: Value) !void
```

or this:

```zig
fn foo(self: *SomeStruct, env: Env, arg0: Value) !Value
```

In the next step, we define a namespace containing the wrapper function: 

```zig
    const ns = struct {
        fn callback(env: Env, cb_info: CallbackInfo) callconv(.c) Value {
            return handleCall(env, cb_info) catch |err| {
                env.throwError(null, @errorName(err)) catch {};
                return env.getUndefined() catch @panic("Cannot even get undefined");
            };
        }

        fn handleCall(env: Env, cb_info: CallbackInfo) !Value {
            // retrieve arguments from Node
            var argc = arg_count;
            var argv: [arg_count]Value = undefined;
            const this, const ptr = try env.getCbInfo(cb_info, &argc, &argv);
            // copy arguments into arg tuple
            var args: std.meta.ArgsTuple(FT) = undefined;
            comptime var offset: usize = 0;
            if (need_env) {
                args[offset] = env;
                offset += 1;
            }
            if (need_data) {
                args[offset] = @ptrCast(@alignCast(ptr.?));
                offset += 1;
            }
            if (need_this) {
                args[offset] = this;
                offset += 1;
            }
            inline for (0..arg_count) |i| {
                args[offset + i] = if (i < argc) argv[i] else try env.getUndefined();
            }
            // call function
            const retval = @call(.auto, func, args);
            // check for error if it's possible
            const result = switch (@typeInfo(@TypeOf(retval))) {
                .error_union => try retval,
                else => retval,
            };
            // deal with void retval
            const RT = @TypeOf(result);
            return switch (RT) {
                Value => result,
                void => try env.getUndefined(),
                else => @compileError("Return value must be void or Value, found '" + @typeName(RT) + "'"),
            };
        }
    };
```

`callback()` is the actual function whose address will be given to `createFunction()`. Mainly it 
just handles errors. The work of invoking the callback is punted to a regular Zig function, 
`handleCall()`.

We use `getCbInfo()` to retrieve arguments from Node.js. As mentioned earlier, we aren't 
particularly happy with this function's not-so-Zig-like interface. It's good that it's not going
to be a front-facing function in our revised API.  

We allow callbacks to return `void` instead of `Value` since no-return-value is a fairly common 
scenario. We could in theory handle other types, but it would likely just be confusing.

To finish off, we'll add some error-checking code related to the data pointer:

```zig
    if ((need_data and data == null) or (!need_data and data != null)) {
        return error.InvalidArg;
    }
```

Then the call to `createFunction()` itself:

```zig
    return try self.createFunction(utf8name, ns.callback, data);
```

## Using the revised API

Now we're ready to expand on our addon's functionalities. Go back to `addon.zig` and add these
functions:

```zig
pub fn foo() void {
    std.debug.print("Hello world!\n", .{});
}

pub fn bar() !void {
    return error.IFoughtTheLawAndTheLawWon;
}

pub fn add(env: Env, arg1: Value, arg2: Value) !Value {
    const n1 = try env.getValueInt32(try env.coerceToNumber(arg1));
    const n2 = try env.getValueInt32(try env.coerceToNumber(arg2));
    return try env.createInt32(n1 + n2);
}

pub fn hello(env: Env, name: Value) !void {
    // coerce name to string
    const str = try env.coerceToString(name);
    // get UTF-8 string
    var buffer: [256]u8 = undefined;
    const len = try env.getValueStringUtf8(str, &buffer);
    const s = buffer[0..len];
    std.debug.print("Hello, {s}!\n", .{s});
}
```

We make these functions public so that we can loop through them in `attachExports()`:

```zig
fn attachExports(env: Env, exports: Value) !void {
    inline for (comptime std.meta.declarations(@This())) |decl| {
        const func = @field(@This(), decl.name);
        const callback = try env.createCallback(decl.name, func, false, null);
        try env.setNamedProperty(exports, decl.name, callback);
    }
}
```

Rebuild the addon with the same command as before:

```sh
zig build-lib addon.zig -lc -Inode-api-headers/include -dynamic -femit-bin=test.node
```

Then load the addon in Node:

```
Welcome to Node.js v20.10.0.
Type ".help" for more information.
> const { foo, bar, add, hello } = require('./test.node');
undefined
```

And call our functions:

```
> foo();
Hello world!
undefined
> bar();
Uncaught Error: IFoughtTheLawAndTheLawWon
> add(123, "456");
579
> hello("cruel world");
Hello, cruel world!
undefined
> 
```

Our API is much friendlier now. We no longer have to bother making our callbacks `callconv(.c)`. 
And of course, we can use `try` to deal with error unions. The real Zig experience. 

The last thing we want to fix is the CamelCase error messages. Their appearance makes our work
look sloppy. We'll "decamelize" them using the following function:

```zig
fn getErrorMessage(err: anytype) [:0]const u8 {
    @setEvalBranchQuota(200000);
    switch (err) {
        inline else => |e| {
            const message = comptime decamelize: {
                const name = @errorName(e);
                var cap_count: usize = 0;
                for (name, 0..) |letter, i| {
                    if (i > 0 and std.ascii.isUpper(letter)) cap_count += 1;
                }
                var buffer: [name.len + cap_count + 1]u8 = undefined;
                var index: usize = 0;
                for (name, 0..) |letter, i| {
                    if (std.ascii.isUpper(letter)) {
                        if (i > 0) {
                            buffer[index] = ' ';
                            index += 1;
                            buffer[index] = std.ascii.toLower(letter);
                        } else {
                            buffer[index] = letter;
                        }
                    } else {
                        buffer[index] = letter;
                    }
                    index += 1;
                }
                buffer[index] = 0;
                break :decamelize buffer;
            };
            return @ptrCast(&message);
        },
    }
}
```

We replace the call to `@errorName()` with `getErrorMessage()` in `napi_register_module_v1`:

```zig
                std.debug.print("Unable to register Node API module: {s}", .{getErrorMessage(err)});
```

And in `callback()`:

```zig
                env.throwError(null, getErrorMessage(err)) catch {};
```

After recompilation, calling `bar()` in Node gives us a human-readable error message:

```
Welcome to Node.js v20.10.0.
Type ".help" for more information.
> const { foo, bar, add, hello } = require('./test.node');
undefined
> bar();
Uncaught Error: I fought the law and the law won
> 
```

## Dealing with Windows

I said that was the last thing we need to fix, but I forgot about Windows. If you try to 
cross-compile for that OS using the following command:

```sh
zig build-lib addon.zig -lc -Inode-api-headers/include -dynamic -femit-bin=win32.node -target x86_64-windows
```

You would get a long list of errors:

```
error: lld-link: undefined symbol: napi_set_named_property
    note: referenced by /home/cleong/zigft/fn-transform.zig:116
    note:               win32.node.obj:(zigft.fn-transform.getPyramid((function 'call'),.{ .auto = {} }).call4)
error: lld-link: undefined symbol: napi_get_cb_info
    note: referenced by /home/cleong/zigft/fn-transform.zig:116
    note:               win32.node.obj:(zigft.fn-transform.getPyramid((function 'call'),.{ .auto = {} }).call4.3)
error: lld-link: undefined symbol: napi_get_undefined
    note: referenced by /home/cleong/zigft/fn-transform.zig:104
    note:               win32.node.obj:(zigft.fn-transform.getPyramid((function 'call'),.{ .auto = {} }).call1)
```

On Windows, importation of external functions requires the use of 
[import libraries](https://learn.microsoft.com/en-us/cpp/build/reference/working-with-import-libraries-and-export-files?view=msvc-170). 
While we can easily create such a library from Node API's `.def` file using Zig's builtin 
`dlltool`, that's not the right approach here. If you open `node-api-header/def/node_api.def`, you 
can see why from the very first line:

```
NAME NODE.EXE
EXPORTS
napi_async_destroy
napi_async_init
napi_cancel_async_work
napi_create_async_work
```

An import library would tie our Node API functions to an executable named `node.exe`. A DLL 
created in this manner would not be loadable in Electron, Bun, and others. So instead of 
relying on Windows, we're going to handle the linkage process ourselves, using the API translator's
late binding facility. 

The `late_bind_fn` callback accepts the name of a function as argument and returns a pointer to it.
Here's our implementation:

```zig
fn getProcAddress(name: [:0]const u8) *const anyopaque {
    const module = std.os.windows.kernel32.GetModuleHandleW(null) orelse unreachable;
    return std.os.windows.kernel32.GetProcAddress(module, name) orelse {
        var buffer: [256]u8 = undefined;
        const msg = std.fmt.bufPrint(&buffer, "Unable to import function: {s}", .{name}) catch &buffer;
        @panic(msg);
    };
}
```

It's only used when the build target is Windows:

```zig
const late_binder = switch (builtin.target.os.tag) {
    .windows => getProcAddress,
    else => null,
};
```

And we need to set it in the API transpator's options:

```zig
    .error_scheme = api_translator.BasicErrorScheme(Status, Error, Error.Unexpected),
    .late_bind_fn = late_binder,
```

You can ask the code generator to insert this into the API translator's options using the 
`late_bind_expr` option.

After a switch to late binding, the addon will compile correctly for Windows.

## Source code

The complete source code for this example can be found 
[here](https://github.com/chung-leong/zigft/tree/main/examples/napi).

## Conclusion

Thank you for reading all the way through! Even through it's designed to be an automated process,
converting an API using the translator still requires a quite bit of manual work. A lot of it is 
due to the ambiguity permitted by C but not allowed in Zig. 

Once you have established the rules on how an API should be transformed, keeping it 
update-to-date should be relatively simple. As coding conventions tend not to change, rerunning
the code generator should bring the Zig API back in sync with the C API. Perhaps after some minor 
adjustments.

The use case described in this article involves an error scheme where explicit error codes are 
used to signal error conditions. The API translator has a builtin support for another popular
scheme, where invalid values such as null pointers are returned on error. I'll describe how it 
works in a future article.
