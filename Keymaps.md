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
| `<C-k>` | Resize split pane up | **n** |
| `<C-j>` | Resize split pane down | **n** |
| `<C-K>` | Resize split pane left | **n** |
| `<C-K>` | Resize split pane right | **n** |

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

## bufferline.nvim

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<S-LEFT>` | Go to the previous buffer | **n** |
| `<S-RIGHT>` | Go to the next buffer | **n** |

## Treesitter-treehopper

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `vm` | Go to the previous buffer | **n**, **o**, **x** |

## lazy.nvim

| Keystrokes | Descpription | Mode |
| --- | --- | --- |
| `<Leader>la` | Open lazy | **n** |
| `<Leader>ls` | Sync plugins with lazy | **n** |
| `<Leader>lc` | Check plugins with lazy | **n** |