# mdnotes.nvim
My markdown notes plugin
[Repo](https://github.com/ymich9963/mdnotes.nvim)

- [Structuring Neovim Lua plugins](https://zignar.net/2022/11/06/structuring-neovim-lua-plugins/) 
- See my issue here for vim.ui.open https://github.com/neovim/neovim/issues/36293
- Nice code [here](https://github.com/obsidian-nvim/obsidian.nvim/issues/386#issuecomment-3366111752) for opening images or paths
- Plugin inspo,
    - [timantipov/md-table-tidy.nvim](//github.com/timantipov/md-table-tidy.nvim)
    - [ekickx/clipboard-image.nvim](https://github.com/ekickx/clipboard-image.nvim)
    - [nvim-telekasten/telekasten.nvim](https://github.com/nvim-telekasten/telekasten.nvim)
        - Also implements [pasting the image](https://github.com/nvim-telekasten/telekasten.nvim/blob/main/lua/telekasten.lua#L406)
    - [yousefhadder/markdown-plus.nvim](https://github.com/yousefhadder/markdown-plus.nvim)

## Todo for V1 !!!!!!!!!!
- [x] Opening notes in split windows
- Are commands a bit too much?
    - Maybe categorise them based on their file or function?
    - e.g. either Mdn table.move_column or Mdn table move_column
        - table, open, toc_generate, formatting, inline_link, history, assets, wikilink, journal, home 
- Mdn hyperlink_rename
- Mdn hyperlink_relink
- Heading navigation 
- Improve outliner mode 
    - Fix indentation of parent item 
    - Maybe make this default behaviour when using lists? 
- Tables,
    - Columns 
        - [x] Duplicate column
        - [x] alignment 
        - [x] moving left or right
        - [x] deleting
    - [x] Make docs show how you should use tables and how the column and row commands blend with the Neovim motions
- Rename hyperlink stuff to inline link?
- Mdn search using vimgrep?
- Allow visual column bold?
- Research using zk with mdnotes 
- Download website source?
    - This would be per link so vimgrep can be used
- Unformat selection
- Normalise link and convert to gfm
    - have two commands, one to normalise links so that they obey the spec and another to convert link to gfm
    - normalise would be changing the \ to / , checking if file exists, and adding < > 
    

## LSPs
Using LSPs is recommended with mdnotes. Recommended ones are,
- [marksman](https://github.com/artempyanykh/marksman)
    - [Default TOML](https://github.com/artempyanykh/marksman/blob/main/Tests/default.marksman.toml)
    - [r/neovim post](https://www.reddit.com/r/neovim/comments/1n6pauz/marksman_lsp_replace_obsidian_with_neovim_for/)
- [markdown-oxide](https://github.com/Feel-ix-343/markdown-oxide)
    - [Default TOML](https://oxide.md/Configuration)
    - [Setup example?](https://www.markpitblado.me/blog/setting-up-markdown-oxide-to-better-integrate-neovim-with-obsidian/)

Ideally an LSP should handle,
- Backlinks
- Auto-completon
- Renaming references in all notes

Image support
- [3rd/image.nvim](https://github.com/3rd/image.nvim)
    - Does not seem to support Windows because of `ioctl` utility
- [folke/snacks.image](https://github.com/folke/snacks.nvim/blob/main/docs/image.md)
    - Need to figure out how it works or maybe even install it with ImageMagick
    - Source code [here](https://github.com/folke/snacks.nvim/tree/main/lua/snacks/image)
- PowerShell module to support images in Terminal (???)
    - [trackd/Sixel](https://github.com/trackd/Sixel)

Also do this https://github.com/lumen-oss/nvim-best-practices
