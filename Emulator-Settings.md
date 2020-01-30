[[images/emulator.png]]

The Emulator Tab allows you to configure various Xenia options (RPCS3 lacks the useful command line parameters to enable this configuration) and change your emulator executable and external save file. As the first two options were already covered on the [First Time Setup page](First-Time-Setup), we will skip them and detail the various Xenia options available.

***

### Graphics API
This option will allow you to change Xenia’s Graphics API between DirectX 12 and Vulkan, this should only be changed if your computer cannot run Xenia with DirectX 12, as the Vulkan Renderer is very inaccurate and causes multiple graphical anomalies in game.

### Force Render Target Views
This option changes Xenia to use the Render Target Views system; however, this option heavily slows the game down and should be left unchecked in most cases.

### 2x Resolution
This options causes the game to render and output at a higher resolution (1440p rather than 720p), while this increases the game’s visual quality, it severely increases Xenia’s performance requirements, often slowing the game to half speed, and should be left unchecked in most cases.

### V-Sync
This options synchronises Xenia to your monitor’s refresh rate to help prevent screen tearing issues.

### Enable Gamma
Changes Xenia’s Gamma setting, resulting in more accurate colours in game.

### Launch in Fullscreen
This option will maximise Xenia to fill your monitor upon launch, unchecking this option will keep it in a 1280x720 window instead.

### Discord Rich Presence
This option will enable the Discord Rich Presence support in Xenia. if Discord is open, then your now playing status will read playing Xenia and clicking on it will show that you are playing SONIC THE HEDGEHOG. Unchecking this option will remove the information showing what game is being played.

[[images/discord_rich_presence.PNG]]
