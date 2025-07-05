## Setup

**Please be aware that for the videos to display you need to use a Custom Theme that has added support for the extension.**

**You also need to install the [Extra Metadata Fullscreen Mode Helper](https://playnite.link/addons.html#Extra_Metadata_tools_2e0349ed-6da2-4095-9457-4c9fb544551e) extension if you want to use the extension on  Fullscreen Mode**

To start downloading videos you'll need to configure a few things first

![](https://i.imgur.com/N9uR7pV.png)

1. On Playnite Desktop Mode, go to the extension settings page. It is located in MainMenu -> Add-ons... -> Extensions settings -> Generic -> Extra Metadata Loader
2. Download the required files by clicking the buttons in the screenshot. The numbers indicate which button you have to click to download the file that contains the required file.
2. Extract the files in any location
3. Click the "Browse..." buttons of each of the required files and select the file it asks you

4*. The YouTube cookies file is not needed but it's highly recommended to configure it because it allows you to download videos that have an age restriction on YouTube. Tutorial of how to obtain the file is described here: https://github.com/ytdl-org/youtube-dl/blob/master/README.md#how-do-i-pass-cookies-to-youtube-dl

## How to download videos

1. First make sure that you have followed the steps in the [Setup section](#Setup)
2. On Playnite desktop mode, select the games you want to download videos for via standard ways (Single right click, Ctrl+Click, Ctrl+A, Shift+Click), right click and select the following menu item.

![](https://i.imgur.com/n4guFB6.png)

3. Follow the instructions and wait for the videos to download

## Streaming videos

The extension supports streaming videos on demand directly from Steam without needing to download them. For this, this option needs to be enabled (Option is enabled by default).

🚧**Be aware that some Fullscreen Mode themes don't use the Extra Metadata Loader extension to play videos so this feature will not be available for those themes.**

![](https://i.imgur.com/Htnr2Cu.png)

# Troubleshooting

## Videos are not playing

For troubleshooting purposes, please first install and enable a theme that myself (darklinkpower) develop, like [Harmony, Helium, Mythic or Stardust](https://github.com/darklinkpower/PlayniteExtensionsCollection#themes). This is because there are themes that don't use the extension video player and could be the cause of the issue

If you are seeing only the video player buttons like in the following screenshots, then there is an issue in your PC with the Windows Media Player.

![](https://i.imgur.com/akMkLuG.png)

### Verifying that `Windows Media Player` is installed and enabled

1. Hit the Windows Key on your keyboard and type: `appwiz.cpl`. Then click the app result from the top.

![](https://i.imgur.com/o9AG6X4.png)

2. Next, click the “Turn Windows features on or off” link on the left side

![](https://i.imgur.com/hKGFxgz.png)

3. In the following window, scroll down and verify that "Media Features" and "Windows Media Player" boxes **are checked**. If they aren't, check them, click "OK" to save and restart your PC.

![](https://i.imgur.com/sq2arpd.png)

4. If the issue was not that Windows Media Player was disabled or the boxes are missing, it could be that it's uninstalled from your PC, in which case you can install it from [here.](https://support.microsoft.com/en-us/windows/get-windows-media-player-81718e0d-cfce-25b1-aee3-94596b658287)

### Incompatibility with K-Lite Codec Pack

An [user has reported](https://www.reddit.com/r/playnite/comments/1kz45q7/help_needed_extra_metadata_loader_not_loading/mvdi9or/) that they were able to fix the issue by disabling Media Foundation for mp4 files using Codec Tweak Tool that comes with [K-Lite Codec Pack](https://codecguide.com/download_kl.htm). Only 32 bits settings should affect video Playback in the extension but if it doesn't work, try also with 64 bits.

![](https://i.imgur.com/CuztTj6.png)