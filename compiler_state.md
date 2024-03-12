You can add this component to the statusline section of heirline opts.
```lua
require("heirline-components.all").component.compiler_state()
```
You will see it spinning while [compiler.nvim](https://github.com/Zeioth/compiler.nvim) or [overseer.nvim](https://github.com/stevearc/overseer.nvim) are compiling/running.
![screenshot_2024-03-12_21-23-23_975200349](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/64bf605a-4f65-4615-a91e-8440c200a7cb)

While compiling it will show a animated spinner
![screenshot_2024-03-12_21-24-05_024016715](https://github.com/Zeioth/heirline-components.nvim/assets/3357792/4a11c280-7311-4c81-9e47-881fae9df362)

Additionally, you can click the button to toggle the compiler results.