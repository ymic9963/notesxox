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

Reference links will be good for having shorter lines lengths when linking stuff. They are different to footnotes because you can only have label, URI and title for reference links, whereas for footnotes you can have any text essentially

## General todo
**Make sure to add issues before doing these!!!!!**

- vim.fs.mkdir will be in 0.13 so use that when it comes
- Support reference link titles
- Set mark for reference_link go_to_definition so that you can jump back. Tried this but couldn't figure it out...
- Create jobs so that the user can still use Neovim while a command is executed
- [Block quotes](https://github.github.com/gfm/#block-quotes)
- LaTeX math or any other type of math
- Asset commands should support both reference and inline links....
- wikilink.delete() should delete current buffer's file?
- If link is the same it should not appear in wildmenu twice
- Unsilent all mdn_grep calls so that progress is kind of shown in the cmdline?

 1.2 footnotes, reference link, code blocks update. Implementing progress messages,
- [ ] Footnotes...
- [ ] Use progress messages for show_references, rename_references, undo_rename, unused delete, unused move. This might not be possible, but at least the status message should be better.
- [ ] See issues

1.3 picker update,
- Validate inputs
- API example to organise all reference links in order of appearance at the bottom of the file
- Pickers
- Document the picker functions
- Spelling
- [ ] See issues
