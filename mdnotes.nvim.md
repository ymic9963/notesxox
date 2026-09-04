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

Markdown related notes,
- [ ] Supprt multi-line footnotes
- [ ] Support reference link titles
- [ ] [Block quotes](https://github.github.com/gfm/#block-quotes)
- [ ] LaTeX math or any other type of math

Refactoring,
- [ ] vim.fs.mkdir will be in 0.13 so use that when it comes
- [ ] Change vim.fn.cursor() to nvim_win_set_cursor()
- [ ] Change vim.fn.getpos() to XXX see :h getpos()
- [ ] Change vim.fn.col() to XXX see :h col()
- [ ] See :h pos() for info for how to use let region = getregionpos(getpos('v'), getpos('.'))
- [ ] fcounter should be valid for multiple buffers because it gets reset at insert or renumber. If its not valid then add it to buf_footnotes to make it per buffer

Do issues for if won't fix
- [ ] Asset commands should support both reference and inline links....
- [ ] Would it be possible to implement autocomplete of wikilink files and fragments?

Random features,
- [ ] Have a parse_inline_element() function to parse any Markdown element. Maybe a check_inline_element() as well?
- [ ] Should parse() for definition-based elements (footnoes, ref links) contain the definition in the parsed data?
- [ ] Move RATIONAL and TIPS into mdnotes.txt?
 
0.4 picker update,
- [ ] **Make GIFs or .MOVs. Upload videos in an issue and then use the resulting link in the README. To make the video, I could have a demo() function that creates a new scratch buffer and showcases Mdnotes by running the commands. This function/command would then be tested for**
- [ ] Try mdnotes without markdown oxide. 
- [ ] Math doesn't render nicely on GitHub? Figure out why
- [ ] See issues

0.5, treesitter update
- get_text_in_pattern() would be replaced by a get_text_treesitter() function. Then this will be used inside new parse() functions to return the same object. Maybe rename the old ones to parse_re() and parse_ts(). Maybe rename get_text_in_pattern() to get_text_re() and get_text_ts()? There will be one func() that will be a wrapper for func_ts() and func_re().
- add config option to enable either legacy regex or treesitter parsing. Default should be detected automatically.
