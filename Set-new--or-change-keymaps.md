# Add new keymaps

There are **two** different ways to set new keybindings.

## 1. Standalone

Go to `./lua/core/keymaps.lua` and put your new kaymap in this file.

```lua
vim.keymap.set('n', '<Space>bd', '<cmd>bd<cr>', { desc = 'Delete Buffer' })
```

## 2. With lazy.nvim

When installing a plugins, set your keybindings in the `keys` table.

```lua
{
    'LudoPinelli/comment-box.nvim',
    cmd = { 'CBcatalog', 'CBcbox' },
    keys = {
        { '<leader>cb', '<cmd>CBcbox<cr>', desc = 'Comment Box' },
        { '<leader>cl', '<cmd>CBcatalog<cr>', desc = 'Comment Box Catalog' },
    },
}
```

In this example, the plugin are lazy-load on this key mapping.

# Change existing keymaps

Go to this folders to change any key mapping:

- `./lua/core/keymaps.lua`

Or change the key mapping that has been set in the keys table in every plugin configuration by lazy.nvim.