# Basic Keymaps

## Exit from insert mode

If you are in insert mode, press `kj` to exit and go to normal mode.

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `kj` | Fast exit from insert mode | **i** |

## Search

Because my german keyboard, `<Leader>s` for **search** is easier to press.

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>s` | Search forward like / | **n** |
| `<Leader>S` | Search backwards like ? | **n** |
| `<Leader>R` | Search and replace word under the cursor | **n** |
| `<Leader>/` | Search and replace in visual selection | **x** |

## Spelling

Fix misspelling word and don't leave insert mode.

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<C-l>` | For correcting a word in insert mode | **i** |

## Buffers

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Space>bd` | Delete Buffer | **n** |

## Resize split panes

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<M-UP>` | Resize split pane up | **n** |
| `<M-DOWN>` | Resize split pane down | **n** |
| `<M-LEFT>` | Resize split pane left | **n** |
| `<M-DOWN>` | Resize split pane right | **n** |

## Move lines

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<C-k>` | Move line up | **n** |
| `<C-j>` | Move line down | **n** |
| `<C-k>` | Move multiple lines up in visual selection  | **v** |
| `<C-j>` | Move multiple lines down in visual selection | **v** |

## Indent lines in visual selection

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<` | Indent lines to the left | **v** |
| `>` | Indent lines to the right | **v** |

## Add blank line without leaving normal mode

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>o` | Open blank line below | **n** |
| `<Leader>O` | Open blank line above | **n** |

## Add a new file

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>fn` | Add new file | **n** |

# Plugin related Keymaps

## [bufferline.nvim](https://github.com/akinsho/bufferline.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<S-LEFT>` | Go to the previous buffer | **n** |
| `<S-RIGHT>` | Go to the next buffer | **n** |
| `<Space>bp` | Pin Buffer | **n** |
| `<Space>bk` | Pick Buffer | **n** |
| `<Space>b<LEFT>` | Move Buffer to the left | **n** |
| `<Space>b<RIGHT>` | Move Buffer to the right | **n** |
| `<Space>b1` | Go to Buffer 1 | **n** |
| `<Space>b2` | Go to Buffer 2 | **n** |
| `<Space>b3` | Go to Buffer 3 | **n** |
| `<Space>b4` | Go to Buffer 4 | **n** |
| `<Space>b5` | Go to Buffer 5 | **n** |
| `<Space>b6` | Go to Buffer 6 | **n** |
| `<Space>b7` | Go to Buffer 7 | **n** |
| `<Space>b8` | Go to Buffer 8 | **n** |
| `<Space>b9` | Go to Buffer 9 | **n** |

## [cheatsheet.nvim](https://github.com/sudormrfbin/cheatsheet.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Space>cs` | Cheatsheet | **v** |
| `<Space>ce` | Cheatsheet Edit | **v** |

## [Comment.nvim](https://github.com/numToStr/Comment.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `gc` | Add line comment in visual selection | **v** |
| `gb` | Add block comment in visual selection | **v** |
| `gcc` | Add line comment | **n** |
| `gbc` | Add block comment | **n** |
| `gco` | Add comment below | **n** |
| `gcO` | Add comment above | **n** |
| `gcA` | Add comment in the end of the line | **n** |

## [comment-box.nvim](https://github.com/LudoPinelli/comment-box.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>cb` | Comment Box | **n** |
| `<Leader>cc` | Comment Box Catalog | **n** |

## [comment-frame](https://github.com/s1n7ax/nvim-comment-frame)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>cf` | Single Comment Frame | **n** |
| `<Leader>cm` | Multi Comment Frame | **n** |

## Git ([neogit](https://github.com/NeogitOrg/neogit) - [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) - [diffview.nvim](https://github.com/sindrets/diffview.nvim))

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>gg` | Open Neogit | **n** |
| `<Leader>go` | Open Diffview | **n** |
| `<Leader>gc` | Close Diffview | **n** |
| `<leader>gn` | Go to next hunk | **n** |
| `<leader>gp` | Go to previous hunk | **n** |
| `<leader>hs` | Stage Hunk | **n**, **v** |
| `<leader>hr` | Reset Hunk | **n**, **v** |
| `<leader>hS` | Stage Buffer | **n** |
| `<leader>hu` | Undo Stage Buffer | **n** |
| `<leader>hR` | Reset Buffer | **n** |
| `<leader>hp` | Preview Hunk | **n** |
| `<leader>hb` | Blame Line | **n** |
| `<leader>tb` | Git Toggle current blame line | **n** |
| `<leader>hd` | Hunk Diffthis | **n** |
| `<leader>td` | Git Toggle deleted lines | **n** |
| `vih` | Visual Select Hunk | **n** |

## [hop.nvim](https://github.com/phaazon/hop.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>a` | Hop Word | **n** |
| `<Leader>ha` | Hop Anywhere | **n** |
| `<Leader>hl` | Hop Line | **n** |
| `<Leader>h1` | Hop 1 Char | **n** |
| `<Leader>h2` | Hop 2 Chars | **n** |
| `<Leader>hv` | Hop Vertical | **n** |

