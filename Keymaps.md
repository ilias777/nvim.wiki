# Basic Keymaps

## Exit from insert mode

If you are in insert mode, press `kj` to exit and go to normal mode.

| Keystrokes | Description                | Mode  |
| ---------- | -------------------------- | ----- |
| `kj`       | Fast exit from insert mode | **i** |

## Search

Because my german keyboard, `<Leader>s` for **search** is easier to press.

| Keystrokes  | Description                              | Mode  |
| ----------- | ---------------------------------------- | ----- |
| `<Leader>s` | Search forward like /                    | **n** |
| `<Leader>S` | Search backwards like ?                  | **n** |
| `<Leader>R` | Search and replace word under the cursor | **n** |
| `<Leader>/` | Search and replace in visual selection   | **x** |

## Spelling

Fix misspelling word and don't leave insert mode.

| Keystrokes | Description                          | Mode  |
| ---------- | ------------------------------------ | ----- |
| `<C-l>`    | For correcting a word in insert mode | **i** |

## Buffers

| Keystrokes  | Description   | Mode  |
| ----------- | ------------- | ----- |
| `<Space>bd` | Delete Buffer | **n** |

## Move to split window using <space> hlkj keys

| Keystrokes | Description              | Mode  |
| ---------- | ------------------------ | ----- |
| `<Space>h` | Go left to split window  | **n** |
| `<Space>l` | Go right to split window | **n** |
| `<Space>k` | Go up to split window    | **n** |
| `<Space>j` | Go down to split window  | **n** |
| `<Space>m` | Max or Equal split       | **n** |

## Resize split panes

| Keystrokes | Description             | Mode  |
| ---------- | ----------------------- | ----- |
| `<M-UP>`   | Resize split pane up    | **n** |
| `<M-DOWN>` | Resize split pane down  | **n** |
| `<M-LEFT>` | Resize split pane left  | **n** |
| `<M-DOWN>` | Resize split pane right | **n** |

## Move lines

| Keystrokes | Description                                  | Mode  |
| ---------- | -------------------------------------------- | ----- |
| `<C-k>`    | Move line up                                 | **n** |
| `<C-j>`    | Move line down                               | **n** |
| `<C-k>`    | Move multiple lines up in visual selection   | **v** |
| `<C-j>`    | Move multiple lines down in visual selection | **v** |

## Indent lines in visual selection

| Keystrokes | Description               | Mode  |
| ---------- | ------------------------- | ----- |
| `<`        | Indent lines to the left  | **v** |
| `>`        | Indent lines to the right | **v** |

## Jump to Beginn / End of Line in insert mode

| Keystrokes | Description                           | Mode  |
| ---------- | ------------------------------------- | ----- |
| `<M-i>`    | Jump to Beginn of Line in insert mode | **i** |
| `<M-a>`    | Jump to End of Line in insert mode    | **i** |

## Add blank line without leaving normal mode

| Keystrokes  | Description           | Mode  |
| ----------- | --------------------- | ----- |
| `<Leader>o` | Open blank line below | **n** |
| `<Leader>O` | Open blank line above | **n** |

## Add a new file

| Keystrokes   | Description  | Mode  |
| ------------ | ------------ | ----- |
| `<Leader>fn` | Add new file | **n** |

# Plugin related Keymaps

## [align.nvim](https://github.com/Vonr/align.nvim)

| Keystrokes | Description                                             | Mode  |
| ---------- | ------------------------------------------------------- | ----- |
| `aa`       | Aligns to 1 chars, looking left                         | **v** |
| `as`       | Aligns to 2 chars, looking left and with previews       | **v** |
| `aw`       | Aligns to a string, looking left and with previews      | **v** |
| `ar`       | Aligns to a Lua pattern, looking left and with previews | **v** |

## [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)

