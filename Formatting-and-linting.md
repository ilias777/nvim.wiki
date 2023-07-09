# [null-ls.nvim](https://github.com/jose-elias-alvarez/null-ls.nvim)

**Null-ls** inject LSP diagnostics, code actions and format your code.

For more information how to set a new formatter or linter to Neovim, you can see the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) from null-ls.

## How to set a new formatter or linter

Search for a formatter or linter in the [builtins](https://github.com/jose-elias-alvarez/null-ls.nvim/blob/main/doc/BUILTINS.md) on the null-ls repo.

Install the binaries on your system with brew or your favorite package manager, for example with [brew](https://brew.sh/).

## Formatting lua code with [StyLua](https://github.com/JohnnyMorganz/StyLua)

Install the binaries in your system. Because i'm on a Mac, i installed them with [brew](https://brew.sh/).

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