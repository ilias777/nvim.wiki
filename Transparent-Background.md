# How to set transparent background

## Settings on [Kitty](https://sw.kovidgoyal.net/kitty/) terminal

Go to `~/.config/kitty/kitty.conf` and add this lines in this config file.

```conf
background_opacity 0.7
background_blur 32
hide_window_decorations titlebar-only
```
Restart Kitty.

## Settings on [WezTerm](https://wezfurlong.org/wezterm/index.html) terminal

Go to your `~/.wezterm.lua` or `~/.config/wezterm/wezterm.lua` file and add this lines in this config file.

```lua
config.window_background_opacity = 0.5
config.macos_window_background_blur = 20
```

Restart WezTerm.

## Settings on Neovim

**Step 1**

Go to the theme configuration file `./lua/plugins/theme/catppuccin.lua` and change this settings:

Make sure that `transparent_background` is set to  `true`.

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

<img width="1404" alt="tk" src="https://github.com/ilias777/nvim/assets/39212564/2cbe362c-1d32-40cb-aa18-518578b9c15c">
<img width="1404" alt="t1" src="https://github.com/ilias777/nvim/assets/39212564/c6e95dce-bc7a-4c09-8761-b1bcf9ea34d8">
<img width="1404" alt="t2" src="https://github.com/ilias777/nvim/assets/39212564/9fe08f89-bd43-4771-bf00-30cafc724a43">
<img width="1404" alt="t3" src="https://github.com/ilias777/nvim/assets/39212564/937b4fbb-785b-426f-84e1-a746a35c0cf2">
<img width="1404" alt="t4" src="https://github.com/ilias777/nvim/assets/39212564/d3716044-5fd4-4e44-bc42-f7940b37bb36">