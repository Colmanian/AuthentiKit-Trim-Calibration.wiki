## 👨‍💻 Pre-release To Do List
- [x] Basic GUI
- [x] DirectX API integration for reading hardware inputs
- [x] vJoy API integration for outputting to virtual devices
- [x] Error Handling
- [x] Multithreaded mapping processors
- [x] Start/stop mappings
- [x] Basic Axis mapping
- [x] Basic Button mapping
- [x] Raw encoder axis mapping
- [x] Add/remove mappings
- [x] Save and load user configs
- [x] Preset for MSFS FlyingIron Spitfire Mk. IX, detecting AuthentiKit / Leo Bodnar board if connected
- [x] Builds to desktop application
- [x] Set up virtual test environment
- [x] Installer
- [x] Uninstaller
- [x] Help/About pages and link to error reporter
- [x] Icon
- [x] Add groups to save file XML structure
- [x] Preserve settings on upgrade
- [x] Save settings without needing admin permissions
- [x] Consistent naming between vJoy, the app and MSFS
- [x] Update Spitfire MK.IX preset to use only the button mappings (not raw encoder mappings)
- [x] Output channels match the mapping type (e.g. can only choose vJoy Axis in axis mappings, not buttons)
- [x] Auto start with windows option
- [x] Option to start and stop all mappings
- [x] Button Mapping Threshold Control
- [x] Axis mapping sensitivity slider
- [x] Defaults to user directory
- [x] Help links for mappings
- [x] FAQs page

## 💡 Ideas/Wishlist
* Axis -> Axis Mappings for calibration and reversal
* Fully integrate virtual output, removing user dependance on vJoy with custom named vitual devices axes and buttons
* Display vJoy output in GUI for easy calibration
* Traffic light indicators for started/stopped/errored statuses for mappings
* Group mappings (e.g. Quadrant, Control Column etc.)
* Raw encoder button mapping

## 🛠 Version 1.2 Working Notes

* You need to update the dev documentation to use the x64 .Net 6 SDK, VS 22 with .Net Desktop App install option and and ensure that this extension is downloaded https://marketplace.visualstudio.com/items?itemName=VisualStudioClient.MicrosoftVisualStudio2022InstallerProjects

* Either provide a 32 bit and 64 bit installer and update user docs as appropriate

* Get a Windows 11 VM set up to get to the bottom of the DPI scalling issue

* If you get Cam's installer working, be sure to remove all references to InstallForge