| Keystrokes        | Description               | Mode  |
| ----------------- | ------------------------- | ----- |
| `<S-LEFT>`        | Go to the previous buffer | **n** |
| `<S-RIGHT>`       | Go to the next buffer     | **n** |
| `<Space>bp`       | Pin Buffer                | **n** |
| `<Space>bk`       | Pick Buffer               | **n** |
| `<Space>b<LEFT>`  | Move Buffer to the left   | **n** |
| `<Space>b<RIGHT>` | Move Buffer to the right  | **n** |
| `<Space>b1`       | Go to Buffer 1            | **n** |
| `<Space>b2`       | Go to Buffer 2            | **n** |
| `<Space>b3`       | Go to Buffer 3            | **n** |
| `<Space>b4`       | Go to Buffer 4            | **n** |
| `<Space>b5`       | Go to Buffer 5            | **n** |
| `<Space>b6`       | Go to Buffer 6            | **n** |
| `<Space>b7`       | Go to Buffer 7            | **n** |
| `<Space>b8`       | Go to Buffer 8            | **n** |
| `<Space>b9`       | Go to Buffer 9            | **n** |

## [cheatsheet.nvim](https://github.com/sudormrfbin/cheatsheet.nvim)

| Keystrokes  | Description     | Mode  |
| ----------- | --------------- | ----- |
| `<Space>cs` | Cheatsheet      | **v** |
| `<Space>ce` | Cheatsheet Edit | **v** |

## [Comment.nvim](https://github.com/numToStr/Comment.nvim)

| Keystrokes | Description                           | Mode  |
| ---------- | ------------------------------------- | ----- |
| `gc`       | Add line comment in visual selection  | **v** |
| `gb`       | Add block comment in visual selection | **v** |
| `gcc`      | Add line comment                      | **n** |
| `gbc`      | Add block comment                     | **n** |
| `gco`      | Add comment below                     | **n** |
| `gcO`      | Add comment above                     | **n** |
| `gcA`      | Add comment in the end of the line    | **n** |

## [comment-box.nvim](https://github.com/LudoPinelli/comment-box.nvim)

| Keystrokes   | Description         | Mode  |
| ------------ | ------------------- | ----- |
| `<Leader>cb` | Comment Box         | **n** |
| `<Leader>cc` | Comment Box Catalog | **n** |

## [comment-frame](https://github.com/s1n7ax/nvim-comment-frame)

| Keystrokes   | Description          | Mode  |
| ------------ | -------------------- | ----- |
| `<Leader>cf` | Single Comment Frame | **n** |
| `<Leader>cm` | Multi Comment Frame  | **n** |

## [flash.nvim](https://github.com/folke/flash.nvim.git)

| Keystrokes | Description                          | Mode                |
| ---------- | ------------------------------------ | ------------------- |
| `f`        | Flash forward to character           | **n**               |
| `F`        | Flash backward to character          | **n**               |
| `t`        | Flash forward until character        | **n**               |
| `T`        | Flash backward until character       | **n**               |
| `s`        | Flash                                | **n**, **x**, **o** |
| `r`        | Flash remote                         | **o**               |
| `<Space>v` | Flash to select node with Treesitter | **n**               |
| `<C-s>`    | Toggle Flash Search                  | **c**               |

## Git

### [neogit](https://github.com/NeogitOrg/neogit)

| Keystrokes   | Description                   | Mode         |
| ------------ | ----------------------------- | ------------ |
| `<Leader>gg` | Open Neogit                   | **n**        |

### [diffview.nvim](https://github.com/sindrets/diffview.nvim)

| Keystrokes   | Description                   | Mode         |
| ------------ | ----------------------------- | ------------ |
| `<Leader>do` | Open Diffview                 | **n**        |
| `<Leader>dc` | Close Diffview                | **n**        |

### [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)

| Keystrokes   | Description                   | Mode         |
| ------------ | ----------------------------- | ------------ |
| `<leader>gn` | Go to next hunk               | **n**        |
| `<leader>gN` | Go to previous hunk           | **n**        |
| `<leader>gs` | Stage Hunk                    | **n**, **v** |
| `<leader>gr` | Reset Hunk                    | **n**, **v** |
| `<leader>gS` | Stage Buffer                  | **n**        |
| `<leader>gu` | Undo Stage Buffer             | **n**        |
| `<leader>gR` | Reset Buffer                  | **n**        |
| `<leader>gp` | Preview Hunk                  | **n**        |
| `<leader>gb` | Blame Line                    | **n**        |
| `<leader>gB` | Blame Line full               | **n**        |
| `<leader>gt` | Git Toggle current blame line | **n**        |
| `<leader>gd` | Hunk Diffthis                 | **n**        |
| `<leader>gD` | Hunk Diffthis                 | **n**        |
| `<leader>gt` | Git Toggle deleted lines      | **n**        |
| `vih`        | Visual Select Hunk            | **n**        |

