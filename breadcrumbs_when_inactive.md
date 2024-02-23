You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.breadcrumbs_when_inactive()
```
This is an alternative breadcrumbs component to display when the window don't have the focus. For example, while using toggleterm.
![screenshot_2024-02-23_20-52-29_751301889](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/74b8654b-5c9a-4ace-915e-1e3598a00acd)

## Important note
You must pass this component to heirline in the right order. For example:

```lua
winbar = {
  init = function(self) self.bufnr = vim.api.nvim_get_current_buf() end,
  fallthrough = false,
  lib.component.breadcrumbs_when_inactive(), -- optional
  lib.component.breadcrumbs(),
},
```