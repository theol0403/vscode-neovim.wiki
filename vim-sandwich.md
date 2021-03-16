
[vim-sandwich](https://github.com/machakann/vim-sandwich) in much the same way as quick-scope uses highlight groups that are ignored. To fix add

```vim
highlight OperatorSandwichBuns guifg='#aa91a0' gui=underline ctermfg=172 cterm=underline 
highlight OperatorSandwichChange guifg='#edc41f' gui=underline ctermfg='yellow' cterm=underline
highlight OperatorSandwichAdd guibg='#b1fa87' gui=none ctermbg='green' cterm=none
highlight OperatorSandwichDelete guibg='#cf5963' gui=none ctermbg='red' cterm=none
```

to your init.vim

## Related issues

 - [#533: vim-sandwich underlining not displaying](https://github.com/asvetliakov/vscode-neovim/issues/533)