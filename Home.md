Welcome to the MergeQuestieToCodexDB wiki!

Run codes in [WowLua](https://www.curseforge.com/wow/addons/wowlua).

# List units that exist but have no coordinates

Disable `MergeQuestieToCodexDB` before you run the code, Otherwise the result will be wrong.

```
WowLuaFrameOutput:EnableMouse(true)
WowLuaFrameOutput:SetTextCopyable(true)
WowLuaFrameOutput:Clear()

if not CodexDB.questiePatchVersion.unit then
   print('The Questie patch is not loaded and the results will be inaccurate.')
   print('Please disable MergeQuestieToCodexDB before you run the script.')
end

for i, v in pairs(CodexDB.units.data) do
   if not v.coords or #v.coords == 0 then
      print('https://classic.wowhead.com/npc='..i)
   end
end
```
