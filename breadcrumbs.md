You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.breadcrumbs()
```
It displays breadcrumbs indicating where the cursor currently is, symbol wise.
![screenshot_2024-02-23_20-51-06_960201177](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/3da9c64c-68b0-4dc5-86ad-26de7dcd2bc7)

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
component.breadcrumbs({ hl = <your_highlights> })
```

## More info
You can change the symbols displayed in the component in your config of the plugin `aerial`

```lua
-- Show only functions
filter_kind = {
  "Function"
},
```