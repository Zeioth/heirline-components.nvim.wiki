You can add this component to the statuscolumn section of heirline opts.

```lua
require("heirline-components.all").component.signcolumn()
```
On the left side of the image you can see it displays a vertical highlight indicating the lines that have been modified since the last commit (hunk).
![screenshot_2024-02-24_01-12-46_770072633](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/df4c5a29-7a9e-40d2-bc89-09ebc3109b78)

## Available providers
These are the available providers for this component and its options.

```lua
signcolumn = {},
condition = condition.signcolumn_enabled,
on_click = {
  name = "sign_click",
  callback = function(...)
    local args = core_utils.statuscolumn_clickargs(...)
    if
      args.sign
      and args.sign.name
      and env.sign_handlers[args.sign.name]
    then
      env.sign_handlers[args.sign.name](args)
    end
      -- vim.cmd(":silent! Gitsigns preview_hunk") -- Show hunk on click
  end,
},
```

## More info
This component won't display if you don't have the plugin [gitsigns](https://github.com/lewis6991/gitsigns.nvim).