
Please see [BWAPI on Linux](/docs/user/bwapi_on_linux.md).

### TorchCraft

    $ git clone git@github.com:torchcraft/torchcraft.git --recursive
    $ cd torchcraft
    $ luarocks make *.rockspec
    $ cd examples/
    $ th simple_{exe|dll}.lua -t $server_ip # depending on if you launched the exe or dll