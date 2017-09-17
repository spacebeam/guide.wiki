Lua is a dynamically typed language. This means that variables do not have types; only values do. There are no type definitions in the language. All values carry their own type.

All values in Lua are first-class values. This means that all values can be stored in variables, passed as arguments to other functions, and returned as results.

There are eight basic types in Luerl: **nil**, **booleans**, **numbers**, **strings**, **functions**, **userdata**, **processes**, and **tables**. 

Nil is the atom type value nil, whose main property is to be different from any other value; it usually represents the absence of a useful value. Boolean is the type of the values false and true. Both nil and false make a condition false; any other value makes it true. 

Number represents floating-point numbers.

Luerl can call (and manipulate) functions written in Lua and functions written in Erlang.

The type userdata is provided to allow arbitrary Erlang data to be stored in Lua variables.

The type process represents independent Lua VM processes of execution. Do not confuse Luerl Erlang/OTP processes with operating-system processes.

The type table implements associative arrays, that is, arrays that can be indexed not only with numbers, but with any Lua value except nil and NaN (Not a Number, a special numeric value used to represent undefined or unrepresentable results, such as 0/0). Tables can be heterogeneous; that is, they can contain values of all types (except nil). Any key with value nil is not considered part of the table. Conversely, any key that is not part of a table has an associated value nil.

The library function type returns a string describing the type of a given value.