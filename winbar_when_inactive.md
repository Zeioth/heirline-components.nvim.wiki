You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.winbar_when_inactive(),
```
If you use this component before the definition of your winbar components, then the winbar will turn empty when the window loses focus. Like when you are in the terminal, neotree, aerial, etc.
![screenshot_2024-02-23_20-52-29_751301889](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/74b8654b-5c9a-4ace-915e-1e3598a00acd)

## Important note
You must pass this component to heirline in the right order. For example:

```lua
winbar = {
  init = function(self) self.bufnr = vim.api.nvim_get_current_buf() end,
  fallthrough = false,
  lib.component.winbar_when_inactive(), -- optional
  {
    -- your other winbar components
    lib.component.breadcrumbs(), -- for example
  }
},
```