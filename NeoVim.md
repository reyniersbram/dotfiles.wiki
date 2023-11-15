# Table of Contents
- [Bufferline](https://github.com/reyniersbram/dotfiles/wiki/NeoVim#Bufferline)

# [Bufferline](https://github.com/akinsho/bufferline.nvim)

Depends on [vim-bbye](https://github.com/moll/vim-bbye) to close buffers.

## Issues
When using certain terminal emulators, the `padded_slope` and `padded_slant` separator style do not render properly, so a small fix in the source code has to be made when this is the case.

Apply following patch to `$XDG_DATA_HOME/`*`location_off_nvim_plugins`*`/bufferline.nvim/lua/bufferline/constants.lua`.

```diff
--- constants.lua
+++ constants.lua
@@ -21,8 +21,8 @@
   [M.sep_names.thick] = { "▌", "▐" },
   [M.sep_names.slant] = { "", "" },
   [M.sep_names.slope] = { "", "" },
-  [M.sep_names.padded_slant] = { "" .. M.padding, "" .. M.padding },
-  [M.sep_names.padded_slope] = { "" .. M.padding, "" .. M.padding },
+  [M.sep_names.padded_slant] = { M.padding .. "", "" .. M.padding },
+  [M.sep_names.padded_slope] = { M.padding .. "", "" .. M.padding },
 }
 
 M.positions_key = "BufferlinePositions"
```
See [this](https://github.com/akinsho/bufferline.nvim/pull/620) pull request.