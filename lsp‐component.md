You can add this component to the statusline section of heirline opts.

```lua
require("heirline-components.all").component.lsp()
```
You can see how this component look on the right of the next image: It will show the currently loaded lsp clients.
![screenshot_2024-02-27_19-08-24_496835658](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/eddbb2af-5708-4c1d-b94a-4dce4f2f4497)
While the clients are loading, you will see a % load indicator.
![screenshot_2024-02-27_19-07-18_634049513](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/8a6d3702-52a2-4aae-9779-5cffb8abb0fe)

## Available providers
These are the available providers for this component and its options.

```lua
lsp_progress = {
  str = "",
  padding = { right = 1 },
  update = {
    "User",
    pattern = { "HeirlineComponentsUpdateLspProgress" },
    callback = vim.schedule_wrap(function() vim.cmd.redrawstatus() end),
  },
},
lsp_client_names = {
  str = "LSP",
  update = {
    "LspAttach",
    "LspDetach",
    "BufEnter",
    "VimResized",
    callback = vim.schedule_wrap(function() vim.cmd.redrawstatus() end),
  },
  icon = { kind = "ActiveLSP", padding = { right = 2 } },
},
hl = hl.get_attributes "lsp",
surround = {
  separator = "right",
  color = "lsp_bg",
  condition = condition.lsp_attached,
},
on_click = {
  name = "heirline_lsp",
  callback = function() vim.schedule(vim.cmd.LspInfo) end,
},
```

For example to disable the lsp client names: 
```lua
component.lsp(lsp_client_names = false)
```

## More info
The provider `lsp_progress` can be manually updated by triggering the event `User HeirlineComponentsUpdateLspProgress`. But this is not necessary.