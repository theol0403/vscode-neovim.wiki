[quick-scope][1] is a Vim plugin that provides an always-on highlight for a unique character in every word on a line to help you use `f`, `F` and family.

The problem with this plugins is that it uses the default Vim highlighting groups. These highlighting groups are ignored by `vscode-neovim`. Visual Studio Code provides its own mechanism for highlighting code.

To fix this issue add the following to your `init.vim`:

```vim
highlight QuickScopePrimary guifg='#afff5f' gui=underline ctermfg=155 cterm=underline
highlight QuickScopeSecondary guifg='#5fffff' gui=underline ctermfg=81 cterm=underline
```

[1]: https://github.com/unblevable/quick-scope