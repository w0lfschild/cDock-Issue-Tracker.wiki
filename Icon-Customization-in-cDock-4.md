Until a GUI is created for custom icons here's what's supported in cDock 4.

Theming app tiles

- Get the bundle identifier of the application you want to use
- Place a .png, .jpg, or .gif in the current theme folder and set the name to the bundle identifier
- `~/Library/Application Support/cDock/themes/Banana/com.google.chrome.png` would replace the icon for Chrome

Theming specific tiles

- Place a .png, .jpg, or .gif in the current theme folder and set the name to one of the following
- `DOCKFolderTile` - folders
- `DOCKSpacerTile` - spacers
- `DOCKSeparatorTile` - separators
- `DOCKTrashTileEmpty` - trash empty
- `DOCKTrashTileFull` - trash full
- `~/Library/Application Support/cDock/themes/Banana/DOCKTrashTileEmpty.png` would replace the icon for the empty trash can

Theming trash empty sound

- Place a .mp3 in the current theme folder and set the name to the following
- `TRASHEMPTY` - trash empty sound
- `~/Library/Application Support/cDock/themes/Banana/TRASHEMPTY.mp3` would play when the trash empties

Restart the Dock after making changes to see effects.
