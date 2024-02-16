You can add this component to the statusline section of heirline opts.

```lua
require("heirline-components.lua").component.cmd_info(),
```
You can see how this component look on the extremes of the next image. It will show blue for normal mode, green for insert mode... etc.
![screenshot_2024-02-16_21-56-49_162200199](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/5a4c2bac-eefb-443a-9f12-8ce5cf3c3ed7)

If you prefer the look of classic vim, you can add it like:
```lua
require("heirline-components.core").component.mode { mode_text = { "center" } } -- on the left side
require("heirline-components.core").component.mode { mode_text = {"center"}, surround = { separator = "right" } } -- on the right side
```
![screenshot_2024-02-16_22-03-00_301764056](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/e9e94075-3fa3-4e5c-b7d2-3d4a970dd511)
