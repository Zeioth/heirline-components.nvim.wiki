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
-- Note: We don't currently expose the provider for creating the tabpages,
--       or the close button, so you can only customize the condition.

condition = function() -- display if more than 1 tab.
  return #vim.api.nvim_list_tabpages() > 1
end,
```