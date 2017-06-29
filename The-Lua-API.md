Lua is an embeddable language implemented as a library that offers a clear API for host applications inside a register-based virtual machine.

Bi-directional host calls Lua and Lua calls host, stand-alone interpreter is a client.

Functions are constructs found in most languages, with compatible basic semantics.

Constructions based on functions are easier to translate between different languages.

Modules, OO programming and iterators need no extra features in the Lua API. They are all done with standard mechanisms for tables and first-class functions with lexical scope.

Exception handling and code load go the opposite way: primitives in the API are exported to Lua from the base system C, JIT, BEAM.

Lua implementations are based on the idea of closures, a closure represents the code of a function plus the environment where the function was defined.

A closure may point to values in different Lua VM stacks. Lua is not only about tables.

Like with tables, Lua itself uses functions for several important constructs in the language.

The use of constructors based on functions helps to make the API simple and general.

About coroutines, there is no coroutines in Luerl but that's on purpose and we know it may seems counter intuitive coming from a solid Lua background.

In the BEAM ecosystem you always want to use processes instead, the VM it's build for handling independent isolated processes that are very small and almost free at creation time and also at context switching.

The main difference between processes and coroutines is that, literally, in a multiprocessor machine a OTP release on the BEAM VM runs several processes concurrently in parallel.

Coroutines, on the other hand, runs only one at the time on a single core and this running coroutine only suspends its execution when it explicitly requests to be suspended.