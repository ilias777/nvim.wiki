# Language Server

## Add new language server

**First step:**

Installing a new language server with [mason](https://github.com/williamboman/mason.nvim).

Just enter the command `:Mason` and search for the language server that you want to install. Go with your cursor to the server and install it by pressing `i`.

**Second step:**

Go to the `./lua/plugins/lspconf/lsp-config.lua` file.

In the bottom of the file put the settings to initialize the language server.

```lua
lspconfig.rust_analyzer.setup({
    capabilities = capabilities,
    on_attach = on_attach,
    handlers = handlers,
})
```
For more information see [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) and [server_configuration](https://github.com/neovim/nvim-lspconfig/blob/master/doc/server_configurations.md)

## Remove a Language Server

**First step:**

Open `:Mason`. Go to your installed server that your want to remove and press `X`.

**Second step:**

Go to `./lua/plugins/lspconf/lsp-config.lua` and remove or uncomment the specific language server configuration.

```lua
-- lspconfig.rust_analyzer.setup({
--    capabilities = capabilities,
--    on_attach = on_attach,
--    handlers = handlers,
-- })
```

Make sure the the language server is not listen in the `ensure_installed` table in the `mason-lspconfig` setup function in the same file.

# Inlay Hints

## Enable inlay hints

Inside the `on_attach` function, in the `./lua/plugins/lspconf/lsp-config.lua` file, is this code:

```lua
if client.server_capabilities.inlayHintProvider then
    vim.lsp.buf.inlay_hint(bufnr, true)
end
```

*Note: this Neovim configuration has already enabled inlay hints for Lua and JavaScript.*

Then you have to enable the inlay hints in each languager server configuration.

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

Just comment the inlay hints in the `on_attach` function.

```lua
-- if client.server_capabilities.inlayHintProvider then
--    vim.lsp.buf.inlay_hint(bufnr, true)
-- end
```

# Winbar / Statusline with [nvim-navic](https://github.com/SmiteshP/nvim-navic)

<img width="1452" alt="navic" src="https://github.com/ilias777/nvim/assets/39212564/1609d422-c04e-43c4-8b90-02d49f30fb17">

*Note: By default is nvim-navic disabled.*

## Enable code context with navic

**First:**

Enable the plugin in the `./lua/plugins/init.lua` file.

```lua
{
    'SmiteshP/nvim-navic',
    enabled = true,
    event = 'BufReadPre',
    dependencies = {
        'neovim/nvim-lspconfig',
    },
    opts = {
        highlight = true,
    },
}
```

**Second:**

Go to the `./lua/plugins/lspconf/lsp-config.lua` file and uncomment the linenumbers 44 and 45.

```lua
-- Winbar with Navic
vim.o.winbar = "%{%v:lua.require'nvim-navic'.get_location()%}"
local navic = require('nvim-navic')
```

**Third:**

Got to each language server configuration and add this lines inside the `setup` function:

```lua
lspconfig.lua_ls.setup({
    -- other configuration
    on_attach = function(client, bufnr)
        navic.attach(client, bufnr)
    end,
    -- other configuration
})
```

## Disable code context

**First:**

Disable the nvim-navic plugin from `./lua/plugins/init.lua` file.

```lua
{
    'SmiteshP/nvim-navic',
    enabled = false,
    event = 'BufReadPre',
    dependencies = {
        'neovim/nvim-lspconfig',
    },
    opts = {
        highlight = true,
    },
}
```

**Second:**

Comment the linenumbers 44 and 45 in the `./lua/plugins/lspconf/lsp-config.lua` file.

```lua
-- Winbar with Navic
-- vim.o.winbar = "%{%v:lua.require'nvim-navic'.get_location()%}"
-- local navic = require('nvim-navic')
```

**Third:**

Go to each language server and comment the `on_attach` function.

```lua
lspconfig.lua_ls.setup({
    -- other configuration
    -- on_attach = function(client, bufnr)
    --     navic.attach(client, bufnr)
    -- end,
    -- other configuration
})
```