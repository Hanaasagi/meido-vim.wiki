`<leader>` is `,`

```
<F3> :NERDTreeToggle
<F4> :show/hide line number
<F5> :QuickRun
<F6> :SyntasticToggleMode
<F7> flake8
<F8> :GundoToggle
<F9> :TagbarToggle
<leader><space> :FixWhitespace
<leader>z :zoom
<leader>/ :no highlight
```

YCM

```
<C-j> select next
<C-k> select pre
<C-p> force semantic completion
<leader>jd :YcmCompleter GoToDefinitionElseDeclaration
```

comment
```
<leader>cc comment
<leader>cu uncomment
<leader>cb comment at line first 
<leader>cA commant at line end
```

move between window
```
map <C-j> <C-W>j
map <C-k> <C-W>k
map <C-h> <C-W>h
map <C-l> <C-W>l
```

swap window positon
```
map <Left> <C-w>H                                                                                                                       
map <Right> <C-w>L
map <Up> <C-w>K
map <Down> <C-w>J
```

sourround

```
csw' add sourround '
cs"' change sourround " to '
ds'  delete sourround '
di'  delete content in ''
ci'  delete content in '' and enter inside mode
dt'  delete to ' exclude '
df'  delete to ' include '
```

easyaligin
```
<leader>a= align by equal sign
<leader>a: align by colon sign
```

multiple-cursors
```
<C-n>  select next
<C-x>  skip
<C-p>  pre
```

tab operation
```
<leader>tn new tab
<leader>tf switch first tab
<leader>tl switch last tab
<leader>tj move to next tab
<leader>tk move to pre tab
<leader>te :tabedit
<leader>td close tab
<leader>tm move current tab to last
<leader>tv move tab to vsplit window
<leader>ts move tab to split window

<leader>{1-9} jump to specific tab

<C-W>T move current window to a new tab
```

unite
```
nmap <leader>f [unite]
nnoremap <silent> [unite]c :<C-u>Unite -toggle -auto-resize -buffer-name=file file<CR><c-u>
nnoremap <silent> [unite]f :<C-u>Unite -toggle -auto-resize -buffer-name=file_rec file_rec/async:!<CR><c-u>
nnoremap <silent> [unite]b :<C-u>Unite -auto-resize -buffer-name=buffers buffer<CR>                                                     
nnoremap <silent> [unite]r :<C-u>Unite -buffer-name=recent file_mru<CR>
nnoremap <silent> [unite]y :<C-u>Unite -buffer-name=yanks history/unite<CR>
nnoremap <silent> [unite]l :<C-u>Unite -auto-resize -buffer-name=line line<CR>
nnoremap <silent> [unite]/ :<C-u>Unite -no-quit -buffer-name=search grep:.<CR>

imap <buffer> kjj  <plug>(unite_exit)                                                                                               
imap <buffer> <C-w> <Plug>(unite_delete_backward_path)
imap <buffer> <C-j> <Plug>(unite_select_next_line)
imap <buffer> <C-k> <Plug>(unite_select_previous_line)
imap <buffer> '     <Plug>(unite_quick_match_default_action)
nmap <buffer> '     <Plug>(unite_quick_match_default_action)
```

others
```
:w!! close with sudo
- move current line to next line
_ move current line to pre line
<leader>q quict
<leader>w save
<leader>wq save and quit
<leader>e close quickfix window
<leader>s open shell
<C-l> upcase pre word
<Space> insert space character but not move cursor
```
```
[[ : sections backward or to the previous '{' in the first column.
]] : sections forward or to the next '{' in the first column. 
```

vim common operation

```
gx open URL under cursor
```