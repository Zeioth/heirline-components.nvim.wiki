You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.compiler_build_type()
```

A clickable label that display the current build type of your build automation utility when using [compiler.nvim](https://github.com/Zeioth/compiler.nvim). You can see it on the top-right corner
![screenshot_2024-03-12_21-45-46_926452484](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/cd9f3f5f-fd6e-4294-8dce-ed99c3db99e9)

You can click it to toggle from `release` to `debug`.
![screenshot_2024-03-12_21-43-31_594973836](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/b3fbd928-cd5c-4a0a-b119-34ec2be9faba)

This component is only compatible with cmake (c) and gradle (java). So most users might prefer not to use it.