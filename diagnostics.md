You can add this component to the statusline section of heirline opts.

```lua
require("heirline-components.all").component.diagnostics()
```
You can see how this component look on the left of the next image: It displays the errors, warnings, and info of your current buffer when a linter is enabled on Neovim.
![screenshot_2024-02-23_18-05-08_184173669](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/ed730bac-7353-4cea-9ea5-df3a9033cb4b)

If you click this area, it will list all the diagnostics of the current buffer.
![screenshot_2024-02-23_18-06-15_327076909](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/67b154f8-cbfe-4cab-9c63-c380959f659e)

## Available providers
These are the available providers for this component and its options.

```lua
ERROR = {icon = { kind = "DiagnosticError", padding = { left = 1, right = 1 } },}, -- if set, it will display icon+number of errors.
WARN = {icon = { kind = "DiagnosticWarn", padding = { left = 1, right = 1 } },}, -- if set, it will display icon+number of warnings.
INFO = {icon = { kind = "DiagnosticInfo", padding = { left = 1, right = 1 } },}, -- if set, it will display icon+number of info.
HINT = {icon = { kind = "DiagnosticHint", padding = { left = 1, right = 1 } },}, -- if set, it will display icon+number of hints.
surround = {
  separator = "left",                                                        -- where to add the separator.
  color = "diagnostics_bg",                                                  -- you can set a custom background color, for eample "#444444".
  condition = require("heirline-components.all").condition.has_diagnostics   -- a function that determines when to display the git branch indicator.
},
hl = hl.get_attributes "diagnostics",                                        -- you can specify your own hilight group here.
on_click = { name = "<your_event_name", callback = function() end }          -- what happens when you click the component.
update = { "DiagnosticChanged", "BufEnter" },                                -- events that make the component refresh.
```

For example you could explicitly disable all the providers of this component except errors.
```lua
component.diagnostics(ERROR = {}, WARN = false, INFO = false, HINT = false)
```