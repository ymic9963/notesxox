# nvim
My config repo [here](https://github.com/ymich9963/nvim-config).
[neovimcraft](https://neovimcraft.com/)

[[mdnotes.nvim]]
[nanos.nvim](https://github.com/ymic9963/nanos.nvim) :: Note that Vim does not have treesitter support nor built-in LSP support!

## Resources
- [ThePrimegen: 0 to LSP](https://youtu.be/w7i4amO_zaE?si=kRl4YnHnWtiU8wNM)
    - [ThePrimegen's init.lua](https://github.com/ThePrimeagen/init.lua)
- [The Rad Lectures: You Don't Need Plugins: A NeoVim Config for Minimalists](https://www.youtube.com/watch?v=skW3clVG5Fo)
    - [init.lua shown in video](https://github.com/radleylewis/nvim-lite/blob/youtube_demo/init.lua)
- Sylvan Franklin
- [Why I Cant Stand IDE's After Using VIM (Good tips at the end)](https://www.youtube.com/watch?v=zPMPqzjM0Fw)
- [nvim-tree sitter Windows support](https://github.com/nvim-treesitter/nvim-treesitter/wiki/Windows-support)
- [Lazy User Events](https://lazy.folke.io/usage#-user-events)
- **Using MSYS2 clangd with nvim**,
    - Basically change the path mason automatically sets in `nvim-data\mason\bin\clang.cmd` to the msys2 path.
    - Make sure to download clang-tools-extra for clangd.
    - [My issue to clangd here](https://github.com/clangd/clangd/issues/2088#issuecomment-2218754233)
- [Netrw guide](https://vonheikemen.github.io/devlog/tools/using-netrw-vim-builtin-file-explorer/)
- [why i got rid of all my neovim plugins](https://yobibyte.github.io/vim.html)
- [Structuring Neovim Lua plugins](https://zignar.net/2022/11/06/structuring-neovim-lua-plugins/) 
- [fillchar](https://www.reddit.com/r/neovim/comments/1nxzz9i/new_foldinner_fillchar/)
- [Vim regex uses](https://www.reddit.com/r/neovim/comments/1ua4d42/vim_regex_is_just_awesomeness_10_examples/)
- [Tips for C/C++ Developers](https://gasparvardanyan.github.io/blog/tips-for-cpp-developers/)
- [Interactive terminal theme generator](https://colorterm.fly.dev)
- [Structuring Neovim Lua Plugins](https://zignar.net/2022/11/06/structuring-neovim-lua-plugins/)

### Fonts
- [BDF Font Catalogue](https://ha1tch.github.io/bdf-fonts/font_catalogue.html)
- [Comic Sans Mono Font](https://dtinth.github.io/comic-mono-font/)
- [Monaspace](https://monaspace.githubnext.com/)

## Plugins to Try
- [picker.nvim](https://github.com/santhosh-tekuri/picker.nvim)
- [colorful-menu.nvim](https://github.com/xzbdmw/colorful-menu.nvim)
- [hex.nvim](https://github.com/RaafatTurki/hex.nvim)
- [nvim-dap](https://github.com/mfussenegger/nvim-dap)
- [neovim-tips](https://github.com/saxon1964/neovim-tips)
- [neoscroll.nvim](https://github.com/karb94/neoscroll.nvim) 
- [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects/tree/main) 
- [smear-cursor.nvim](https://github.com/sphamba/smear-cursor.nvim) 
- [aneo.nvim](https://github.com/AmanBabuHemant/aneo.nvim) 
- [aerial.nvim](https://github.com/stevearc/aerial.nvim) 
- [hardtime.nvim](https://github.com/m4xshen/hardtime.nvim) 
- [docpair.nvim](https://github.com/IstiCusi/docpair.nvim) 
- [checkmate.nvim](https://github.com/bngarren/checkmate.nvim) 
- [neovim-tips](https://github.com/saxon1964/neovim-tips) 
- [LuaSnip](https://github.com/L3MON4D3/LuaSnip) 
- [nvim-dap](https://github.com/mfussenegger/nvim-dap) 
- [plainline](github.com/eduardo-antunes/plainline) 
- [modal](https://github.com/neo451/modal): lua port of tidal
- [penview.nvim](https://github.com/vihu/penview.nvim)
- [live-server.nvim](https://github.com/selimacerbas/live-server.nvim)
- [milli.nvim](https://github.com/Amansingh-afk/milli.nvim) ASCII art splash screen
- [select-undo.nvim](https://github.com/SunnyTamang/select-undo.nvim)
- [neaterm.nvim](https://github.com/Dan7h3x/neaterm.nvim)

## Interesting Stuff
- Select text and do `g?` to encode using `rot13`.
- Use `:read` to input stuff from another file into the current buffer.
- Use `:edit <webpage>` and paste a link to edit the html code.
- Use `:TOhtml` to convert current buffer to html.
- Use `vimgrep <text> %` to search for something in the current file and have the results appear in the quickfix list
- Use `:cope` and `:cl` to open quickfix list, use `:ccl` to close.
- Use `:make` to execute build scripts and to have the result populate the quickfix list
- Use the `after/ftplugin` directory for filetype-specific configuration. Name a file `<type>.lua` where `<type>` is the value returned from `:set ft?` from the buffer of the desired filetype.
- [`exrc`](https://neovim.io/doc/user/options.html#%27exrc%27) for project-specific configs 
- Use `:h index.txt` for info on default keymappings
- Use `:map` for custom keymaps
- Use `CTRL-F` while in cmdline or `q:` in Normal mode to open the command-line window. Commands can be edited there and you can press Enter on one to execute. ([Source](https://vi.stackexchange.com/questions/31465/can-the-command-line-be-edited-navigated-using-vim-commands))
- Using `g` to execute commands on different patterns, e.g. `:g/pattern/d` to delete all lines matching `pattern`. ([Source](https://vim.fandom.com/wiki/Power_of_g))
- Use `vnew` or `enew` to use scratch buffers.
- Use [marks](https://neovim.io/doc/user/usr_03/#_using-marks) by doing `mLETTER` and then jumping to that mark with `LETTER

## Key Combos
- `0` :: start of line
- `^` :: jump to first non blank character of line
- `$` :: jump to end of line
- `.` :: repeat last command
- `ciw` :: change entire word
- `C` :: change till end of line
- `ce` :: change to the end of word
- `zz` :: centre cursor on screen
- `M` :: move to middle of the screen
- `fx` :: find first x, the use `;` to find the next occurrence on the line
- `vi(` :: select inside bracket
- `di(` :: delete inside bracket
- `ci(` :: change inside bracket
- `va(` :: select block in bracket
- `_` :: go to first character
- `gt/T` :: next/previous tab
- `CTRL+v` :: start visual block mode
- `NUM gt` :: Go to tab NUM
- `CTRL+W h/j/k/l` :: Move in split windows
- `g*` :: Find keyword
- `[ or ]<SPACE>` :: Adds a line above or below the current line
- `CTRL + ]` :: Go to definition. Use `CTRL + T` to go back.
- Substitution,
    - `:.,+4s/foo/bar/g` :: Substitute foo and current line and next 4 lines.
    - `:s/\<foo\>/bar/` :: Substitute words with the pattern foo.
    - `:.,$s/foo/bar/` :: Substitute foo from current line until end of line.
    - `:3,10s/foo/bar/g` :: Substitute foo from line 3 to line 10.
- `van` treesitter parent node incremental selection, there are more
- `]p` to paste to current indent, can also just paste, select line, and press `=`
- [Vim Cheat Sheet](https://vim.rtorr.com/)

### LSP
- `gd` :: Go to definition
- `K` :: Display info in float window
- `[d` :: Go to next diagnostic
- `]d` :: Go to previous diagnostic

## Colorschemes
- Open vim and do `:so $VIMRUNTIME/syntax/hitest.vim`.
- Go to `Program Files/Neovim/share/nvim/runtime/colors/` for examples.
- To see the colour of a highlight group do `:verbose hi <group>`.
- `:InspectTree` to inspect the highlight groups.
- `:help highlight-args` to see the different arguments for highlight groups
- `:help highlight-groups` and `:help treesitter-highlight-groups`

