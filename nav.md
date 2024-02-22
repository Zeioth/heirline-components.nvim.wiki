You can add this component to the statusline section of heirline opts.
```lua
require("heirline-components.all").component.nav()
```
You can see it at the right of this image (line number + percentage + progress bar)
![screenshot_2024-02-22_16-49-52_253976183](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/e23a50d8-4607-445b-b44e-9217fb442c29)

## Available providers
These are the available providers for this component and its options.

```lua
ruler =  {}      -- if set, displays the current line number and column
percentage =  {} -- if set, displays the current navigation percentage.
scrollbar =  {}  -- if set, displays a interactive square that fills depending the point of the document you are.
```