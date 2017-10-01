### How to get Luerl
Lua is implemented in Luerl as a library to use luerl you first need to embedeed as dependency on your OTP application.

For this tutorial we're going to use erlang.mk to setup quickly our Erlang and Luerl environment, build our code and start or stop our release.

Erlang.mk is very easy to setup: all that you need to do is to create a folder, put Erlang.mk in it, and write a one line Makefile containing:

`include erlang.mk`

For a step by step:

`$ mkdir hello_joe`

`$ cd hello_joe`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ echo "include erlang.mk" > Makefile`

`$ make`

From that point onward you can create an src/ folder or start using templates.

