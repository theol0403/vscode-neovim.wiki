[vim-commentary][1] is a plugin you can use to comment stuff out.

You can use the plugin if you like it, but the behavior is already provided by VS Code so ideally you would just use these services. `vscode-neovim` has built-in commands to make it easier to do just that.

As an example, you can add the following to your `init.vim`:

```vim
xmap gc  <Plug>VSCodeCommentary
nmap gc  <Plug>VSCodeCommentary
omap gc  <Plug>VSCodeCommentary
nmap gcc <Plug>VSCodeCommentaryLine
```

It will use VS Code's text editor to comment out certain lines and behaves similar to the plugin.

[1]: https://github.com/tpope/vim-commentary