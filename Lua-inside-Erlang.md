The Luerl interpreter runs entirely inside the BEAM that is the Erlang/OTP virtual machine, however by it self it has no access to any Erlang/OTP functions or modules.

This means that the only way to extend the reach of a Lua script is by filling the tables in the interpreter state with (Lua) functions that can reach over that boundary.

On the most basic level the standard libraries (`luerl_lib_...`) provide some of those functions. When `luerl:init()` is run to create a new lua-state those libraries get loaded and their functions added to the related tables, `luerl_lib_io` is loaded to `io` and so on.

That is a good start for basic programs but in the case we use Luerl to extend our own program with scripting capabilities we need more. Adding our own functions (that call our own Erlang logic) can be done by using `luerl:set_table/3` with a function as the second argument.

## Luerl and OTP

An OTP application is a number of things. It is a collection of resources, for example Erlang source code, code in other languages and data files, as well as at runtime a set of processes, usually organised as a supervision tree. However applications need not have any processes at runtime, for example the OTP stdlib application is only a collection of Erlang source code and has no processes. All the processes which are started when the erlang system starts are part of the OTP kernel application, even though they use many of the stdlib libraries.

So while Luerl is an application, it is one without any defined processes at runtime. You can start the luerl application but it only creates an empty supervisor. It behaves more like a library than a server. You call the luerl environment to evaluate a Lua expression and it returns an updated environment to use the next time something is to be evaluated. If you want to wrap this with a server it is up to your program to decide whether to do this, and if so how. In this sense Luerl behaves in much the same way as Lua does with C, where C calls Lua when it wants it to do something. This also means that there no problems in having many Luerl environments and no restrictions on how to manage them: you can have servers with one Luerl per server, or perhaps one process managing many Luerls.

So Luerl is an application as that is the OTP way of "packaging" software but it is a library application without any predefined processes in it, like the stdlib application.

## Functions

Before we go into details how to do that a few words should be lost about how functions are handled in Luerl. A Lua function maps to an Erlang function with two arguments:

* the list of arguments passed to the Lua function
* the current state of the Lua interpreter

It then does it's magic and returns a tuple of two arguments:

* a list of return values
* the new state of the Lua interpreter

So the call:

```lua
add(1, 2) # => 3
```

would look like this for the Erlang code interpreting it:

```erlang
add([1, 2], St) ->
  {[1 + 2], St}
```

### return values

We can return a few value types from a function (as each element of the return list):

* a number (will always be treated as a float)
* a (binary)string
* a table, which is represented as a list of tuples where the 1st argument is a key and the second is the value.
* an list (which will then be translated into a table with integer indexes)
* a function (of the arrity 2)

## Sandboxing

Sometimes we want to do exactly the opposite, not add functionality to what the Luerl interpreter can do but remove it. Since, as discussed above, the only way it can access functionality is if it is stored in one of the tables (that reside in the state) restricting functionality is as simple as removing some of the tables.

If we for example we really hate math and want to make sure no mathematical functions are ever called in scripts we run we could do the following:

```erlang
St0 = luerl:init().
St1 = luerl:set_table([math], <<"no math for you!">>, St0).
luerl:eval("return math", St1).
```

Of cause this also works with other tables, like `io` or `file` which would prevent a Lua script to access files or perform IO-operations (not as fun as forbidding math but in some cases still helpful).