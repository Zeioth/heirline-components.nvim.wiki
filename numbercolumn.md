You can add this component to the statuscolumn section of heirline opts.

```lua
require("heirline-components.all").component.numbercolumn()
```
On the left side of the image you can see it displays a numeric indicator of every line on the statuscolumn area.
![screenshot_2024-02-24_01-05-22_687350617](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/a13c9dd0-7635-4fe4-99b2-8e0d4582fa71)

Clicking a line number, will toggle a break point.
![screenshot_2024-03-03_21-47-54_977695709](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/155cf522-d3bc-4762-98d4-8ded764c2eda)

## Available providers
These are the available providers for this component and its options.

```lua
numbercolumn = { padding = { right = 1 } },
condition = condition.numbercolumn_enabled,
on_click = {
  name = "line_click",
  callback = function(...)
    local args = core_utils.statuscolumn_clickargs(...)
    if args.mods:find "c" then
      if is_available "nvim-dap" then require("dap").toggle_breakpoint() end
    end
  end,
},
```