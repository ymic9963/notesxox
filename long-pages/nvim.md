# nvim
My config repo [here](https://github.com/ymich9963/nvim-config).
[neovimcraft](https://neovimcraft.com/)

## Resources
- [ThePrimegen: 0 to LSP](https://youtu.be/w7i4amO_zaE?si=kRl4YnHnWtiU8wNM)
    - [ThePrimegen's init.lua](https://github.com/ThePrimeagen/init.lua)
- [The Rad Lectures: You Don't Need Plugins: A NeoVim Config for Minimalists](https://www.youtube.com/watch?v=skW3clVG5Fo)
    - [init.lua shown in video](https://github.com/radleylewis/nvim-lite/blob/youtube_demo/init.lua)
- [Why I Cant Stand IDE's After Using VIM (Good tips at the end)](https://www.youtube.com/watch?v=zPMPqzjM0Fw)
- [Cursor Width](https://vi.stackexchange.com/questions/25757/changing-cursor-to-block-in-insert-mode-on-neovim)
- [nvim-tree sitter Windows support](https://github.com/nvim-treesitter/nvim-treesitter/wiki/Windows-support)
- [nvim-lspconfig Configurations](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)
- [nvim-lspconfig and nvim-cmp setup](https://vonheikemen.github.io/devlog/tools/setup-nvim-lspconfig-plus-nvim-cmp/)
- [NVim Events](https://neovim.io/doc/user/autocmd.html#_5.-events)
    - Can use lazy.nvim and start plugins based on events, file types, and commands.
- [lazy.nvim Examples](https://lazy.folke.io/spec/examples)
- [lazy.nvim Plugin Spec](https://lazy.folke.io/spec)
- [Lazy User Events](https://lazy.folke.io/usage#-user-events)
- [NeoVim Events](https://neovim.io/doc/user/autocmd.html#BufEnter)
- ['LazyFile' Event](https://github.com/LazyVim/LazyVim/discussions/1583)
- ['VeryLazy' Event](https://github.com/folke/lazy.nvim/discussions/518)
- [LazyVim Repo for inspo](https://github.com/LazyVim/LazyVim/tree/main/lua/lazyvim/plugins)
- [NVim standard paths](https://neovim.io/doc/user/starting.html#standard-path)
- [NVim substitute flags](https://neovim.io/doc/user/change.html#%3As_flags)
- **Using MSYS2 clangd with nvim**,
    - Basically change the path mason automatically sets in `nvim-data\mason\bin\clang.cmd` to the msys2 path.
    - Make sure to download clang-tools-extra for clangd.
    - [My issue to clangd here](https://github.com/clangd/clangd/issues/2088#issuecomment-2218754233)

## Plugins to Try
- [x] [CLangd Extensions](https://github.com/p00f/clangd_extensions.nvim)
    - Extensions don't look too useful.
- [VimTeX](https://github.com/lervag/vimtex)
- [Compile Commands Generator](https://github.com/leosmaia21/gcompilecommands.nvim)
- [nvim-lint](https://github.com/mfussenegger/nvim-lint)
    - Lazy.plugin example [here](https://www.lazyvim.org/plugins/linting)
- [x] [lspkind.nvim](https://github.com/onsails/lspkind.nvim)
- [noice.nvim](https://github.com/folke/noice.nvim)
- [x] [nvim-navic](https://github.com/SmiteshP/nvim-navic)
    - Added nvim-treesitter-context
- [x] vim-obsession
- [hover.nvim](https://github.com/lewis6991/hover.nvim)
- [mini.nvim](https://github.com/echasnovski/mini.nvim)
- [snacks.nvim](https://github.com/folke/snacks.nvim)
- [hex.nvim](https://github.com/RaafatTurki/hex.nvim)
- [**pathfinder.nvim**](https://github.com/HawkinsT/pathfinder.nvim)
- [NeogitOrg/neogit](https://github.com/NeogitOrg/neogit)
    - [My Neovim Git Setup](https://medium.com/unixification/my-neovim-git-setup-ba918d261cb6)
- [stevearc/conform.nvim](https://github.com/stevearc/conform.nvim)
    - Code formatting
- [**vuciv/golf**](https://github.com/vuciv/golf)
    - Vim minigames
- [**folke/zen-mode**](https://github.com/folke/zen-mode.nvim)
    - VS Code zen mode

## General Future Changes
- [x] Try to find a way to show docs with functions inside nvim.
    - Using LSP with `K` while hovering over a function in normal mode.
- [x] Figure out undotree
    - Needed to have a `diff.exe`
- [x] Ship a tree sitter cli like I do with diff
- Have a pwsh script for setting up which would include putting the path variable for the bin path
- [x] Have some default LSPs, with Mason Installer Tools
- NVim also needs a compiler to run some parsers, ship that as well?
- [x] [cmp menu appearance](https://github.com/hrsh7th/nvim-cmp/wiki/Menu-Appearance)
    - Use `link` with colorscheme like shown here.
    - [x] Change selection colour or icon colours.
- [Use 0.11 features](https://gpanders.com/blog/whats-new-in-neovim-0-11/)
    - [x] vim.lsp.config() and Mason enables the LSPs
    - Check for auto completion
    - [Reddit post](https://www.redditmedia.com/r/neovim/comments/1jkd3al/neovim_011_is_here/)
- Use a DAP/debugger.

## Interesting Stuff
- Select text and do `g?` to encode using `rot13`.
- Use `:read` to input stuff from another file into the current buffer.
- Use `:edit <webpage>` and paste a link to edit the html code.
- Use `:TOhtml` to convert current buffer to html.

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
- `fx` :: find first x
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
- Subsitution,
    - `:.,+4s/foo/bar/g` :: Substitute foo and current line and next 4 lines.
    - `:s/\<foo\>/bar/` :: Substitute words with the pattern foo.
    - `:.,$s/foo/bar/` :: Substitute foo from current line until end of line.
    - `:3,10s/foo/bar/g` :: Substitute foo from line 3 to line 10.
- [Vim Cheat Sheet](https://vim.rtorr.com/)

## Remaps
- `CTRL+i` :: Auto-indent and go back to position (`gg=G```)
- `ESC + ESC` :: Exit terminal mode (`CTRL+\ CTRL+n`)
- `<leader>re` :: Types `:%s/<cword>/` which gets the current word under cursor and then the word to replace it is typed. Remember to use `/g` for global or `/gc` to confirm all replacements.
### LSP
    - `gd` :: Go to definition
    - `K` :: Display info in float window
    - `[d` :: Go to next diagnostic
    - `]d` :: Go to previous diagnostic

## Plugin Remaps
- `CTRL+x CTRL+g`:: Fuzzy complete path, start typing directory and use command
- `CTRL+x CTRL+f`:: Fuzzy complete file, start typing directory and use command
- `CTRL+o `:: Fuzzy resume
- `CTRL+f `:: Fuzzy find files
- `gc` :: Line comment
- `gb` :: Block comment
- `<leader> H` :: Alpha home
- `<leader> o` :: Oil directory
- `~` :: Set Oil to current directory
- `g\` :: Get trash from current buffer

## Other helpful commands
- `:LspInfo`: Check current LSP Server.
- `:e`: Reload a file
- `:te` :: Terminal
- `:tabn` :: New tab
- `:sp/vs` :: Split windows horizontally/vertically
- `:.,+NUMs/foo/bar/gc` :: Replace `foo` with `bar` from the current line up to `NUM`; `g` is global (unecessary?) and `c` is to confirm each replacement. ([Source](https://linuxize.com/post/vim-find-replace/))
- To check startup time,
    - Do `nvim FILE --startuptime ./log.txt`
    - Use vim-startuptime and do inside vim `:StartupTime --input-file log.txt`
- With fugitive use `:Gdiffsplit` to view a nice diff.

## Colorschemes
- Open vim and do `:so $VIMRUNTIME/syntax/hitest.vim`.
- Go to `Program Files/Neovim/share/nvim/runtime/colors/` for examples.
- `:InspectTree` to inspect the highlight groups.
- `:help highlight-args` to see the different arguments for highlight groups
- `:help highlight-groups` and `:help treesitter-highlight-groups`
