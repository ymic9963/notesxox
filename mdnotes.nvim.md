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

# README drafts

## Motivation
I wanted to make a more Neovim-centric Markdown notes plugin that tries to work the available Markdown LSPs, is command/subcommand focused, concise, adheres to the [CommonMark](https://spec.commonmark.org/) and [GFM](https://github.github.com/gfm/) specs, while also providing the more widespread [WikiLink](https://github.com/Python-Markdown/markdown/blob/master/docs/extensions/wikilinks.md) support other note-taking apps provide.

## Recommended Setup
For the best Neovim Markdown note-taking experience, I've listed some other projects to install alongside `mdnotes`,
- [markview.nvim](https://github.com/OXY2DEV/markview.nvim) - Excellent viewing of Markdown files without any external preview.
- [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) - Tree-sitter for Neovim; with this also install the `markdown`, `markdown_inline`, and `latex` parsers.
- LSP - Please see the [LSP Section](#LSP) for more information regarding LSPs but I recommend,
    - [markdown-oxide](https://github.com/Feel-ix-343/markdown-oxide) or
    - [marksman](https://github.com/artempyanykh/marksman)


## Migrating
If coming from other apps like Obsidian, Logseq, or Zettlr, then you may need to modify certain things so that they adhere to the spec `mdnotes` expects. For example, asset paths might need the `./` current directory specified or if coming from Windows you might notice how they use `\` instead of `/`. Logseq for example adds bullet points to every page at every paragraph, and does not care about spaces in asset links. This is also the same case for Zettlr. Obsidian follows the specification quite closely from what I've tested so only minor changes would have to be done when migrating from there.

Therefore I've made a list below of what you may need to change when migrating to `mdnotes`.

- Asset paths must have `/`.
- Links to files or sections with spaces must be enclosed in `<`/`>` like this `[example](<path/to/file name with spaces.md>)`

Change .\assets\ to ./assets/
vimgrep /\.\\assets\\/ *
cdo s/\.\\assets\\/\.\/assets\//g

Change .\assets\ to assets/
vimgrep /\.\\assets\\/ *
cdo s/\.\\assets\\/assets\//g

Change ./assets/ to assets/
vimgrep /\.\/assets\// *
cdo s/\.\/assets\//assets\//g

Change all \) to /)
vimgrep /\\)/ *
cdo s/\\)/\/)/g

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
Opened with `:Mdn open`. Inserted with the `:Mdn insert_file/image` and `:Mdn hyperlink_toggle` commands. If no extension is given to `file` below, it is treated as `.md`.
```
    [link](www.neovim.io)
    [link](path/to/file#section)
    [link](path/to/file#gfm-style-section-wth-spaces)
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
```
### Lists
```
    - Item
    + Item
    * Item
    1) Item
    2. Item
    - [x] Task lists with all ordered and unordered lists above
```

