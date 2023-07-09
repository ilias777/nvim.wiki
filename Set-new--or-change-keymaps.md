# Add new keymaps

There are three different ways to set new keybindings.

## First way

Go to `./lua/core/keymaps.lua` and create a new keymap.

```lua
vim.keymap.set('n', '<Space>bd', '<cmd>bd<cr>', { desc = 'Delete Buffer' })
```

# Change existing keymaps