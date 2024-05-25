# Language Server

## Add new language server

**First step:**

Installing a new language server with [mason](https://github.com/williamboman/mason.nvim).

Just enter the command `:Mason` and search for the language server that you want to install. Go with your cursor to the server and install it by pressing `i`.

**Second step:**

Go to the `./lua/plugins/lspconf/lsp-config.lua` file.

In the bottom of the file put the settings to initialize the language server.

For example `rust_analyser`:
```lua
lspconfig.rust_analyzer.setup({
    handlers = handlers, -- Add border on lsp hover and lsp signature help
})
```
For more information see [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) and [mason.nvim](https://github.com/williamboman/mason.nvim)

A full list of all available language server you can see here &rarr; [server_configuration.md](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)

## Remove a Language Server

**First step:**

Open `:Mason`. Go to your installed server that your want to remove and press `X`.

**Second step:**

Go to `./lua/plugins/lspconf/lsp-config.lua` and remove or comment the specific language server configuration.

```lua
-- lspconfig.rust_analyzer.setup({
--    handlers = handlers,
-- })
```

Make sure the the language server is not listen in the `ensure_installed` table in the `mason-lspconfig` setup function in the same file.

# Inlay Hints

## Enable inlay hints

Inside the `LspAttach` autocommand in the `./lua/plugins/lspconf/lsp-config.lua` file, is this if block:

```lua
-- Inlay Hints
local client = vim.lsp.get_client_by_id(ev.data.client_id)
if client.server_capabilities.inlayHintProvider then
    vim.lsp.inlay_hint.enable(true)
else
    vim.lsp.inlay_hint.enable(false)
end
```

This enables the inlay hints if they are supported from the language server.

*By default the inlay hints are enabled.*

Then you have to enable the inlay hints in each language server configuration.

## Register inlay hints for each language server

>[!NOTE]
> This Neovim configuration has already enabled inlay hints for Lua and JavaScript.

### Inlay hints for Lua

```lua
lspconfig.lua_ls.setup({
    hint = {
        enable = true,
    }
})
```

### Inlay hints for JavaScript

```lua
lspconfig.tsserver.setup({
    init_options = {
        preferences = {
            includeInlayParameterNameHints = 'all',
            includeInlayParameterNameHintsWhenArgumentMatchesName = true,
            includeInlayFunctionParameterTypeHints = true,
            includeInlayVariableTypeHints = true,
            includeInlayPropertyDeclarationTypeHints = true,
            includeInlayFunctionLikeReturnTypeHints = true,
            includeInlayEnumMemberValueHints = true,
            importModuleSpecifierPreference = 'non-relative',
        },
    },
    on_attach = function(client, bufnr)
        client.server_capabilities.document_formatting = false
        client.server_capabilities.document_range_formatting = false
        on_attach(client, bufnr)
    end,
})
```

## Disable inlay hints

If you don't like inlay hints, you can disable it be comment this `if` statement, or remove this block.

```lua
-- Inlay Hints
-- local client = vim.lsp.get_client_by_id(ev.data.client_id)
-- if client.server_capabilities.inlayHintProvider then
--     vim.lsp.inlay_hint.enable(true)
-- else
--     vim.lsp.inlay_hint.enable(false)
-- end
```

## Toggle inlay hints with a keymap

In the same file `./lua/plugins/lspconf/lsp-config.lua` after the `LspAttach` autocommand, are a keymap for toggling the inlay hints:

```lua
-- ─────────────── TOGGLE INLAY HINTS ────────────
if vim.lsp.inlay_hint then
    vim.keymap.set('n', '<Space>ih', function()
        vim.lsp.inlay_hint.enable(not vim.lsp.inlay_hint.is_enabled())
    end, { desc = 'Toggle Inlay Hints' })
end
```

Here you can change the keymap as you like.

> [!NOTE]
> In this configuration the `Leader` key is `,`.
>
> If your `Leader` key is `Space`, then change it to `<Leader>ih`.