## [lazy.nvim](https://github.com/folke/lazy.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>la` | Open lazy | **n** |
| `<Leader>ls` | Sync plugins with lazy | **n** |
| `<Leader>lc` | Check plugins with lazy | **n** |

## LSP - [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Space>d` | Open Diagnostic Window | **n** |
| `<Space><LEFT>` | Previous Diagnostic | **n** |
| `<Space><RIGHT>` | Next Diagnostic | **n** |
| `<Space>q` | Send Diagnostic to Locallist | **n** |
| `gD` | Go to Declaration | **n** |
| `gd` | Go to Definition | **n** |
| `K` | Hover | **n** |
| `gI` | Go to Implementation | **n** |
| `<Leader>k` | Signature Help | **n** |
| `<Space>wa` | Add workspace folder | **n** |
| `<Space>wr` | Remove workspace folder | **n** |
| `<Space>wl` | List workspace folders | **n** |
| `<Space>d` | Type Definition | **n** |
| `<Space>rn` | Rename with LSP | **n** |
| `<Space>ca` | Code Action LSP | **n** |
| `gR` | Go to Reference | **n** |
| `<Space>f` | Formatting | **n** |
| `<Space>1f` | Range Fromatting | **n** |

## [noice.nvim](https://github.com/folke/noice.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Space>nn` | Noice Messages | **n** |
| `<Space>nd` | Noice Dismiss | **n** |
| `<Space>nl` | Noice Last | **n** |
| `<Space>nt` | Noice Telescope | **n** |

## [nvim-dap](https://github.com/mfussenegger/nvim-dap)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>db` | Add Breakpoint | **n** |
| `<Leader>dB` | Add Conditional Breakpoint | **n** |
| `<Leader>dc` | Dap Continue | **n** |
| `<Leader>di` | Dap Step Into | **n** |
| `<Leader>dl` | Dap Show Log | **n** |
| `<Leader>do` | Dap Step Over | **n** |
| `<Leader>dr` | Dap Toggle Repl | **n** |
| `<Leader>ds` | Dap Step Out | **n** |
| `<Leader>dt` | Dap Terminate | **n** |
| `<Leader>du` | DAP UI Toggle | **n** |

## [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>ff` | Find Files | **n** |
| `<Leader>fe` | File Browser | **n** |
| `<Leader>fg` | Find Word | **n** |
| `<Leader>fh` | Find Help | **n** |
| `<Leader>fb` | Find Buffers | **n** |
| `<Leader>fu` | Find Undo | **n** |
| `<Leader>fl` | Find Highlight | **n** |
| `<Leader>fk` | Find Keymaps | **n** |
| `<Leader>fd` | Find Diagnostics | **n** |
| `<Leader>fc` | Find Commands | **n** |
| `<Leader>fj` | Find Emoji | **n** |
| `<Leader>fo` | Find Old Files | **n** |
| `<Leader>fs` | Find Symbols | **n** |
| `<Leader>fr` | List Registers | **n** |

## [trouble.nvim](https://github.com/folke/trouble.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>xx` | Trouble Toggle | **n** |
| `gr` | LSP Reference | **n** |
| `<Leader>xw` | Trouble Workspace Diagnostics | **n** |
| `<Leader>xd` | Trouble Document Diagnostics | **n** |
| `<Leader>xl` | Trouble Location List | **n** |
| `<Leader>xq` | Trouble Quickfix | **n** |

## [nvim-toggler](https://github.com/nguyenvukhang/nvim-toggler)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>w` | Toggle Word | **n**, **v** |

## [nvim-treehopper](https://github.com/mfussenegger/nvim-treehopper)

Visual select region with labels.

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `vm` | Go to the previous buffer | **n** |

## [vim-visual-multi](https://github.com/mg979/vim-visual-multi)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<C-n>` | Select words | **n** |
| `n` | Go to next word | **n** |
| `N` | Go one word back | **n** |
| `q` | Quit selection | **n** |
| `<C-UP>` | Create cursors up | **n** |
| `<C-DOWN>` | Create cursors down | **n** |

## [yanky.nvim](https://github.com/gbprod/yanky.nvim)

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>p` | Paste from yanky | **n** |
| `y` | Yank text | **n**, **x** |
| `p` | Put yanked text after cursor| **n**, **x** |
| `P` | Put yanked text before cursor | **n**, **x** |
| `gp` | Put yanked text after selection | **n**, **x** |
| `gP` | Put yanked text before selection| **n**, **x** |
| `<RIGHT>y` | Cycle forward through yank history | **n** |
| `<LEFT>y` | Cycle backward through yank history | **n** |
| `<RIGHT>p` | Put indented after cursor (linewise) | **n** |
| `<LEFT>p` | Put indented before cursor (linewise) | **n** |
| `<RIGHT>P` | Put indented after cursor (linewise) | **n** |
| `<LEFT>P` | Put indented before cursor (linewise) | **n** |
| `>p` | Put and indent right | **n** |
| `<p` | Put and indent left | **n** |
| `>P` | Put before and indent right | **n** |
| `<P` | Put before and indent left | **n** |
| `=p` | Put after applying a filter | **n** |
| `=P` | Put before applying a filter | **n** |