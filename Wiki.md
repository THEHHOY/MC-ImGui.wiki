# MC ImGui wiki
## How to make your first GUI
### Require it
So require it with
```lua
local imgui = require("mc-imgui") -- Use the correct relative path.
```
### Initialize the api
```lua
imgui.init(
  window.create(
    term.current(),
    1,
    1,
    term.getSize()
  ), -- The top-level window
  term.current() -- the current terminal so it can reset to there after drawing and doing stuff
)
-- Optional
imgui.setStyle({
  primary = colors.blue,
  secondary = colors.gray,
  background = colors.black,
  text = colors.white
})
```
### Creating a frame
So after all of that setupign the imgui you setup the frame. You can have multiple frames
```lua
local frame = imgui.createFrame(
  "Example", -- The title/label
  3, -- The x of the window
  3, -- The y of the window
  10,-- the width of the window
  10 -- the height of the window
)

-- If you hate the indentation do this
frame.indent(false)
```

### Creating an element
```lua
local label = imgui.objects.label{
  id = "label_1", -- The id
  label = "Label",-- The text on the button
  x = 1,          -- The x of the button
  y = 1           -- The y of the button
}
```
### Inserting the element in a frame
frame and label are previously defined
```lua
frame.insert(label)
```
### Event loop
```lua
while true do
  imgui.render()
  local ev = {os.pullEvent()}
  local imguiEv = imgui.getEvents(ev) -- Allows for window to be interactable and it makes events based on the global event
end
```
### Everything at once
```lua
local imgui = require("mc-imgui") -- Use the correct relative path.

imgui.init(
  window.create(
    term.current(),
    1,
    1,
    term.getSize()
  ), -- The top-level window
  term.current() -- the current terminal so it can reset to there after drawing and doing stuff
)
-- Optional
imgui.setStyle({
  primary = colors.blue,
  secondary = colors.gray,
  background = colors.black,
  text = colors.white
})

local frame = imgui.createFrame(
  "Example", -- The title/label
  3, -- The x of the window
  3, -- The y of the window
  10,-- the width of the window
  10 -- the height of the window
)

-- If you hate the indentation do this
frame.indent(false)

local label = imgui.objects.label{
  id = "label_1", -- The id
  label = "Label",-- The text on the button
  x = 1,          -- The x of the button
  y = 1           -- The y of the button
}

frame.insert(label)

while true do
  imgui.render()
  local ev = {os.pullEvent()}
  local imguiEv = imgui.getEvents(ev) -- Allows for window to be interactable and it makes events based on the global event
end
```