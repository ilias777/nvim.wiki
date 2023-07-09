# Add new keymaps

There are three different ways to set new keybindings.

## First way **standalone**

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

# Change existing keymaps