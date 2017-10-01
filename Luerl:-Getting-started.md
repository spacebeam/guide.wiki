## Getting started from scratch

### How to get Luerl
If you already have an application, or you want to have full control over what files will be created, you can setup Erlang.mk manually.

Erlang.mk is very easy to setup: all that you need to do is to create a folder, put Erlang.mk in it, and write a one line Makefile containing:

`include erlang.mk`

For a step by step:

`$ mkdir hello_joe`

`$ cd hello_joe`

`$ curl https://erlang.mk/erlang.mk -o erlang.mk`

`$ echo "include erlang.mk" > Makefile`

`$ make`

From that point onward you can create an src/ folder or start using templates.

