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
- [ ] Would it be possible to implement autocomplete of wikilink files and fragments?
- [ ] edit the location list in ToC browse so it looks nicer. See how they do the loclist [here](https://github.com/neovim/neovim/blob/master/runtime/lua/vim/lsp/handlers.lua#L297)
- [ ] Remove/fix references to scan_lines in docs

Markdown features that are simple to use but will implement for feature completion,
- [ ] [Block quotes](https://github.github.com/gfm/#block-quotes) would just be a block_quote_toggle command with no parsing. Essentially this would insert a > or remove it at the start of the line. No parsing would be necessary. it is stashed
- [ ] add math toggle for inline and fenced formatting

Have a command that can be used on CICD or regular, to convert all WikiLinks to inline links so that your notes can be browsed on a repository. Maybe the notes would be copied to another directory and then modified.

THIS COULD BE A SEPARATE THING ENTIRELY FROM MDNOTES but it seems to be something too complicated right now.

Have wikilink convert_to_inline executed on all wikilinks in all Markdown files in a copied directory like a .browse directory. Could use the Python tree sitter bindings to write an initial concept for this as a separate tool. Call it BRON - browse notes on repo. Point of it would be to clone it and then just run it in CI.

bron <notes path> <output path>

if the same directory is used a flag --overwrite should be used to overwrite notes.

Python initially for a quick proof of concept then use Rust or C.

ACTUALLY you can checkout nvim as an action and then clone mdnotes and execute a lua script like how neovim does it for scripts/lintcommit.lua in their repo. Might be more lightweight than python lol. The script would be similar to mini.test script for mdnotes.

Features,
- [ ] mdnotes GUI?
- [ ] Supprt multi-line footnotes
- [ ] mdn fenced code block set lang command. then when toggling remember the toggled lang
- [ ] Universal undo
- [ ] Support settext headings

Fix,
- [ ] Asset commands should support both reference and inline links....

Refactoring,
- [ ] Should parse() for definition-based elements (footnoes, ref links) contain the definition in the parsed data?
- [ ] combine inline location and multiline location into just MdnLocation type like how treesitter does the locations
- [ ] Duplicate code for asset/wikilink.delete(), parse() functions and more!
- [ ] vim.fs.mkdir will be in 0.13 so use that when it comes
- [ ] Change vim.fn.cursor() to nvim_win_set_cursor()
- [ ] Change vim.fn.getpos() to XXX see :h getpos()
- [ ] Change vim.fn.col() to XXX see :h col()
- [ ] fcounter should be valid for multiple buffers because it gets reset at insert or renumber. If its not valid then add it to buf_footnotes to make it per buffer
- [ ] Use vim.pesc() in patterns?
- [ ] Check out vim.uri() and if it is useful

Random,
- [ ] checkout [Quartz](https://quartz.jzhao.xyz/) for having a GitHub pages that I can browse? Posted an issue because I don't want to put my files in a contents/ folder.
- [ ] view inline image links in a floatwin (kind of like lsp.hover maybe?) or could view in vsplit or hor split. Maybe leave this to renderers
- [ ] Have a parse_inline_element() function to parse any Markdown element. Maybe a check_inline_element() as well?
- [ ] Public/internal API boundary
- [ ] table.populate could have options for current row or current column
- [ ] statistics() is not using treesitter
- [ ] Add tests for failed parsing
- [ ] check out vim.regex

Attempted,
- [ ] Do the check_X_valid() functions even make sense to be used?
    - yes?
- [ ] mdn_grep does the temp list thing and also returns its qf list. Change how it is used everywhere
    - this did not make sense
