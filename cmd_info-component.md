You can add this component to the statusline section of heirline opts.

```lua
require("heirline-components.all").component.cmd_info()
```
You can see how this component look on the center of the next image: When you search text it will show the number of results.
![screenshot_2024-02-21_22-19-52_734842388](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/f0a14dc7-a732-46ab-bc94-a060ea3c1dce)

It will also show a indicator while you are recording a macro
![screenshot_2024-02-21_22-20-08_694744797](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/e9b32b7d-8762-43cf-bc91-a074b557ff40)

## Available providers
These are the available providers for this component and its options.

```lua
macro_recording = {
  icon = { kind = "MacroRecording", padding = { right = 1 } },
  condition = condition.is_macro_recording,
  update = {
    "RecordingEnter",
    "RecordingLeave",
    callback = vim.schedule_wrap(function() vim.cmd.redrawstatus() end),
  },
},
search_count = {
  icon = { kind = "Search", padding = { right = 1 } },
  padding = { left = 1 },
  condition = condition.is_hlsearch,
},
showcmd = {
  padding = { left = 1 },
  condition = condition.is_statusline_showcmd,
},
surround = {
  separator = "center",
  color = "cmd_info_bg",
  condition = function()
    return condition.is_hlsearch()
      or condition.is_macro_recording()
      or condition.is_statusline_showcmd()
  end,
},
condition = function() return vim.opt.cmdheight:get() == 0 end,
hl = hl.get_attributes "cmd_info",
```

For example you could explicitly pass the provider `macro_recording` to the component to customize its icon.
```lua
component.cmd_info({ macro_recording = { icon { kind = "SomeOtherIcon" } } })
```