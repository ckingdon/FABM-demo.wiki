One way to capture **all** output is to append ...

```
 2>&1 | tee ../log.filename
```
... to the end of a shell command.

This is a linux/unix shell "trick" to capture all output (i.e. both STDOUT and STDERR) from a command. While compiling model binaries, or when running a model scenario, the status and progress is written to the display. It isn't always obvious if or where these messages are captured. In addition, native log files may not write to both STDOUT and STDERR. This approach ensures that both will be captured, and in the order that they occur.

`2` is STDERR

`1` is STDOUT

`>` is 'redirect'

`|` is pipe

`tee` is shell command 'tee' that simultaneously writes to both STDOUT and a specified file

`../log.filename` is the specified file, placed in a directory one level above the current working directory


More about capturing I/O [here](https://www.brianstorti.com/understanding-shell-script-idiom-redirect/)