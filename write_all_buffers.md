You can add this component to the winbar section of heirline opts.
```lua
require("heirline-components.all").component.write_all_buffers()
```

You can click the write all buffers button to write all currently loaded buffers.
![screenshot_2024-03-12_22-04-13_532515571](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/c5b0ddec-f13e-4a4f-868f-0590a92fa0ce)


No notification will be displayed, but the statusbar will blink for a moment to give you feedback.

## More info
This component can be confusing if you have many buffers, so it's a good idea to use it along with the `Bufs` section of `neotree`
![screenshot_2024-03-12_22-07-24_553323317](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/a5f518ce-bb76-49e2-837a-b0c63d82dd79)
