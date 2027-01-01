# Cobalt Studio release notes

## v2.0.13
- Removes the server welcome card controls and Instagram analyzer from Cobalt Studio and the bot.
- Adds a Discord-style rules preview and a direct Post rules action in the dashboard.
- Adds configurable automatic Cobalt Studio release cards with an optional everyone mention.
- Refreshes the Cobalt Studio download page.

## v2.0.12
- Adds configurable Cobalt join welcome cards with image uploads and live previews.
- Adds saved server rules and ticket panel setup from the dashboard, with image uploads and previews.
- Includes matching bot support for the new dashboard settings.

## v2.0.11
- Routes uninstall through a hidden Windows Script Host launcher to avoid a PowerShell console flash.
- Shows Installed/Uninstalled briefly before setup and uninstall windows close automatically.
- Makes only the Continue button resume a remembered Discord account.


## v2.0.10
- Hides the PowerShell host window when Windows launches the uninstaller.
- Closes the uninstall UI automatically after removal is scheduled.
- Explicitly hides and closes setup before launching Cobalt Studio.


## v2.0.9
- Added a branded uninstall window with an explicit Uninstall button and progress feedback.
- Removed the release/checksum link from the download landing page.


## v2.0.8
- Replaced PowerShell BackgroundWorker installation with a separate worker process to prevent missing-runspace errors.
- Kept the setup UI responsive with progress updates from the installer process.


## v2.0.7
- Installer now records detailed setup logs and displays readable error details when a setup step fails.


## v2.0.6
- Added an in-app check for the latest published Cobalt Studio release.
- The app shows an update notice and opens the signed-official download page when an update is ready.
- The app closes before setup starts, so Windows can replace its installed files.

## v2.0.5
- Added a Windows uninstall entry and Start menu uninstall shortcut.
- Added a visible setup step and a branded Discord sign-in completion screen.
