### Where can I see the full color palette?

The visual palette is [here](https://github.com/thesimonho/kanagawa-paper.nvim/blob/master/palette_colors.md), and is automatically updated whenever colors are added/changed.

### Switch theme by time of day

This theme relies on `vim.o.background` to determine whether the light or dark variant should be used. Because of that, you can use something like this to switch themes depending on the current time of day:

```lua
local hour = os.date("*t").hour
vim.o.background = (hour >= 7 and hour < 19) and "light" or "dark"
```