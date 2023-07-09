# Add new keymaps

There are **three** different ways to set new keybindings.

## 1. First way **standalone**

Go to `./lua/core/keymaps.lua` and put your new kaymap in this file.

```lua
vim.keymap.set('n', '<Space>bd', '<cmd>bd<cr>', { desc = 'Delete Buffer' })
```

## Second way with **which-key.nvim**

Go to `./lua/plugins/which-key.lua` and set the new keymaps.

```lua
local wk = require('which-key')
wk.register({
    ['<space>b'] = { name = '+Buffer' },
    ['<space>bp'] = { '<cmd>BufferLineTogglePin<cr>', 'Pin Buffer' },
})
```

## Third way with **lazy.nvim**

When installing a plugins, set your keybindings in the keys table.

```lua
{
    'LudoPinelli/comment-box.nvim',
    cmd = { 'CBcatalog', 'CBcbox' },
    keys = {
        { '<leader>cb', '<cmd>CBcbox<cr>', desc = 'Comment Box' },
        { '<leader>cc', '<cmd>CBcatalog<cr>', desc = 'Comment Box Catalog' },
    },
}
```

In this example, the plugin are lazy-load on this key mapping.

# Change existing keymaps

Go to this folders to change any key mapping:

- `./lua/core/keymaps.lua`
- `./lua/plugnins/which-key.lua`

Or change the key mapping that has been set in the keys table in every plugin configuration by lazy.nvim.