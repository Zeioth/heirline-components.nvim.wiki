You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.breadcrumbs()
```
It displays breadcrumbs indicating where the cursor currently is, symbol wise.
![screenshot_2024-02-23_20-42-42_773737212](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/1a626e79-6611-405a-b1d7-eaf32d072eda)

## Available providers
These are the available providers for this component and its options.

```lua
hl = hl.get_attributes("winbar", true),
padding = { left = 1 },
condition = condition.aerial_available,
update = "CursorMoved",
```

For example you could change the highlights
```lua
component.breadcrumbs { hl = <your_highlights> },
```