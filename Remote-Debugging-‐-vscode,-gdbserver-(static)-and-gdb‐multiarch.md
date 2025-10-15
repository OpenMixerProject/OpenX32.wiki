# 1.) GDB Server
* gdb-static-full-arm from https://github.com/guyush1/gdb-static/releases
* copy `gdb-server` binary to OpenX32, e.g. to `/root/gdb-server`
* `chmod +x /root/gdb-server` to make it executable
* execute `/root/gdbserver <current OpenX32 IP>:10001 /root/x32ctrl`
* now gdbserver listens on port 10001

# 2.) VSCode
* install `gdb-multiarch` on your PC
* install extension [Native Debug](https://marketplace.visualstudio.com/items?itemName=webfreak.debug)
* create `launch.json`


```
{
    "configurations": [
        {
            "type": "gdb",
            "request": "attach",
            "name": "Attach to gdbserver",
            "executable": "../bin/x32ctrl",
            "target": "<current OpenX32 IP>:10001",
            "remote": true,
            "cwd": "${workspaceRoot}",
            "valuesFormatting": "parseText",
            "gdbpath": "/usr/bin/gdb-multiarch",
        },
    ],
    "version": "2.0.0"
}
```



