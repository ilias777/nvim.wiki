# Add new keymaps

There are three different ways to set new keybindings.

## First way **standalone**

Go to `./lua/core/keymaps.lua` and put your new kaymap in this file.

```lua
vim.keymap.set('n', '<Space>bd', '<cmd>bd<cr>', { desc = 'Delete Buffer' })
```

## Second way with **which-key.nvim**

# Change existing keymaps