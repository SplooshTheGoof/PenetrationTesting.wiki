
When using Metaploit, a sheet of commands to reference is as follows.
- use exploit (exploit path)
This is how you navigate through what exploit you are using
- options
Shoes all of the parameters for the current exploit
- set (Variable) (Value)
sets a value in the exploit's configurable parameters
- show payload
shows the payload
- exploit
activates the current exploit
- sysinfo
post exploitation: displays system info 
- shell
post exploitation: launches and interactive shell
- python -c 'import pty;pty.spawn("/bin/bash")'
post exploitation: will upgrade the shell to a more usable, and useful version