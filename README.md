# YAP
YAP is a simple one-file plugin manager for Neovim, implemented as a
declarative facade built on top of Neovim's own `vim.pack`. It is designed for
my purposes, but at least [one other
person](https://github.com/Steven-S1020/Nixos-Configuration/blob/89fd086f61a5e3dec8a8b46e9a48b07f3dac5d3c/modules/programs/configs/_neovim/lua/yap.lua)
found it useful, so I decided to clean it up and move it into its own repo.

## Installation
```bash
cd ~/.config/nvim/lua/
curl -O https://raw.githubusercontent.com/4jamesccraven/yap/main/yap.lua
echo "require 'yap'.setup()" >> ../init.lua
mkdir plugins # technically optional
```

## Adding Plugins
You are welcome to inspect that file before/after installation, but you do not
need to. To configure plugins, add individual lua files into the plugins
directory. Each file should return a `yap.Plug` specification, which is a lua
table with the following attributes:
```lua
-- PLUGIN SPECIFICATION
---@class yap.Plug
---@field owner string        The owner of the git repo.
---@field repo string         The name of the git repo.
---@field site? string        The site that contains the git repo; must end with '/'.
---                               (default: https://github.com/)
---@field deps? yap.Plug[]    A list of plugins that are dependencies of this one.
---                               Deps can only contain {owner, repo, site?}.
---@field config? fun(): nil  Function that configures the plugin.
---@field immediate? boolean  Start the plugin immediately (default false).
---@field disabled? boolean   Do not install or configure the plugin. (default false).
```
For example, this is a plugin in my real configuration:
`~/.config/nvim/lua/plugins/colorscheme.lua`
```lua
return {
    owner = 'catppuccin',
    repo = 'nvim',
    immediate = true,
    config = function()
        require 'catppuccin'.setup({
            flavour = 'mocha',
            transparent_background = true,
            float = {
                transparent = true,
            },
        })

        vim.cmd.colorscheme 'catppuccin'
    end,
}
```
## Updating
### Plugins
For convenience there are two user commands for updating the actual plugin
state. Each is just a thin wrapper around a `vim.pack` function:
1. `YapUpdate`: Runs `vim.pack.update()`. This will show you changes in each
   plugin, if there are any. `:wq` the buffer to keep them, `:q` it to discard
   them.
2. `YapSync`: This also runs `vim.pack.update()`, but instead of fetching new
   releases, it forces the local plugin state to match the lockfile. This is
   useful for synchronising mult-host configurations. Unlike `YapUpdate`, this
   **does not** ask for confirmation.

### YAP
To update yap itself, curl the latest version of the file again. I will try not
to make breaking changes, but ultimately this is a tool intended for me.

## Licensing
The single source code file of yap is dual-licensed under GPL-3.0-or-later OR
MIT. You may choose either license when using, modifying, or redistributing
YAP.

This may seem like an odd choice, but the simple reason is my dotfiles are GPL
licensed, and I did not want to force consumers of this single file into that.
