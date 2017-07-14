Roblox appears to update in the following manner:
* `RobloxPlayerLauncher.exe` is ran.
  * If there is an update and the name is not `RobloxPlayerLauncher.exe`, then Roblox will crash.
* A temporary file is downloaded and ran. `RobloxPlayerLauncher.exe` quits.
* The new version folder is created.
* The new `RobloxPlayerLauncher.exe` is created.
* All other files are created.
* The new `RobloxPlayerLauncher.exe` is ran, joining the place intended to be joined from the first step.

Roblox Steam Launcher *should* be able to apply changes after `RobloxPlayerLauncher.exe` is created and written to.