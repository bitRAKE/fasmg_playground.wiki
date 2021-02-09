Often we have output from other sources that need slight changes to be compatible with fasmg. Common among them is the joining of lines with the continuation character `\`. Editors using SciTE or a compatible LUA interface should be able to use this function:

```lua
-- convert sequence of lines into fasmg compatible sequence
-- assume no lines have comments on the end
-- lines without commas get ",\" to continue line
-- lines with commas get "\" to continue line
function fasmg_LineContinuations()
  local sel = editor:GetSelText()
  local pointer = 1
  local out = ""

  -- assume commas are present?
  if string.find(sel,',\r?\n',pointer) == nil then
    tail = ',\\\n'
  else
    tail = '\\\n'
  end

  repeat
    part = string.find(sel,'\r?\n',pointer)
    if part == nil then
      -- no tail on last line
      out = out .. string.sub(sel,pointer,string.len(sel)-1)
      break
    else
      out = out .. string.sub(sel,pointer,part-1) .. tail
    end
    pointer = part + 1
  until pointer > string.len(sel)
  editor:ReplaceSel(out)
end
```
