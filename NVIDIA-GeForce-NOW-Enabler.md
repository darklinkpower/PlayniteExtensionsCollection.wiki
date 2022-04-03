## Configuring and How to use
1. Configure extension settings to how you like. You can configure to update the database automatically during Playnite startup, on library update or you can disable them if you only intend to do it manually from the extensions submenu.

![](https://raw.githubusercontent.com/darklinkpower/PlayniteExtensionsCollection/master/screenshots/NVIDIAGeForceNowEnabler/wiki_01.jpg)

2. If you use the extensions submenu, you will be shown a dialog with the results.

![](https://raw.githubusercontent.com/darklinkpower/PlayniteExtensionsCollection/master/screenshots/NVIDIAGeForceNowEnabler/wiki_02.jpg)

![](https://raw.githubusercontent.com/darklinkpower/PlayniteExtensionsCollection/master/screenshots/NVIDIAGeForceNowEnabler/wiki_03.jpg)

3. Games that have been succesfully detected as supported, will have a "NVIDIA GeForce NOW" feature added to them and will show the option to launch them via the service when launching them.

![](https://raw.githubusercontent.com/darklinkpower/PlayniteExtensionsCollection/master/screenshots/NVIDIAGeForceNowEnabler/wiki_04.jpg)

## Troubleshooting
### Extension is setting my games as installed
This is always done for compatible when the extension setting to show Play Actions is enabled to allow the extension to show it as an option during game startup. A notification message will be shown when this happens or will be said in the results dialog.

![](https://raw.githubusercontent.com/darklinkpower/PlayniteExtensionsCollection/master/screenshots/NVIDIAGeForceNowEnabler/wiki_05.jpg)

### NVIDIA GeForce NOW executable not found error notification
That means NVIDIA GeForce NOW was not detected as installed. To fix this, install NVIDIA GeForce Now from [here](https://www.nvidia.com/en-us/geforce-now/download/).

### Game doesn't show the Play Action to launch via NVIDIA GeForce Now when it is launched
1. First verify that the issue is not [NVIDIA GeForce NOW executable not found error notification](#nvidia-geforce-now-executable-not-found-error-notification)
2. Verify that the NVIDIA GeForce Now database has been updated by using the extension submenu function or automatically done on Playnite startup or library update if it has been configured in settings
3. If the game has a installation directory set by their library plugins, the extension will skip showing the Play Action to prevent unnecessarily showing it for games that are already installed and can be launched by them.
4. Verify that the game has the "NVIDIA GeForce NOW" feature. If it doesn't have it, it means the game was not detected as compatible and the Play Action to launch with the service won't be available when starting the game.
5. If you are sure that the game is available in the service and it was still not detected, it could be because the extension couldn't match the game in Playnite with the one used by NVIDIA GeForce Now database. While this is not an issue for Steam games, games from other services can have this issue. To verify if this is the case, you can check the [database file](https://games.geforce.com/graphql?query=%0d%0a%20%20%20%20%20%20%20%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20apps(vpcId:%20"NP-SEA-01"%20language:%20"en_US"%20first:%201300,%20after:%20"MA==")%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20numberReturned%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20pageInfo%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20hasNextPage%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20endCursor%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20}%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20items%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20cmsId%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20title%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20type%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20variants%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20id%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20title%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20appStore%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20gfn%20{%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20status%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20releaseDate%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20}%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20osType%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20storeId%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20%20}%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20%20%20}%0d%0a%20%20%20%20%20%20%20%20%20%20%20%20}%0d%0a%20%20%20%20%20%20%20%20}) used by the extension and verify if the name of a game variant with the store belonging to the plugin of your game is the same in both Playnite and in this database. If you find the game you are looking for, you can change the name in Playnite to the same used in the database to match them during launch and as an option, you can preferably contact me by opening an issue with this information so I can try to fix this for all users.