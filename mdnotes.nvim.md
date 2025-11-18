# mdnotes.nvim
My markdown notes plugin
[Repo](https://github.com/ymich9963/mdnotes.nvim)

- See my issue here for vim.ui.open https://github.com/neovim/neovim/issues/36293
- Nice code [here](https://github.com/obsidian-nvim/obsidian.nvim/issues/386#issuecomment-3366111752) for opening images or paths
- Plugin inspo,
    - [timantipov/md-table-tidy.nvim](//github.com/timantipov/md-table-tidy.nvim)
    - [ekickx/clipboard-image.nvim](https://github.com/ekickx/clipboard-image.nvim)
    - [nvim-telekasten/telekasten.nvim](https://github.com/nvim-telekasten/telekasten.nvim)
        - Also implements [pasting the image](https://github.com/nvim-telekasten/telekasten.nvim/blob/main/lua/telekasten.lua#L406)
    - [yousefhadder/markdown-plus.nvim](https://github.com/yousefhadder/markdown-plus.nvim)

## LSPs
Using LSPs is recommended with mdnotes. Recommended ones are,
- [marksman](https://github.com/artempyanykh/marksman)
    - [Default TOML](https://github.com/artempyanykh/marksman/blob/main/Tests/default.marksman.toml)
    - [r/neovim post](https://www.reddit.com/r/neovim/comments/1n6pauz/marksman_lsp_replace_obsidian_with_neovim_for/)
- [markdown-oxide](https://github.com/Feel-ix-343/markdown-oxide)
    - [Default TOML](https://oxide.md/Configuration)
    - [Setup example?](https://www.markpitblado.me/blog/setting-up-markdown-oxide-to-better-integrate-neovim-with-obsidian/)

Ideally an LSP should handle,
- Backlinks
- Auto-completon
- Renaming references in all notes

- [ ] Write about notes directory structure

