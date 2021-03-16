[EasyMotion][1] provides a much simpler way to use some motions in vim. It takes the `<number>` out of `<number>w` or `<number>f{char}` by highlighting all possible choices and allowing you to press one key to jump directly to the target.

The problem with this plugin is that it replaces your text with markers and then restores them back. It may work for Vim but for VS Code it leads to broken text and many errors reported while you're jumping. For this reason [@asvetliakov][2] created the special [vim-easymotion fork][3]. This version of the plugin doesn't touch your text and instead uses VS Code's text decorations.

Just add his fork to your vim-plug block or your favorite vim plugin installer and delete the original EasyMotion plugin.

```vim
Plug 'asvetliakov/vim-easymotion'
```

There are a few known limitations:

 - _overwin_ motions won't work because windows in VS Code are different from those in Neovim

Other than that, it should work just fine.

Happy jumping!

[1]: https://github.com/easymotion/vim-easymotion
[2]: https://github.com/asvetliakov
[3]: https://github.com/asvetliakov/vim-easymotion