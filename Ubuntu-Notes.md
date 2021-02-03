[LS_COLORS](https://askubuntu.com/questions/466198/how-do-i-change-the-color-for-directories-with-ls-in-the-console)

* Write to history file immediately:
Add tp `~/.bashrc`
```sh
shopt -s histappend
PROMPT_COMMAND="history -a;$PROMPT_COMMAND"
```