### Build
- get source from linux-next branch
```bash
$ mkdir works
$ cd works
$ git clone https://kernel.googlesource.com/pub/scm/linux/kernel/git/next/linux-next
```
### vimrc
```
set bg= dark " Vim의 배경색을 dark로 설정
set autoindent " autoindent와 cindet는 자동으로 코드의 들여쓰기를 해주는 기능
set cindent
set tabstop= 8 " 리눅스 커널은 기본적으로 tab 하나를 8 개의 공백으로 구성한다.
set shiftwidth= 8 " 들여쓰기할 때 기본으로 들어가는 공백의 크기다. tab 크기를 8로 했으
므르 다음 코드 라인의 들여쓰기 시 탭이 하나 더 추가된다는 의미다.
set nu " 코드 라인의 숫자를 보여 준다.
" 아래의 if문 내부에 있는 script는 불필요한 공백이나 들여쓰기에 빨간색으로 보여 준다.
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
\| exe "normal g’\"" | endifendif
" 아래는 Vim을 한 화면에 여러 개의 파일을 열 수 있는데 'ctrl + 이동키'로 파일 간 이동이
가능하게 하는 핫키 설정
nmap <C-H> <C-W>h
nmap <C-J> <C-W>j
nmap <C-K> <C-W>k
nmap <C-L> <C-W>l
```