## [glance.nvim](https://github.com/DNLHC/glance.nvim)

| Keystrokes  | Description             | Mode  |
| ----------- | ----------------------- | ----- |
| `<Space>gr` | Glance references       | **n** |
| `<Space>gd` | Glance definitions      | **n** |
| `<Space>gy` | Glance type_definitions | **n** |
| `<Space>gm` | Glance implementations  | **n** |

## [hop.nvim](https://github.com/phaazon/hop.nvim)

| Keystrokes   | Description  | Mode  |
| ------------ | ------------ | ----- |
| `<Leader>a`  | Hop Word     | **n** |
| `<Leader>hh` | Hop Anywhere | **n** |
| `<Leader>hl` | Hop Line     | **n** |
| `<Leader>h1` | Hop 1 Char   | **n** |
| `<Leader>h2` | Hop 2 Chars  | **n** |
| `<Leader>hc` | Hop Vertical | **n** |

## [inc-rename.nvim](https://github.com/smjonas/inc-rename.nvim)

| Keystrokes   | Description     | Mode  |
| ------------ | --------------- | ----- |
| `<Space>ir`  | Rename with LSP | **n** |

## [lazy.nvim](https://github.com/folke/lazy.nvim)

| Keystrokes   | Description             | Mode  |
| ------------ | ----------------------- | ----- |
| `<Leader>la` | Open lazy               | **n** |
| `<Leader>ls` | Sync plugins with lazy  | **n** |
| `<Leader>lc` | Check plugins with lazy | **n** |

## LSP - [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)

| Keystrokes       | Description                  | Mode  |
| ---------------- | ---------------------------- | ----- |
| `<Space>d`       | Open Diagnostic Window       | **n** |
| `<Space><LEFT>`  | Previous Diagnostic          | **n** |
| `<Space><RIGHT>` | Next Diagnostic              | **n** |
| `<Space>q`       | Send Diagnostic to Locallist | **n** |
| `gD`             | Go to Declaration            | **n** |
| `gd`             | Go to Definition             | **n** |
| `K`              | Hover                        | **n** |
| `gI`             | Go to Implementation         | **n** |
| `<Leader>k`      | Signature Help               | **n** |
| `<Space>wa`      | Add workspace folder         | **n** |
| `<Space>wr`      | Remove workspace folder      | **n** |
| `<Space>wl`      | List workspace folders       | **n** |
| `<Space>d`       | Type Definition              | **n** |
| `<Space>rn`      | Rename with LSP              | **n** |
| `<Space>ca`      | Code Action LSP              | **n** |
| `gR`             | Go to Reference              | **n** |
| `<Space>f`       | Formatting                   | **n** |
| `<Space>1f`      | Range Fromatting             | **n** |

## [multicursors.nvim](https://github.com/smoka7/multicursors.nvim)

| Keystrokes  | Description                         | Mode  |
| ----------- | ----------------------------------- | ----- |
| `<Leader>m` | Create Multicursor under the cursor | **n** |

## [noice.nvim](https://github.com/folke/noice.nvim)

| Keystrokes  | Description     | Mode  |
| ----------- | --------------- | ----- |
| `<Space>nn` | Noice Messages  | **n** |
| `<Space>nd` | Noice Dismiss   | **n** |
| `<Space>nl` | Noice Last      | **n** |
| `<Space>nt` | Noice Telescope | **n** |

## [nvim-dap](https://github.com/mfussenegger/nvim-dap)

| Keystrokes    | Description                | Mode  |
| ------------- | -------------------------- | ----- |
| `<Leader>db`  | Add Breakpoint             | **n** |
| `<Leader>dB`  | Add Conditional Breakpoint | **n** |
| `<Leader>dc`  | Dap Continue               | **n** |
| `<Leader>dsi` | Dap Step Into              | **n** |
| `<Leader>dso` | Dap Step Over              | **n** |
| `<Leader>dst` | Dap Step Out               | **n** |
| `<Leader>dl`  | Dap Show Log               | **n** |
| `<Leader>dr`  | Dap Toggle Repl            | **n** |
| `<Leader>dt`  | Dap Terminate              | **n** |
| `<Leader>du`  | DAP UI Toggle              | **n** |

