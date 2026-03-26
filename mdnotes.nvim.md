# mdnotes.nvim
My markdown notes plugin
[Repo](https://github.com/ymich9963/mdnotes.nvim)

[Structuring Neovim Lua plugins](https://zignar.net/2022/11/06/structuring-neovim-lua-plugins/) 

Nice code [here](https://github.com/obsidian-nvim/obsidian.nvim/issues/386#issuecomment-3366111752) for opening images or paths

- Plugin inspo,
    - [timantipov/md-table-tidy.nvim](//github.com/timantipov/md-table-tidy.nvim)
    - [ekickx/clipboard-image.nvim](https://github.com/ekickx/clipboard-image.nvim)
    - [yousefhadder/markdown-plus.nvim](https://github.com/yousefhadder/markdown-plus.nvim)
    - [nvim-telekasten/telekasten.nvim](https://github.com/nvim-telekasten/telekasten.nvim)
        - Also implements [pasting the image](https://github.com/nvim-telekasten/telekasten.nvim/blob/main/lua/telekasten.lua#L406)
 
Image support
- [3rd/image.nvim](https://github.com/3rd/image.nvim)
    - Does not seem to support Windows because of `ioctl` utility
- [folke/snacks.image](https://github.com/folke/snacks.nvim/blob/main/docs/image.md)
    - Need to figure out how it works or maybe even install it with ImageMagick
    - Source code [here](https://github.com/folke/snacks.nvim/tree/main/lua/snacks/image)
- PowerShell module to support images in Terminal (???)
    - [trackd/Sixel](https://github.com/trackd/Sixel)

The table functions that write, need to have tdata as a parameter, change tdata specifically withing the function, and also return tdata. If they don't write then use contents.

Only have parse and convert from the MdnTableContents type

Would indexing the files be of any benefit for any function?

## Next version
- Support inline link titles
- Support reference links
- Support footnotes
- Better nested formatting
- Updating ToC in-place
- Figure out inline images showing in terminal
- Make toggling formats over format indicators more robust 
- Screenshot support
- Get all WikiLink connections for using in graphs
- Better journal templates
- Undo history for renaming
- Treesitter parsing


