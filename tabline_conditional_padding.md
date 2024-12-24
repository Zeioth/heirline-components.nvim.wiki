You can add this component to the tabline section of heirline opts.

```lua
require("heirline-components.all").component.tabline_conditional_padding()
```
It applies padding under certain conditions. For example, given the next screenshot
![screenshot_2024-02-23_21-43-06_942302604](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/adb820d8-25df-4f69-97d1-d9392bc9a390)

If we open nerdtree, it will apply padding to the components of the tabline:
![screenshot_2024-02-23_21-41-45_183029696](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/8959153b-0fcc-44e1-8106-7a1b47fdf4e5)

## Available providers
These are the available providers for this component and its options.

```lua
-- If it returns 1 or more, add padding. If return false, don't.
condition = function(self)
  self.winid = vim.api.nvim_tabpage_list_wins(0)[1]
  local pattern = (opts and opts.pattern) or {
    filetype = { "aerial", "dapui_.", "dap%-repl", "neo%-tree", "NvimTree", "edgy" },
    buftype = {}
  }
  return condition.buffer_matches(
    pattern,
    vim.api.nvim_win_get_buf(self.winid)
  )
end,
-- Amount of padding is self-caltulated based on the opened panel.
provider = function(self)
  return string.rep(" ", vim.api.nvim_win_get_width(self.winid) + 1)
end,
hl = { bg = "tabline_bg" },
```

## Examples
For example you could change the condition with
```lua
component.tabline_conditional_padding({ condition = function() end })
```

Or how the padding is applied with
```lua
component.tabline_conditional_padding({ provider = function() end })
```

Or the background color of the padding with
```lua
component.tabline_conditional_padding({ bg = "#777777" })
```