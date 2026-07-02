# mdnotes.nvim
My markdown notes plugin
[Repo](https://github.com/ymich9963/mdnotes.nvim)

[Structuring Neovim Lua plugins](https://zignar.net/2022/11/06/structuring-neovim-lua-plugins/) 

Nice code [here](https://github.com/obsidian-nvim/obsidian.nvim/issues/386#issuecomment-3366111752) for opening images or paths

Plugin inspo,
- [timantipov/md-table-tidy.nvim](//github.com/timantipov/md-table-tidy.nvim)
- [ekickx/clipboard-image.nvim](https://github.com/ekickx/clipboard-image.nvim)
- [yousefhadder/markdown-plus.nvim](https://github.com/yousefhadder/markdown-plus.nvim)
- [nvim-telekasten/telekasten.nvim](https://github.com/nvim-telekasten/telekasten.nvim) Also implements [pasting the image](https://github.com/nvim-telekasten/telekasten.nvim/blob/main/lua/telekasten.lua#L406)
 
Image support
- [3rd/image.nvim](https://github.com/3rd/image.nvim) Does not seem to support Windows because of `ioctl` utility
- [folke/snacks.image](https://github.com/folke/snacks.nvim/blob/main/docs/image.md) Need to figure out how it works or maybe even install it with ImageMagick Source code [here](https://github.com/folke/snacks.nvim/tree/main/lua/snacks/image)
- PowerShell module to support images in Terminal (???) [trackd/Sixel](https://github.com/trackd/Sixel)

The table functions that write, need to have tdata as a parameter, change tdata specifically withing the function, and also return tdata. If they don't write then use contents.

Only have parse and convert from the MdnTableContents type

Would indexing the files be of any benefit for any function?

Add in docs for spell checking using `:set spell` and `:h spell` and also `z=` for correcting misspelled words.
also,
https://github.com/ficd0/academic.nvim
https://github.com/psliwka/vim-dirtytalk

Check out xs-md https://github.com/RaquerLabs/xsmd/
Check out https://xwmx.github.io/nb/

Reference links will be good for having shorter lines lengths when linking stuff. They are different to footnotes because you can only have label, URI and title for reference links, whereas for footnotes you can have any text essentially

More footnotes references https://kramdown.gettalong.org/syntax.html#footnotes