## [nvim-surround](https://github.com/kylechui/nvim-surround)

| Keystrokes         | Description                  | Mode  |
| ------------------ | ---------------------------- | ----- |
| `ys{motion}{char}` | Surround in Normal Mode      | **n** |
| `S<char>`          | Surround in Visual Mode      | **v** |
| `cs<from><to>`     | Change surrounding           | **n** |
| `ds<char>`         | Delete surrounding           | **n** |
| `csq`              | Change surrounding quotes    | **n** |
| `<C-g>s`           | Add surround in insert mode  | **i** |
| `yss`              | Add surround in current line | **n** |

## [nvim-tree](https://github.com/nvim-tree/nvim-tree.lua)

| Keystrokes       | Description                                               | Mode  |
| ---------------- | --------------------------------------------------------- | ----- |
| `<Space>e`       | Toggle Nvim-Tree                                          | **n** |
| `<CR> or o`      | cd in the directory                                       | **n** |
| `<BS>`           | Close current opened directory or parent                  | **n** |
| `<C-]>`          | cd in the directory under the cursor                      | **n** |
| `a`              | Add a file                                                | **n** |
| `a<foldername>/` | Add a directory                                           | **n** |
| `r`              | Rename                                                    | **n** |
| `<C-r>`          | Rename a file and omit the filename on input              | **n** |
| `x`              | Add/remove file/directory to cut clipboard                | **n** |
| `c`              | Add/remove file/directory to copy clipboard               | **n** |
| `y`              | Copy name to system clipboard                             | **n** |
| `Y`              | Copy relative path to system clipboard                    | **n** |
| `gy`             | Copy absolute path to system clipboard                    | **n** |
| `p`              | Paste from clipboard                                      | **n** |
| `d`              | Delete a file                                             | **n** |
| `D`              | Trash a file (configured in setup())                      | **n** |
| `]c`             | Go to next git item                                       | **n** |
| `[c`             | Go to prev git item                                       | **n** |
| `-`              | Navigate up                                               | **n** |
| `s`              | Open a file with default system application               | **n** |
| `s`              | Open a directory with default file manager                | **n** |
| `<C-v>`          | Open the file in a vertical split                         | **n** |
| `<C-x>`          | Open the file in a horizontal split                       | **n** |
| `<C-t>`          | Open the file in a new tab                                | **n** |
| `<Tab>`          | Open the file as a preview (keeps the cursor in the tree) | **n** |
| `I`              | Toggle visibility of hidden folders / files               | **n** |
| `H`              | Toggle visibility of dotfiles                             | **n** |
| `R`              | Refresh the tree                                          | **n** |

## [ssr.nvim](https://github.com/cshuaimin/ssr.nvim)

| Keystrokes  | Description                        | Mode         |
| ----------- | ---------------------------------- | ------------ |
| `<Leader>r` | Search and Replace with Treesitter | **n**, **x** |

## [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

| Keystrokes   | Description                  | Mode  |
| ------------ | ---------------------------- | ----- |
| `<Leader>fb` | Find Buffers                 | **n** |
| `<Leader>fc` | Find Command                 | **n** |
| `<Leader>fd` | Find Diagnostics             | **n** |
| `<Leader>fe` | File Browser                 | **n** |
| `<Leader>ff` | Find Files                   | **n** |
| `<Leader>fg` | Live Grep                    | **n** |
| `<Leader>fh` | Find Help                    | **n** |
| `<Leader>fj` | Find Emoji                   | **n** |
| `<Leader>fk` | Find Keymap                  | **n** |
| `<Leader>fl` | Find Highlight               | **n** |
| `<Leader>fo` | Find Old Files               | **n** |
| `<Leader>fp` | Find Spell Suggest           | **n** |
| `<Leader>fr` | Grep String Under Cursor     | **n** |
| `<Leader>fs` | Find Symbols                 | **n** |
| `<Leader>ft` | Find Git Files               | **n** |
| `<Leader>fu` | Find Undo                    | **n** |
| `<Leader>fz` | Change Directory with Zoxide | **n** |

## [trouble.nvim](https://github.com/folke/trouble.nvim)

