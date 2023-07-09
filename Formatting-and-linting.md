# [Null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim)

**Null-ls** inject LSP diagnostics, code actions and format your code.

To see all available formatters or linters, see the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) on the null-ls repo.

## How to set a new formatter or linter

Search for a formatter or linter in the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) on the null-ls repo.

Install the binaries on your system with your favorite package manager, for example with [brew](https://brew.sh/).

Then initialize the formatter or linter in the `./lua/plugins/lspconf/null-ls.lua` file.

### Example formatting Lua code with [StyLua](https://github.com/JohnnyMorganz/StyLua)

```shell
brew install stylua
```

Initialize StyLua in null-ls.

`./lua/plugins/lspconf/null-ls.lua`

```lua
require('null-ls').setup({
    require('null-ls').builtins.formatting.stylua
})
```
Or set some options to the formatter:

```lua
require('null-ls').setup({
    require('null-ls').builtins.formatting.stylua.with({
        extra_args = {
        '--indent-type',
        'Spaces',
        '--quote-style',
        'AutoPreferSingle',
        '--column-width',
        500,
    },
})
```

### Example formatting Python code with [Black](https://black.readthedocs.io/en/stable/)

```shell
brew install black
```

Initialize Black in null-ls.

`./lua/plugins/lspconf/null-ls.lua`

```lua
require('null-ls').setup({
    require('null-ls').builtins.formatting.black,
})
```

### Example formatting code with [Prettier](https://prettier.io/)

```shell
brew install prettier
```

Initialize Prettier in null-ls.

`./lua/plugins/lspconf/null-ls.lua`

```lua
require('null-ls').setup({
    require('null-ls').builtins.formatting.prettier,
})
```

Or set some options to the formatter:

```lua
require('null-ls').setup({
    require('null-ls').builtins.formatting.prettier.with({
        disabled_filetypes = { 'yaml' },
        extra_args = {
            '--single-quote',
            '--tab-width',
            4,
            '--bracket-same-line',
            '--print-width',
            100,

    },
})
```

### Example lint Python code with [Ruff](https://beta.ruff.rs/docs/)

```shell
brew install ruff
```

Initialize Ruff in null-ls.

`./lua/plugins/lspconf/null-ls.lua`

```lua
require('null-ls').setup({
    require('null-ls').builtins.diagnostics.ruff,
})
```

### Example lint JavaScript code with [ESLint](https://eslint.org/)

```shell
brew install eslint
```

Initialize ESLint in null-ls.

`./lua/plugins/lspconf/null-ls.lua`

```lua
require('null-ls').setup({
    require('null-ls').builtins.diagnostics.eslint,
})
```

## Format on save

Some language servers provides formatting and some others don't. By pressing the keybinding `<Leader>f`, LSP is formatting your code, if this is available.

Null-ls have the ability to format the code on save.

```lua
require('null-ls').setup({
    on_attach = function(client, bufnr)
        if client.supports_method('textDocument/formatting') then
            vim.api.nvim_clear_autocmds({ group = augroup, buffer = bufnr })
            vim.api.nvim_create_autocmd('BufWritePre', {
                group = augroup,
                buffer = bufnr,
                callback = function()
                    lsp_formatting(bufnr)
                end,
            })
        end
    end,
})
```

If you don't want to formar on save, please comment the `on_attach` function in the null-ls settings.