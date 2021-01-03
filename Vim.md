## Turn off auto tab when pasting
```
:set paste
:set nopaste
:set noai
:set ai
```
Another option is to add a macro to your vimrc: 
```
nmap <silent> <leader>p :set paste<CR>"*p:set nopaste<CR>
```
I usually use _:r!_ cat and then paste ( _shift + insert_ ) the content, and _CTRL+D_