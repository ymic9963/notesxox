# nvim

Repo [here](https://github.com/ymich9963/nvim-config)
Try to **ALWAYS** navigate to the directory and _then_ `nvim .`
- ## Resources
- [ThePrimegen: 0 to LSP](https://youtu.be/w7i4amO_zaE?si=kRl4YnHnWtiU8wNM)
- [ThePrimegen's init.lua](https://github.com/ThePrimeagen/init.lua)
- [Why I Cant Stand IDE's After Using VIM (Good tips at the end)](https://www.youtube.com/watch?v=zPMPqzjM0Fw)
- [LSP Zero with lazy.vim](https://lsp-zero.netlify.app/v3.x/guide/lazy-loading-with-lazy-nvim.html)
- [Cursor Width](https://vi.stackexchange.com/questions/25757/changing-cursor-to-block-in-insert-mode-on-neovim)
- ## Plugins to Try
- [CLangd Extensions](https://github.com/p00f/clangd_extensions.nvim)
- [neovim-session-manager](https://github.com/Shatur/neovim-session-manager)
- [harpoon](https://github.com/ThePrimeagen/harpoon/tree/master)
- [VimTeX](https://github.com/lervag/vimtex)
- [Compile Commands Generator](https://github.com/leosmaia21/gcompilecommands.nvim)
- ## General Future Changes
- None?
- ## Key Combos
- `f(` :: find first bracket
- `vi(` :: select inside bracket
- `di(` :: delete inside bracket
- `ci(` :: delete and write inside bracket
- `va(` :: select block in bracket
- `_` :: go to first character
- `te` :: Terminal
- `:tabn` :: New tab
- `gt/T` :: next/previous tab
- `NUM gt` :: Go to tab NUM
- `CTRL+W h/j/k/l` :: Move in split windows
- `:sp/vs` :: Split windows horizontally/vertically
- `:e` :: Edit a file
- ## Remaps
- `CTRL+i` :: Global Indent (`gg=G`)
- `ESC + ESC` :: Exit terminal mode (`CTRL+\ CTRL+n`)
- `<leader> /` :: Comment
-
- ## Other helpful commands
- `LspInfo`: Check current LSP Server.
- `:e`: Reload a file