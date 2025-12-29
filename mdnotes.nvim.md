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
- [x] Are commands a bit too much?
- [x] Rename hyperlink stuff to inline link?
- [x] Mdn wikilink create - also creates file?
- [x] Mdn inline_link rename
- [x] Mdn inline_link relink
- [x] Mdn inline_link normalise
- [x] Mdn inline_link validate
- [x] Heading navigation 
- [x] Mdn inline_link convert_to_gfm
- Improve outliner mode 
    - Fix indentation of parent item 
    - Maybe make this default behaviour when using lists? 
    - Talk about i_CTRL+T  i_CTRL+D and << or >>
- [x] Tables,
    - [x] Columns 
    - [x] Make docs show how you should use tables and how the column and row commands blend with the Neovim motions
<<<<<<< HEAD
- [x] Mdn search using vimgrep?
- [x] Allow visual column bold?
- [x] Research using zk with mdnotes 
    - [ ] Ask for community input on this 
- Download website source and place in assets?
- [x] Rename hyperlink stuff to inline link?
- Mdn search using vimgrep?
- [x] Allow visual column bold?
- Research using zk with mdnotes 
- Download website source?
    - This would be per link so vimgrep can be used
    - Example for downloading the html 
    -  e https://en.wikipedia.org/wiki/Power_amplifier_classes
    - DeleteInactiveBuffers
    - w https___en.wikipedia.org_wiki_Power_amplifier_classes.html
    - lua vim.ui.open(vim.api.nvim_buf_get_name(0))
- Unformat selection
- [x] Mdn wikilink delete - also deletes file
- Mdn wikilink prune - delete pages with no references
- Write data loss disclaimer 
- ...Tests? 
- [x] Add more rendering plugins
- [x] Should validate() be used for all inline link functions?
- Rename sections to fragments? See GFM [here](https://github.github.com/gfm/#example-510) 
- Rename dest to uri ? 
- Valid checkhealth
- Join move_unused and cleanup_unused 
- wikilink normalize and/or normalize the link internally? 
- Figure out a way for notes with directories?
    - Make note that directory structure can be different but wikilinks need to be paths. Also make to use absolute assets path if using nested notes. Test this!!! 
    - also check using netrw_keepdir 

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
