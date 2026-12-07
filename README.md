# PadSplitter
Maps up to 4 keyboards and mice to virtual Xbox 360 controllers via Interception and ViGEm, with per-preset script files and configurable mouse-to-stick feel.

Turn extra keyboards and mice into virtual Xbox 360 controllers on Windows so up to 4 players can share one PC in games that only accept gamepads

Each player 1 to 4 gets their own keyboard and/or mouse which becomes a virtual Xbox pad
Assigned devices are blocked from the desktop so a second mouse wont move your cursor
Mouse movement becomes stick movement with adjustable sensitivity deadzone curve and smoothing
Fully rebindable presets applied live while you play
Optional Blakn pad per player an empty controller that holds a slot
Live Pad view window to check that inputs register

Windows 10/11 64-bit only

# DEPENDENCIES

1 Install ViGEmBus
Download the latest installer from the ViGEmBus releases page https://github.com/nefarius/ViGEmBus/releases and run it Restart if it asks

2 Install the Interception driver
Download Interceptionzip from https://github.com/oblitum/Interception/releases and extract it
Open Command Prompt as administrator
cd into Interception\command line installer then run install-interceptionexe /install
Restart Windows

# Notes
On some Windows builds the installer prints Could not write to \system32\drivers even though it worked After restarting you can check with reg query "HKLM\SYSTEM\CurrentControlSet\Control\Class{4D36E96B-E325-11CE-BFC1-08002BE10318}" /v UpperFilters
The output should include keyboard and kbdclass The mouse equivalent uses {4D36E96F-E325-11CE-BFC1-08002BE10318} and should show mouse and mouclass
If the install is blocked check that Windows Security isnt blocking it Protection history Memory integrity Controlled folder access
To remove it later install-interceptionexe /uninstall then restart

3 Get interceptiondll
From the extracted Interception folder take library\x64\interceptiondll and put it next to PadSplitterexe This file is not included in this repository because of its lisense

# Get PadSplitter

### **Option A download a release: **
Download the zip from the Releases page extract it and put interceptiondll next to PadSplitterexe

### **Option B build it yourself: **
Install the NET 8 SDK not just the runtime https://dotnet.microsoft.com/download/dotnet/80
Open a new Command Prompt in the project folder and run this as a single line dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
The exe is in bin\Release\net80-windows\win-x64\publish\ Put interceptiondll in that same folder

# Use
Double-click PadSplitterexe and accept the administrator prompt
For each player click Assign keyboard and press a key on the keyboard you want and/or Assign mouse and left-click with the mouse you want Dont assign the keyboard and mouse youre using to operate the app
Pick a preset per player The Default is WASD for the left stick mouse for the right stick left/right click for RT/LT Space for A
Optionally tick Blakn pad on a player to create an empty controller for that slot
Click Start pads then launch your game Pads take controller slots in player order
Pad view shows each pad live Presets / bindings edits bindings and mouse feel while you play

Scroll Lock to unblock/stop emulation
Presets are JSON files in a Presets folder next to the exe and your per-player choices are saved in settingsjson

# Troubleshooting
Interception problem popup Driver not installed Windows not restarted interceptiondll missing next to the exe or not running as administrator
ViGEm not working Install or repair ViGEmBus and restart
dotnet says no SDKs found You installed only the runtime install the NET 8 SDK
Game doesnt see the pads Click Start pads before launching the game check Pad view
Locked out of a keyboard or mouse Press Scroll Lock otherwise boot into Safe Mode and run install-interceptionexe /uninstall

# Credits
ViGEm https://github.com/nefarius/ViGEmBus by Nefarius
Interception https://github.com/oblitum/Interception by Francisco Lopes da Silva free for non-commercial use check its license before redistributing
Pad Splitter by Me
GitHub https://github.com/FliyingSquirrel
