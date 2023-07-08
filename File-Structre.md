# File Tree

```shell
~/.config/nvim
│
├── lua
│   ├── core
│   │   ├── autocommands.lua
│   │   ├── usercommands.lua
│   │   ├── keymaps.lua
│   │   └── options.lua
│   └── plugins
│       ├── init.lua
│       ├── plugin_1.lua
│       ├── plugin_2.lua
│       ├── **
│       └── plugin_xx.lua
├── snippets
│   ├── javaspript.lua
│   └── lua.lua
├── ftpplugin
│   └── java.lua
│── init.lua
└── cheatsheet.txt
```

# Understanding the file tree

## `./init.lua`

Main file is `init.lua` in the root directory.
In this file is the code to bootstrap lazy.nvim.