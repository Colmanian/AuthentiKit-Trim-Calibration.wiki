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
* Fully integrate virtual output, removing user dependence on vJoy with custom named virtual devices axes and buttons
* Display vJoy output in GUI for easy calibration
* Traffic light indicators for started/stopped/errored statuses for mappings
* Group mappings (e.g. Quadrant, Control Column etc.)
* Raw encoder button mapping

## 🛠 Version 1.3 Working Notes

- [x] Get Solution working in VS 17.6.2 on Windows 11
- [x] Ensure building against latest .Net 6 SDK (6.0.311)
- [ ] Bf 109 Preset
- [x] Test and Merge contributor pull request for minimise to tray behaviour 
- [x] Add in setting to minimise to system tray
- [ ] Get license in the installer
- [x] Requirements analysis from feedback
- [ ] Investigate Potential Bug - Start on Windows Start indicator not working in menu
- [ ] Update Version in App
- [ ] Update Docs
- [ ] Update Readme