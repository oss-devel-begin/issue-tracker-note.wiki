### Build
- get source from linux-next branch
```bash
$ mkdir works
$ cd works
$ git clone https://kernel.googlesource.com/pub/scm/linux/kernel/git/gregkh/staging
```
### vimrc
- ~/.vimrc > 준환
- /etc/vimrc : root > 현일

```
set bg=dark
set autoindent
set cindent
set tabstop=8
set shiftwidth=8
set nu

if has("autocmd")
highlight ExtraWhitespace ctermbg=red guibg= red 
match ExtraWhitespace /\s\+$\|\t/
autocmd BufWinEnter * match ExtraWhitespace /\s\+$\|\t/
autocmd InsertEnter * match ExtraWhitespace /\s\+\%#\@<!$\|\t/
autocmd InsertLeave * match ExtraWhitespace /\s\+$\|\t/
autocmd BufWinLeave * call clearmatches()
endif

if has("autocmd")
au bufreadpost * if line("’\"") > 0 && line("’\"") <= line("$")
\| exe "normal g’\"" | endif
endif

nmap <C-H> <C-W>h
nmap <C-J> <C-W>j
nmap <C-K> <C-W>k
nmap <C-L> <C-W>l
```

## git send email
### links
- https://coderwall.com/p/dp-gka/setting-up-git-send-email-with-gmail