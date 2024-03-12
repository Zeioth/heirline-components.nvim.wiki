You can add this component to the winbar section of heirline opts.

```lua
require("heirline-components.all").component.compiler_build_type()
```

A clickable label that display the current build type of your build automation utility when using [compiler.nvim](https://github.com/Zeioth/compiler.nvim). You can see it on the top-right corner
![screenshot_2024-03-12_21-39-37_349221037](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/9ad7e6fd-1039-4c3f-8e65-804f1fe680d7)

You can click it to toggle from `release` to `debug`.
![screenshot_2024-03-12_21-39-50_909060152](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/ea9e80c5-1454-4f55-baf3-244160d6fb45)

This component is only compatible with cmake (c) and gradle (java). So most users might prefer not to use it.