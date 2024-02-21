You can add this component to the statusline section of heirline opts.

```lua
require("heirline-components.lua").component.cmd_info()
```
You can see how this component look on the center of the next image: When you search text it will show the number of results.
![screenshot_2024-02-21_22-19-52_734842388](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/f0a14dc7-a732-46ab-bc94-a060ea3c1dce)

It will also show a indicator while you are recording a macro
![screenshot_2024-02-21_22-20-08_694744797](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/e9b32b7d-8762-43cf-bc91-a074b557ff40)


## Available providers
These are the available providers for this component and its options.

```lua
macro_recording =  { icon { kind = "MacroRecording", padding = 1 } } -- if set, it displays a indicator while recording a macro.
search_count = { { icon { kind = "Search", padding = 1 } } -- if set, it displays a indicator while navigating search results.
```

For example you could explicitly pass them to the component to customize the icons.
```lua
component.cmd_info(
  macro_recording =  { icon { kind = "MacroRecording", padding = 1 } }, 
  search_count = { { icon { kind = "Search", padding = 1 } }
)
```