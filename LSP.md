# Add new Language Server

**First step:**

Installing a new language server with [mason](https://github.com/williamboman/mason.nvim).

Just open the command `:Mason` and search for the language server that you want to install. Go with your cursor to this server and install it by pressing `I`.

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