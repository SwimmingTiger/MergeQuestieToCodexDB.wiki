Welcome to the MergeQuestieToCodexDB wiki!

Run codes in [WowLua](https://www.curseforge.com/wow/addons/wowlua).

# List units that exist but have no coordinates

Disable `MergeQuestieToCodexDB` before you run the code, Otherwise the result will be wrong.

```
WowLuaFrameOutput:EnableMouse(true)
WowLuaFrameOutput:SetTextCopyable(true)
WowLuaFrameOutput:Clear()

for i, v in pairs(CodexDB.units.data) do
   if not v.coords   or #v.coords == 0 then
      print(i)
   end
end
```
