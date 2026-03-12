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
- [x] Improve outliner mode 
- [x] Tables,
    - [x] Columns 
    - [x] Make docs show how you should use tables and how the column and row commands blend with the Neovim motions
- [x] Mdn search using vimgrep?
- [x] Allow visual column bold?
- [x] Research using zk with mdnotes 
    - [ ] Ask for community input on this 
- [x] Rename hyperlink stuff to inline link?
- [x] Allow visual column bold?
- [x] Download website html?
- [x] Unformat lines
- [x] Mdn wikilink delete - also deletes file
- [x] Improve formatting.delete() functions 
- [x] Write data loss disclaimer 
- [x] Add more rendering plugins
- [x] Should validate() be used for all inline link functions?
- [x] Rename sections to fragments? See GFM [here](https://github.github.com/gfm/#example-510) 
- [x] Rename dest to uri ? 
- [x] Valid checkhealth. Maybe leave all checks to that?
- [x] Join move_unused and cleanup_unused 
- [x] wikilink normalize and/or normalize the link internally? 
- [x] When relink/rename use the current text in the input 
- [x] Rename any italics or bold references to emphasis or whatever the terms are 
- [x] Implement autolinks https://github.github.com/gfm/#autolinks 
- [x] Talk about inline_link.validate()
- [x] Write functions to reuse code 
- [x] Fix link stuff not working in formatting.md
- [x] Talk about i_CTRL+T  i_CTRL+D and << or >> in tips
- [x] Mdn wikilink show_orphans - output orphans to the user
- [x] How does inline link stuff work on image links?
- [x] home open_folder
- [x] Follow :h lua-plugin guide, mainly using the annotations <https://luals.github.io/wiki/annotations/>
- [x] Maybe use both * and _ in the strong and emphasis patterns so the user config is not used
- [x] Add disable all autocmds
- [x] Remove fullstops from vim.notify 
- [x] Maybe update README desc? 
- [x] rename insert_file_behaviour to asset_insert_behaviour 
- [x] Check MD term usage is correct everywhere!!!!!! 
- [x] Figure out a way for notes with directories? Make note that directory structure can be different but wikilinks need to be paths. Also make to use absolute assets path if using nested notes. Test this!!! also check using netrw_keepdir 
- [x] WikiLinks references with sections also get renamed
- [x] WikiLinks, original buffer before renaming must be closed and then the new ones should be saved. This is a problem because the file gets renamed but the buffer is still loaded, so once a :wa is used then the old file is saved again.
- [x] Add good issue template with minimal.lua 
- [x] ...Tests? 
- [x] Figure out Osascript 
- [x] Create a J mapping that removes ordered and unordered lists (is it already implemented?)
- [x] Use scripts to get the asset file paths
- [x] Specify toc depth with command or function 
- [x] Sorting tables by column using table.sort(). Also allow using a custom function
- [x] Fix cursor for task lists staying on same character
- [x] Test assets to see if both absolute and relative paths are possible
- [x] Create an open_containing_folder() for opening the current folder of the current file. Remove the same function from the index file.
- [x] Check autocmd related settings outside of autocmds
- [x] Add command for manual parsing of sections
- [x] Mention index and journal files can be absolute or relative
- [x] Add assets delete which would either use rm or mv to a garbage folder 
- [x] Create Mdn command function e.g. mdn_create_user_command()
- [x] Function get_md_files_current_dir()
- [x] Mdn wikilink annihilate_orphans - delete pages that are not referenced anywhere. Or maybe have a get_orphans() and then let the user use that for themselves
- [x] Improve journal insert_entrry(). Make it open the journal file when executed and check if the first line is the output of strftime() so that an entry is made automatically when executing the command.
- [x] Journal insert entry can also be a function?  Same with assets path? Mention dynamic asset paths
- [x] Check strong emphasis format 
- [x] The under cursor functions should allow the cursor to be moved, maybe have a opts specifically for location
- [x] Rename class names to mdn.whatever
- [x] Add column locations or setting cursor location to certain functions
- [x] Expose useful functions. Use an opts table and validate input. If it is a string input that modifies function behaviour, it should be in opts.
- [x] Check all functions are documented 
- [x] Have an edit_cell() function
- [x] insert_row() for inserting rows at different positions in the table. Defaults to appending a row at the end of the table. Need to adapt insert_row_above/below around this function. Do same concept but for columns. These insert functions will allow using a table to insert data as well as an empty row/column.
- [x] Make table functions able to pass a tdata object around and optionally not write to buffer
- [x] Create an example for getting the wordcount of all files in the cwd, creating a table for them, and sorting by descending.
- [x] Add ci/cd
- [ ] Create issues for all new version stuff. Also delete that one that is not a bug but an enhancement
 
The table functions that write, need to have tdata as a parameter, change tdata specifically withing the function, and also return tdata. If they don't write then use contents.

Only have parse and convert from the MdnTableContents type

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
