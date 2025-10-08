# nvim
My config repo [here](https://github.com/ymich9963/nvim-config).
[neovimcraft](https://neovimcraft.com/)

0.12 additions I will use,
	vim.pack
    search fuzzy find (see reddit post)
	netrw imporovements
    [fillchar](https://www.reddit.com/r/neovim/comments/1nxzz9i/new_foldinner_fillchar/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
    
## Resources
- [ThePrimegen: 0 to LSP](https://youtu.be/w7i4amO_zaE?si=kRl4YnHnWtiU8wNM)
    - [ThePrimegen's init.lua](https://github.com/ThePrimeagen/init.lua)
- [The Rad Lectures: You Don't Need Plugins: A NeoVim Config for Minimalists](https://www.youtube.com/watch?v=skW3clVG5Fo)
    - [init.lua shown in video](https://github.com/radleylewis/nvim-lite/blob/youtube_demo/init.lua)
- Sylvan Franklin
- [Why I Cant Stand IDE's After Using VIM (Good tips at the end)](https://www.youtube.com/watch?v=zPMPqzjM0Fw)
- [nvim-tree sitter Windows support](https://github.com/nvim-treesitter/nvim-treesitter/wiki/Windows-support)
- [nvim-lspconfig Configurations](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)
- [nvim-lspconfig and nvim-cmp setup](https://vonheikemen.github.io/devlog/tools/setup-nvim-lspconfig-plus-nvim-cmp/)
- [NVim Events](https://neovim.io/doc/user/autocmd.html#_5.-events)
    - Can use lazy.nvim and start plugins based on events, file types, and commands.
- [lazy.nvim Examples](https://lazy.folke.io/spec/examples)
- [lazy.nvim Plugin Spec](https://lazy.folke.io/spec)
- [Lazy User Events](https://lazy.folke.io/usage#-user-events)
- [NVim standard paths](https://neovim.io/doc/user/starting.html#standard-path)
- [NVim substitute flags](https://neovim.io/doc/user/change.html#%3As_flags)
- **Using MSYS2 clangd with nvim**,
    - Basically change the path mason automatically sets in `nvim-data\mason\bin\clang.cmd` to the msys2 path.
    - Make sure to download clang-tools-extra for clangd.
    - [My issue to clangd here](https://github.com/clangd/clangd/issues/2088#issuecomment-2218754233)
- [Netrw guide](https://vonheikemen.github.io/devlog/tools/using-netrw-vim-builtin-file-explorer/)

## Plugins to Try
**NONE**

## General Future Changes
- Use a DAP/debugger.

## Interesting Stuff
- Select text and do `g?` to encode using `rot13`.
- Use `:read` to input stuff from another file into the current buffer.
- Use `:edit <webpage>` and paste a link to edit the html code.
- Use `:TOhtml` to convert current buffer to html.
- Use `vimgrep <text> %` to search for something in the current file and have the results appear in the quickfix list
- Use `:cope` and `:cl` to open quickfix list, use `:ccl` to close.
- Use `:make` to execute build scripts and to have the result populate the quickfix list
- Use the `after/ftplugin` directory for filetype-specific configuration. Name a file `<type>.lua` where `<type>` is the value returned from `:set ft?` from the buffer of the desired filetype.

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
- [Vim Cheat Sheet](https://vim.rtorr.com/)

## Remaps
- `CTRL+i` :: Auto-indent and go back to position (`gg=G```)
- `ESC` :: Exit terminal mode (`CTRL+\ CTRL+n`)
- `<leader>re` :: Types `:%s/<cword>/` which gets the current word under cursor and then the word to replace it is typed. Remember to use `/g` for global or `/gc` to confirm all replacements.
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
