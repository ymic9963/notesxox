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

Check out xs-md https://github.com/RaquerLabs/xsmd/
Check out https://xwmx.github.io/nb/

More footnotes references https://kramdown.gettalong.org/syntax.html#footnotes

## General todo
**Make sure to add issues before doing these!!!!!**

- [x] Rename all buffer number variables to buf like in Neovim
~~- Move populate_buf_fragments to the heading category?~~
- [x] Move parse_lines to the corresponding lua files but have it call the one from init.lua with the correct item parameter
- Think more about tags?
- [x] REMOVE go_to commmands and use the open/follow commands instead!!! If not hovering over the appropriate element, open the picker. This should be done for inline/reference/wikilinks
- Assets.delete does not handle reference links...
- [x] Instead of vim.cmd.redraw() do vim.cmd.echo(). Use grep to find where it's used and change it
~~- All parse functions should have a silent option, and output an error message it the element can't be parsed. They should return nil in this case so it can then be easily checked and returned from internal calls.~~
- Have an organise command that moves all reference links to the bottom of the file, in order of appearance or alphabetical - put this as API example
- [x] Update inline_link.md test file
- Document the picker functions
- vim.fs.mkdir will be in 0.13 so use that when it comes
- 1.2: Add reference links to statistics
- 1.2: Check for opts.silent for all functions with vim.notify
- Maybe use the qflist method in find_label() for other WikiLink stuff?
- Support reference link titles
- 1.2: Check if ipairs is necessary in certain for-loops
- 1.2: cur_col values for MdnInLineLocation should be `local col_start = locopts.col_start or vim.fn.col('.') local col_end = locopts.col_end or vim.fn.col('.') local cur_col = locopts.cur_col or math.floor((col_start + col_end)/2`
- 1.2: Update wikilink.follow() logic to be the same as inline/reference_link.open() logic
- 1.2: Change in get_text_in_pattern to, `local col_start = locopts.col_start or vim.fn.col('.') local col_end = locopts.col_end or vim.fn.col('.')` and remove if statement
- Maybe have an mdn_set_text() where it sets the text??
- 1.2: Have code blocks thing in the formatting where it inserts code blocks around selected lines


## Reference links notes
Reference links will be good for having shorter lines lengths when linking stuff. They are different to footnotes because you can only have label, URI and title for reference links, whereas for footnotes you can have any text essentially

- [ ] TESTS!!!!!!!!
- [ ] DOCUMENTATION!!!!!!
- [x] Make reference_link open behave the same as inline_link open
- [x] MERGE FROM MAIN!!!!!!!!!!!!!!!!!!!!!!!!!!
- [x] add insert/delete/toggle like inline links. This should insert/delete the entry as well as the link. Deleting should not remove the actual reference link because it might be used elsewhere. There should be a cleanup function that will get called on buffer save that will clean up unused reference link entries. Toggle therefore might not work in the context of reference links.
- [x] Have a global list of reference links that get populated with autocmds
- [x] ~~inline_link.open() should open both ref and inl links. Then it should be placed in init.lua.~~ I just have it separate for now and might change later
- [x] Link labels should be case insensitive
- [x] Make sure to add misc command for all autocmds for reference links
- [x] Insert should autocomplete the available reference links in the buffer
- [x] Have an update_definition command to update both label and destination of definition
- [x] Cleanup function should be manual? Use get_buf_reference_links and compare with the current buf_reference_link_definitions to remove unused definitions.
- [x] Have conversion between inline links and reference links
- [x] Have a show_links command to give a qf list of where the other links are in the document. This could be autocompleted. This could use :grep and then just remove the values that aren't reference links
- [x] Update definition should use not substitude......it interferes with other links in the file

Workflow would be...typing typing typing...reference link....gets created over highlighted text...update definition...change label or destination.


