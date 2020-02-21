Welcome to the MergeQuestieToCodexDB wiki!

Run codes in [WowLua](https://www.curseforge.com/wow/addons/wowlua).

# List units that exist but have no coordinates

Disable `MergeQuestieToCodexDB` before you run the code, Otherwise the result will be wrong.

```
WowLuaFrameOutput:EnableMouse(true)
WowLuaFrameOutput:SetTextCopyable(true)
WowLuaFrameOutput:Clear()

if not CodexDB.questiePatchVersion or not CodexDB.questiePatchVersion.unit then
   print('-- The Questie patch is not loaded and the results will be inaccurate.')
   print('-- Please disable MergeQuestieToCodexDB before you run the script.')
else
   print('-- Questie patch for units: ' .. CodexDB.questiePatchVersion.unit)
end

print('unitsWithoutCoords = {')
local results = {}
for i, v in pairs(CodexDB.units.data) do
   if not v.coords or #v.coords == 0 then
      table.insert(results, i)
      if #results > 30 then
         print(table.concat(results, ',')..',')
         results = {}
      end
   end
end
print('}')
```
