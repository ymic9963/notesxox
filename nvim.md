# nvim
My config repo [here](https://github.com/ymich9963/nvim-config).
[neovimcraft](https://neovimcraft.com/)

0.12 additions I will use,
	vim.pack, can maybe load plugins on command, see[ here](https://github.com/justinmk/config/blob/master/.config/nvim/init.lua#L309)
    search fuzzy find (see my reddit post)
	[netrw imporovements](https://github.com/neovim/neovim/pull/35736)
    [fillchar](https://www.reddit.com/r/neovim/comments/1nxzz9i/new_foldinner_fillchar/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button)
    [native fuzzy finder](https://cherryramatis.xyz/posts/native-fuzzy-finder-in-neovim-with-lua-and-cool-bindings/)
    built-in undo tree
    [pumborder](https://github.com/neovim/neovim/pull/25541)
    [highlight colours](https://www.reddit.com/r/neovim/comments/1moxwv9/hexadecimal_colors_in_v012_ootb/)
    [nvim DiffTool](https://github.com/neovim/neovim/commit/fec02ae8e411658a5f97291ac9d7cf7426f1fcbf)
    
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

## Plugins to Try
- [picker.nvim](https://github.com/santhosh-tekuri/picker.nvim)
- [colorful-menu.nvim](https://github.com/xzbdmw/colorful-menu.nvim)
- [hex.nvim](https://github.com/RaafatTurki/hex.nvim)
- [nvim-dap](https://github.com/mfussenegger/nvim-dap)

### Markdown plugins
Some are LSPs some are not,

- https://github.com/jakewvincent/mkdnflow.nvim
- https://github.com/iwe-org/iwe.nvim
- https://github.com/OXY2DEV/markview.nvim
- https://github.com/artempyanykh/marksman
    - Default TOML https://github.com/artempyanykh/marksman/blob/main/Tests/default.marksman.toml
    - r/neovim post https://www.reddit.com/r/neovim/comments/1n6pauz/marksman_lsp_replace_obsidian_with_neovim_for/
- https://github.com/Feel-ix-343/markdown-oxide
    - Default TOML https://oxide.md/Configuration
    - Setup example? https://www.markpitblado.me/blog/setting-up-markdown-oxide-to-better-integrate-neovim-with-obsidian/
- Might make my own?
    - Need an LSP to handle the LSP stuff which would be
        - Backlinks
        - Auto-completion
        - Renaming references in all notes
    - Plugin would handle,
        - Auto-pasting images (saving in a directory and pasting the path)
            - Create a Python script and use pyinstaller to make into an exe to ship with the plugin. This exe would return the copied file path in its stdout or None if no file path found.
            - The Python script would be the cross platform way of detecting the file path and then using that to get the file path of the copied file, and then copying it to the assets folder.
            - Check ChatGPT chat for how to
            - Return all file paths but only use one in the plugin
        - Viewing images, either with snacks.image or opening the image
        - DONE Auto-hyperlinks
        - DONE Set the homepage i.e. index.md
        - DONE Backlinks can be done with vimgrep and quickfix list, also done with `grr`.
        - DONE Can have outliner feature
        - For Windows, can use `start` PowerShell command to open anything with the default viewer.
            - See my issue here for vim.ui.open https://github.com/neovim/neovim/issues/36293
        - called markdown-notes.nvim? `mdn`? md-notes?
        - Nice code [here](https://github.com/obsidian-nvim/obsidian.nvim/issues/386#issuecomment-3366111752) for opening images or paths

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
