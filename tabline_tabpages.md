You can add this component to the tabline section of heirline opts.

```lua
require("heirline-components.all").component.tabline_tabpages()
```
It displays a indicator with the available tabpages.
![screenshot_2024-02-24_00-42-46_331023971](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/f9aed904-c155-4800-9a8d-5dbcb1c0d94c)

Clicking x, will close the specified tab.

## Available providers
These are the available providers for this component and its options.

```lua
heirline.make_tablist { -- tabpages
  provider = provider.tabnr(),
  hl = function(self)
    return hl.get_attributes(heirline.tab_type(self, "tab"), true)
  end,
},
{ -- close button
  provider = provider.close_button {
    kind = "TabClose",
    padding = { left = 1, right = 1 },
  },
  hl = hl.get_attributes("tab_close", true),
  on_click = {
    callback = function() utils.close_tab() end,
    name = "heirline_tabline_close_tab_callback",
  },
},
condition = function() -- display if more than 1 tab.
  return #vim.api.nvim_list_tabpages() > 1
end,
```