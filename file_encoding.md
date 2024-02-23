You can add this component to the statusline section of heirline opts.
```lua
require("heirline-components.all").component.file_encoding()
```
You will see it like `file format + file encoding`
![screenshot_2024-02-22_16-49-52_253976183](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/e23a50d8-4607-445b-b44e-9217fb442c29)

## Available providers
These are the available providers for this component and its options.

```lua
file_format = { padding = { left = 1, right = 0 } },   -- if set, displays the OS the current buffer is currently encoded for.
file_encoding = { padding = { left = 1, right = 0 } }, -- if set, displays the encoding format the current buffer currently has.
```