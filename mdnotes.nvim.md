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

## Post Description
Hi everyone. Yes this is another markdown notes plugin. However, this one is made for the user that wants to use only Neovim as a note taking application, therefore it is much more Neovim-centric. It is designed to only work for Markdown files and to be as out of your way as possible. It uses commands to execute functionality, and it has all the usual commands for tables, formatting, inline links, Table of Contents, heading navigation, auto-list continuation, etc. 

Where it shines is that it also provides better WikiLink support and asset management, as well as an Outliner mode. You can insert and delete files or images, which then go to your assets path, and it also helps you manage the unused assets. For WikiLinks you can show orphan pages, rename a page, show references, and follow them to their corresponding pages. It also treats each page as a point in your navigation history, so you can navigate forwards or backwards sequentially. For the Outliner mode, it has special indenting functions that get mapped and unamapped when you enter that mode.

I aim to support both the CommonMark link and the GFM link Markdown specs. This means that WikiLinks and inline links are able to be used with GFM-style fragments (e.g. `[[WikiLink#fragment-with-spaces]]`) or as-is fragments (e.g. `[[Wikilink#Fragment With Spaces]]`.

Important to note that I aim to have this plugin be compatible with other Markdown plugins that help with formatting, rendering, etc. so any compatibility issues please flag them up.

Most functions are exposed, meaning you can use them in your own way and create your own custom commands. 

Now here's a GIF showing some features because a plugin post without any colours will be a flop,

