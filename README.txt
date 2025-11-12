MetaWatch - Rojo project skeleton
================================

Structure (local):
- default.project.json  (Rojo config)
- src/ReplicatedStorage/MetaWatchModules/BootModule.lua
- src/ReplicatedStorage/MetaWatchModules/AppController.lua
- src/StarterPack/MetaWatch/WatchClient.local.lua
- src/StarterPack/MetaWatch/  <- place SMARTWATCHUIMETAOSACCESORY.rbxmx here (or extract in Studio)
- src/ServerScriptService/MetaWatchServer.server.lua

Quick VSCode + Rojo terminal commands:

1) Start Rojo (ensure rojo is installed):
   rojo serve default.project.json

2) In Studio: open Place > Plugins > Rojo > Connect (or just open the place pointed at Rojo)
   You can also `rojo build -o built.rbxmx -c default.project.json` then open built.rbxmx in Studio.

Importing your .rbxmx:
- Copy your uploaded SMARTWATCHUIMETAOSACCESORY.rbxmx into src/StarterPack/MetaWatch/.
- In Roblox Studio: Import the rbxmx (File > Open or Insert) then drag the SmartWatchUI ScreenGui under the LocalScript (WatchClient.local.lua) so it becomes a child named "SmartWatchUI". 
  Alternatively: open the rbxmx in Studio and place the Tool object directly inside StarterPack.

Replace sound asset placeholders:
- Open src/ReplicatedStorage/MetaWatchModules/BootModule.lua and set BootModule.BootSoundId, PowerOffSoundId, TapSoundId with your uploaded sound asset IDs (format: rbxassetid://12345678).

Testing:
- Run in Studio Play Solo.
- Equip "MetaWatch" tool from StarterPack (or Backpack) and press the power button on the watch UI.
