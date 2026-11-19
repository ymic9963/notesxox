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

Features,
- [ ] Supprt multi-line footnotes
- [ ] Support reference link titles
- [ ] [Block quotes](https://github.github.com/gfm/#block-quotes)
- [ ] LaTeX math or any other type of math
- [ ] Support reference link shortcut links
- [ ] mdn fenced code block set lang command. then when toggling remember the toggled lang
- [ ] Universal undo
- [ ] edit the location list in ToC browse so it looks nicer. See how they do the loclist [here](https://github.com/neovim/neovim/blob/master/runtime/lua/vim/lsp/handlers.lua#L297)
- [ ] rl opts.keep_pointy_brackets does nothing lol
- [ ] global function for checking and removing pointy brackets
- [ ] have a command that can be used on CICD or regular, to convert all WikiLinks to inline links so that your notes can be browsed on a repository

Refactoring,
- [ ] vim.fs.mkdir will be in 0.13 so use that when it comes
- [ ] Change vim.fn.cursor() to nvim_win_set_cursor()
- [ ] Change vim.fn.getpos() to XXX see :h getpos()
- [ ] Change vim.fn.col() to XXX see :h col()
- [ ] fcounter should be valid for multiple buffers because it gets reset at insert or renumber. If its not valid then add it to buf_footnotes to make it per buffer
- [ ] Use vim.pesc() in patterns?
- [ ] Check out vim.uri() and if it is useful

Fix,
- [ ] Asset commands should support both reference and inline links....
- [ ] Duplicate code for asset/wikilink.delete(), parse() functions and more!

Random,
- [ ] combine inline location and multiline location into just MdnLocation type like how treesitter does the locations
- [ ] Would it be possible to implement autocomplete of wikilink files and fragments?
- [ ] view inline image links in a floatwin (kind of like lsp.hover maybe?) or could view in vsplit or hor split
- [ ] Do the check_X_valid() functions even make sense to be used?
- [ ] Have a parse_inline_element() function to parse any Markdown element. Maybe a check_inline_element() as well?
- [ ] Should parse() for definition-based elements (footnoes, ref links) contain the definition in the parsed data?
- [ ] Public/internal API boundary
- [ ] table.populate could have options for current row or current column
- [ ] statistics() is not using treesitter
- [ ] make docs api have the same sequence as the lua dir file order
- [ ] Add tests for failed parsing
- [ ] mention that LSPs are optional and would only contribute autocompletion unless prefer_lsp = true
- [ ] check out vim.regex

Attempted,
- [ ] mdn_grep does the temp list thing and also returns its qf list. Change how it is used everywhere
    - this did not make sense
- [ ] have globals per file to make it easier to read, see [here](https://github.com/neovim/neovim/blob/master/runtime/lua/vim/lsp/handlers.lua).
    - Attempted this but I think it's best to require each time we need a different module so that the values are as current as possible. For example having a global cwd had issues.
