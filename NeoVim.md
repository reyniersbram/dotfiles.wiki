# Table of Contents
- [Bufferline](https://github.com/reyniersbram/dotfiles/wiki/NeoVim#Bufferline)

# [Bufferline](https://github.com/akinsho/bufferline.nvim)

Depends on [vim-bbye](https://github.com/moll/vim-bbye) to close buffers.

## Issues
When using the [Alacritty](https://github.com/alacritty/alacritty) terminal emulator, the `padded_slope` and `padded_slant` separator style do not render properly, so a small fix in the source code has to be made.

In the file `$XDG_DATA_HOME/nvim/site/pack/packer/start/bufferline.nvim/lua/bufferline/constants.lua`, change this line:
```lua
[M.sep_names.padded_slant] = { "" .. M.padding, "" .. M.padding },
```
into this:
```lua
[M.sep_names.padded_slant] = { M.padding .. "", "" .. M.padding },
```
See [this](https://github.com/akinsho/bufferline.nvim/pull/620) pull request.