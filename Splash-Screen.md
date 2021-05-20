## Image Splashscreen is not showing
It can be caused by powershell not being correctly set in the `PATH` enviroment variable.
To verify this, run the following in a powershell window:
```powershell
(($env:path).split(';')) -contains "C:\Windows\System32\WindowsPowerShell\v1.0\"
```

If the result is `False`, use the following command to add powershell to the `PATH` enviroment variable and fix the issue. Powershell needs to be running with administrator:
```powershell
[System.Environment]::SetEnvironmentVariable("Path", "C:\Windows\System32\WindowsPowerShell\v1.0\;" + [Environment]::GetEnvironmentVariable('Path', [EnvironmentVariableTarget]::Machine), [System.EnvironmentVariableTarget]::Machine)
```

Afterwards, restart Playnite to make changes take effect.

## Videos are not playing
First verify that Windows Media Player is installed in your system. If it's not installed you can install it from [here.](https://support.microsoft.com/en-us/windows/get-windows-media-player-81718e0d-cfce-25b1-aee3-94596b658287)

If you have verified that it is installed and videos are not playing, your video may be unsupported and needs to be converted. Proceed to the next section.

## How to convert videos to a compatible format

Videos with the following specifications are confirmed to work:
```
codec_name : h264
pix_fmt    : yuv420
```
If your video doesn't meet those specifications then it's not guaranteed that the video will be supported.

You can convert the video to guarantee that the video will be supported. The ffmpeg.exe executable is needed for this. It can be downloaded from: https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z

Run the following in a powershell window, replacing the specific paths with your own:

```powershell
# Replace with your information
$ffmpegPath = "C:\Path\To\ffmpeg.exe"
$videoSourcePath = "C:\Path\To\sourceVideo.ext"
$videoDestinationPath = "C:\Path\To\DestinationVideo.mp4"

# Process Video
$arguments = @("-y", "-i", "`"$videoSourcePath`"", "-c:v", "libx264", "-c:a", "mp3", "-vf", "scale=trunc(iw/2)*2:trunc(ih/2)*2", "-pix_fmt", "yuv420p", "-f", "mp4", "`"$videoDestinationPath`"")
Start-Process -FilePath $ffmpegPath -ArgumentList $arguments
```

## How to know the specifications of your video file

The ffprobe.exe executable is needed for this. It can be downloaded from: https://www.gyan.dev/ffmpeg/builds/ffmpeg-release-essentials.7z

Run the following in a powershell window, replacing the specific paths with your own:

```powershell
# Replace with your information
$ffprobePath = "C:\Path\To\ffprobe.exe"
$videoSourcePath = "C:\Path\To\sourceVideo.ext"

# Process Video
$arguments = @("-v", "error", "-select_streams", "v:0", "-show_entries", "stream=width,height, codec_name, pix_fmt, duration", "-of", "json", "`"$videoSourcePath`"")
(& $ffProbePath $arguments | ConvertFrom-Json).streams
```
