[LS_COLORS](https://askubuntu.com/questions/466198/how-do-i-change-the-color-for-directories-with-ls-in-the-console)

* Write to history file immediately:
Add tp `~/.bashrc`
```sh
shopt -s histappend
PROMPT_COMMAND="history -a;$PROMPT_COMMAND"
```

* Eliminate zombie processes
```sh
# look for existence
top
# Get zombie/s details
ps axo stat,ppid,pid,comm | grep -w defunct
# Kill it
kill -s SIGCHLD PID 
# OR
sudo kill -9 3376
```