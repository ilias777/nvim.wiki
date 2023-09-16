# How to set transparent background

## Settings on [Kitty](https://sw.kovidgoyal.net/kitty/) terminal

Go to `~/.config/kitty/kitty.conf` and add this lines in this config file.

```conf
background_opacity 0.7
background_blur 32
hide_window_decorations titlebar-only
```
Restart Kitty.

## Settings on Neovim

**Step 1**

Go to the theme configuration file `./lua/plugins/theme/catppuccin.lua` and change this settings:

Set `transparent_background = true`.

```lua
catppuccin.setup({
    transparent_background = true,
})
```

**Step 2**

Comment telescope highlights from line 90 to line 103 in the same file.

```lua
catppuccin.setup({
    custom_highlights = function(colors)
        return {
            -- Telescope
            -- TelescopeBorder = { fg = colors.blue },
            -- TelescopeSelectionCaret = { fg = colors.flamingo },
            -- TelescopeSelection = { fg = colors.text, bg = colors.surface0, style = { 'bold' } },
            -- TelescopeMatching = { fg = colors.blue },
            -- TelescopePromptPrefix = { fg = colors.yellow, bg = colors.crust },
            -- TelescopePromptNormal = { bg = colors.crust },
            -- TelescopeResultsNormal = { bg = colors.mantle },
            -- TelescopePreviewNormal = { bg = colors.crust },
            -- TelescopePromptBorder = { bg = colors.crust, fg = colors.crust },
            -- TelescopeResultsBorder = { bg = colors.mantle, fg = colors.mantle },
            -- TelescopePreviewBorder = { bg = colors.crust, fg = colors.crust },
            -- TelescopePromptTitle = { fg = colors.crust, bg = colors.mauve },
            -- TelescopeResultsTitle = { fg = colors.crust, bg = colors.mauve },
            -- TelescopePreviewTitle = { fg = colors.crust, bg = colors.mauve },
        }
    end,
})
```

**Step 3**

Disable CursorLine highlight from `catppuccin.lua` file at linenumber 112. Delete or comment out this line.

```lua
-- CursorLine = { bg = colors.mantle },
```

**Step 4**

Go to `./lua/core/options.lua` and set `vim.opt.cursorline = false`.

```lua
vim.opt.cursorline = false
```

# Preview

<img width="1364" alt="tr4" src="https://github.com/ilias777/nvim/assets/39212564/a5fa2c8a-8726-4a71-bdc6-d4c3957f2eed">
<img width="1365" alt="tr1" src="https://github.com/ilias777/nvim/assets/39212564/9e4ee624-eb86-44a3-948e-31ab4f3cfe48">
<img width="1368" alt="tr2" src="https://github.com/ilias777/nvim/assets/39212564/c9488c70-18b3-44d6-ae16-f0396f6e2f9d">
<img width="1366" alt="tr3" src="https://github.com/ilias777/nvim/assets/39212564/3ebed26a-7061-4290-b130-703120aaac9d">
