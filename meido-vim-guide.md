`<leader>` is `,`

```
<F3> :NERDTreeToggle
<F4> :show/hide line number
<F7> flake8
<F9> :TagbarToggle
<leader>u :GundoToggle
<leader><space> :FixWhitespace
<leader>z :zoom
<leader>r quick run
<leader>u show gundo list
<leader>/ :no highlight
<leader><space> :FixWhitespace
```

YCM

```
<C-j> select next
<C-k> select pre
<leader>jd :YcmCompleter GoToDefinitionElseDeclaration
```

comment
```
<leader>cc comment
<leader>cu uncomment
```

move in window
```
map <C-j> <C-W>j
map <C-k> <C-W>k
map <C-h> <C-W>h
map <C-l> <C-W>l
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

tab operation
```
<leader>tn new tab
<leader>tf switch first tab
<leader>tl switch last tab
<leader>tj move to next tab
<leader>tk move to pre tab
<leader>td close tab
<leader>tm move current tab to last

<leader>{1-9} jump to specific tab
```

others
```
:w!! close with sudo
- move current line to next line
_ move current line to pre line
<leader>q quick
<leader>w save
<leader>e close quickfix window
```