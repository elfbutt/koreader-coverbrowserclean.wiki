# Installation
These steps are written for Kobo device owners, who have KOReader installed to `.adds/koreader`, but should work on any device if you replace that location in the steps below with your KOReader installation folder.

* Before plugging your device in: Show the top menu for KOReader. Tap the wrench icon, "More tools", "Plugin management", and disable (uncheck) "Cover browser". Tap "Restart Now."
* Plug in your device.
* Download latest zip from the releases page.
* Open the zip file and copy the folder `projecttitle.koplugin` to the `.adds/koreader/plugins` folder on your device.
* Inside the `projecttitle.koplugin` folder, locate and copy the `fonts` folder to `.adds/koreader` (adding the new fonts to the existing fonts folder)
* Inside the `projecttitle.koplugin` folder, locate and copy the `icons` folder to `.adds/koreader` (adding the new icons to the existing icons folder)
* Eject your device. Show the top menu for KOReader. Tap the wrench icon, "More tools", "Plugin management", and enable (check) "Project Title". Tap "Restart Now."
* You should see the new UI!!! You may wish to configure the new gestures now, or enable the autoscan setting. You may also wish to tap the icon in the upper-right of the new header, and tap "Extract and cache book information" as the previous cache from Cover Browser is separate from this plugin.


# Troubleshooting
If after ejecting, you do not see the new UI:
* Please make sure you disabled "Cover browser" in the first step. This plugin will disable itself automatically if Cover Browser is ever enabled. 
* Check to make sure the fonts and icons are in the right location. This plugin will disable itself automatically if these necessary files aren't found in the expected location.
