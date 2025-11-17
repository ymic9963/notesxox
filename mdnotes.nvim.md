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

LSP is currently needed to handle,
- Finding [text](#link) definitions with vim.lsp.buf.definition()

Ideally an LSP should handle,
- Backlinks
- Auto-completion
- Renaming references in all notes

Create a table that describes how everything works together.

Recommend markdown and markdown inline and latex treesitter, Markview, test with markdown oxide and marksman. Recommend markdown oxide because of the rename() ability.

Write about role of LSPs

Write about notes directory structure

Say about migrating and how some note taking apps don't use the < > around paths with spaces.

Specify that asset paths should be [text](assets/file) and provide the commands to change it to a `./` if needed.

If more details are needed for how a feature works then please check out the docs of the corresponding application. The LSP used for this table is markdown-oxide but marksman also implements these features.

|Feature           |mdnotes                  |LSP                              |Neovim                   |
|------------------|-------------------------|---------------------------------|-------------------------|
|Showing references| Y (`:Mdn show_references`) | Y (`:h vim.lsp.buf.references()`) | N                     | 
|Rename links to current buffer| Y (`:Mdn rename_references_cur_buf`) | Y (`:h vim.lsp.buf.rename()`, markdown-oxide only) | N             | 
|Rename links      | Y (`:Mdn rename_link_references`) | ? (`:h vim.lsp.buf.rename()`, should work but it does not | N             | 
|Markdown Formatting| Y (`:Mdn <format>_toggle`) | N | N             | 
|Buffer History    | Y (Sequential `:Mdn go_back/forward`) | N | Y (Not Sequential `:h bp`/`:h bn` | 
|Path Completion   | N                       | Y              | Y (`:h i_CTRL-X_CTRL-F`)|
|Opening Wikilinks | Y (`:Mdn open_wikilink`) | Y (`:h vim.lsp.buf.definition()` or `CTRL-]`) | ? (Implemented `:h gf`, requires settings for Windows, needs .md extension in link) | 

## Supported Markdown Formatting
Here is the supported Markdown formatting for `mdnotes.nvim`. The plugin tries to adhere to the [GitHub Flavoured Markdown (GFM)](https://github.github.com/gfm/) spec as well as providing Wikilink support.
### Links
Opened with `:Mdn open`. Inserted with the `:Mdn insert_file/image` and `:Mdn hyperlink_toggle` commands.
```
    [link](www.neovim.io)
    [link](path/to/file#section)
    [link](path/to/file.md#section)
    [link](<path/to/file with spaces.md#section>)
    [link](#section)
    [link](path/to/file.extension)
    ![image](path/to/image.extension)
```
### Wikilinks
Opened with `:Mdn open_wikilink`. Can only be filenames, so `link` can also be `link.md`.
```
    [[link]]
    [[link#section]]
```
### Formatting
Toggled with `:Mdn <format>_toggle`. Using `_` for the bold and italic formats needs to be specified in the `bold_format` and `italic_format` config options. 
```
    **bold**
    __bold__
    *italic*
    _italic_
    ~~strikethrough~~
    `inline code`
    - [x] Task lists
```