| Keystrokes   | Description                   | Mode  |
| ------------ | ----------------------------- | ----- |
| `<Leader>xx` | Trouble Toggle                | **n** |
| `gr`         | LSP Reference                 | **n** |
| `<Leader>xw` | Trouble Workspace Diagnostics | **n** |
| `<Leader>xd` | Trouble Document Diagnostics  | **n** |
| `<Leader>xl` | Trouble Location List         | **n** |
| `<Leader>xq` | Trouble Quickfix              | **n** |

## [nvim-toggler](https://github.com/nguyenvukhang/nvim-toggler)

| Keystrokes  | Description | Mode         |
| ----------- | ----------- | ------------ |
| `<Leader>w` | Toggle Word | **n**, **v** |

## [nvim-treehopper](https://github.com/mfussenegger/nvim-treehopper)

Visual select region with labels.

| Keystrokes | Description          | Mode  |
| ---------- | -------------------- | ----- |
| `vm`       | Visual select region | **n** |

## [vim-visual-multi](https://github.com/mg979/vim-visual-multi)

| Keystrokes | Description         | Mode  |
| ---------- | ------------------- | ----- |
| `<C-n>`    | Select words        | **n** |
| `n`        | Go to next word     | **n** |
| `N`        | Go one word back    | **n** |
| `q`        | Quit selection      | **n** |
| `<C-UP>`   | Create cursors up   | **n** |
| `<C-DOWN>` | Create cursors down | **n** |

## [vimtex](https://github.com/lervag/vimtex)

| Keystrokes | Description                              | Mode  |
| ---------- | ---------------------------------------- | ----- |
| `\ll`      | Start compiling                          | **n** |
| `\lk`      | Stop compiling                           | **n** |
| `\lc`      | Clear auxiliary files                    | **n** |
| `\lv`      | Forward serch in PDF                     | **n** |
| `\le`      | Toggle quickfix-list                     | **n** |
| `\lt`      | Toggle table of contents                 | **n** |
| `<F7`>     | Insert new command                       | **n** |
| `[[`       | Move between section backwards           | **n** |
| `]]`       | Move between section forwards            | **n** |
| `[m`       | Move between environment backwards       | **n** |
| `]m`       | Move between environment forwards        | **n** |
| `[n`       | Move between math environment backwards  | **n** |
| `]n`       | Move between math environment forwards   | **n** |
| `[r`       | Move between frame environment backwards | **n** |
| `]r`       | Move between frame environment forwards  | **n** |
| `[*`       | Move between comments backward           | **n** |
| `]*`       | Move between comments forwards           | **n** |
| `%`        | Move between matching delimiters         | **n** |

## [yanky.nvim](https://github.com/gbprod/yanky.nvim)

| Keystrokes  | Description                           | Mode         |
| ----------- | ------------------------------------- | ------------ |
| `<Leader>p` | Paste from yanky                      | **n**        |
| `y`         | Yank text                             | **n**, **x** |
| `p`         | Put yanked text after cursor          | **n**, **x** |
| `P`         | Put yanked text before cursor         | **n**, **x** |
| `gp`        | Put yanked text after selection       | **n**, **x** |
| `gP`        | Put yanked text before selection      | **n**, **x** |
| `<RIGHT>y`  | Cycle forward through yank history    | **n**        |
| `<LEFT>y`   | Cycle backward through yank history   | **n**        |
| `<RIGHT>p`  | Put indented after cursor (linewise)  | **n**        |
| `<LEFT>p`   | Put indented before cursor (linewise) | **n**        |
| `<RIGHT>P`  | Put indented after cursor (linewise)  | **n**        |
| `<LEFT>P`   | Put indented before cursor (linewise) | **n**        |
| `>p`        | Put and indent right                  | **n**        |
| `<p`        | Put and indent left                   | **n**        |
| `>P`        | Put before and indent right           | **n**        |
| `<P`        | Put before and indent left            | **n**        |
| `=p`        | Put after applying a filter           | **n**        |
| `=P`        | Put before applying a filter          | **n**        |

## [zen-mode.nvim](https://github.com/folke/zen-mode.nvim)

| Keystrokes  | Description | Mode  |
| ----------- | ----------- | ----- |
| `<Leader>z` | Zen Mode    | **n** |
