Functions are constructs found in most languages, with compatible basic semantics.

Constructions based on functions are easier to translate between different languages.

Modules, OO programming, and iterators need no extra features in the Lua API. All done with standard mechanisms for tables and functions.

Exception handling and load go the opposite way: primitives in the API, exported to Lua.

Lua implementations are based on closures, a closure represents the code of a function plus the environment where the function was defined.

A closure may point to values in different Lua VM stacks.

Lua is not only about tables.

Like with tables, Lua itself uses functions for several important constructs in the language.

In Lua the use of constructors based on first-class functions helps to make the Lua API simple and general.