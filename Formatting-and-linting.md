# [Null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim)

**Null-ls** inject LSP diagnostics, code actions and format your code.

To see all available formatters or linters, see the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) on the null-ls repo.

## How to set a new formatter or linter

Search for a formatter or linter in the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) on the null-ls repo.

Install the binaries on your system with your favorite package manager, for example with [brew](https://brew.sh/).

Then initialize the formatter or linter in the `./lua/plugins/lspconf/null-ls.lua` file.

### Example formatting lua code with [StyLua](https://github.com/JohnnyMorganz/StyLua)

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

### Example formatting python code with [Black](https://black.readthedocs.io/en/stable/)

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

### Example lint python code with [Ruff](https://beta.ruff.rs/docs/)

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