Visual Studio (2019+ recommended) and .NET 5/6 recommended instead of .NET Framework 4. To use the FlyleafLib solution [.NET 6 SDK](https://dotnet.microsoft.com/download/dotnet/6.0) is required.

If you are going to use .NET 5/6, make sure that your target framework is **net5.0-windows** (change your .csproj file if required)

```
<TargetFramework>net5.0-windows</TargetFramework>
```

## Working with Samples (Build / Debug)

For the solution make sure that the NuGet dependencies / packages have been restored successfully. (**Right click on the solution -> Restore NuGet Packages** if required)

**Right click -> Set as Start up Project** either WinForms or WPF Samples.

## Creating your own Project (FlyleafLib Package)

You will need to already have FFmpeg **shared .dll** libraries (it is highly recommended to use repository's as they are (avformat-58.dll) patched and compiled (x64) with [FFmpeg-Builds docker](https://github.com/BtbN/FFmpeg-Builds) for a critical [HLS issue](https://patchwork.ffmpeg.org/project/ffmpeg/list/?series=1018)).
Latest patched compiled libraries (including ffmpeg 4 and ffmpeg 5) can be found [here](https://github.com/SuRGeoNix/Flyleaf/releases/tag/v3.5.2)

Make sure that your application's target platform matches with the ffmpeg libraries (x64 is recommended). If you plan to use ffmpeg 5 you will need to use FFmpeg.AutoGen v5 (update from library's version v4)

Register FFmpeg libraries during the Engine's initialization, eg:-

```csharp
Engine.Start(new EngineConfig()
{
	UIRefresh           = true,  // Required for Activity,BufferedDuration,Stats in combination with Config.Player.Stats = true
	UIRefreshInterval   = 250;   // How often to update the UI
	UICurTimePerSecond  = false, // Whether to update CurTime only when it's second changed or by UIRefreshInterval
	HighPerformaceTimers= false, // Forces TimeBeginPeriod(1) always active

	//LogOutput         = ":debug",
	//LogOutput         = ":console",
	LogOutput           = "C:\\logs\\file.log",
	
	LogLevel            = LogLevel.Debug,
	FFmpegLogLevel      = FFmpegLogLevel.Warning,
	
	PluginsPath         = "C:\\SomePath\\Plugins",
	FFmpegPath          = "C:\\SomePath\\FFmpeg",
	FFmpegDevices       = false, // Prevents loading avdevice/avfilter dll files. Enable it only if you plan to use dshow/gdigrab etc.
});
```

If you are going to use it as AudioOnly player, Downloader/Remuxer or for exporting frames you should be ready to go (rendering control is not required).

### Rendering Control Initialization

For WinForms you just need to add Flyleaf Control from your toolbox and after creating your own FlyleafLib.MediaPlayer.Player you will need to pass the Control to it.

```csharp
Player player = new Player();
player.Control = flyleafControl1;
```

For WPF you will need to add the VideoView ContentControl which hosts the WinForms Flyleaf Control and creates a follower foreground window to achieve real transparency.

You will need to add the following namespace to your Window

```csharp
xmlns:fl="clr-namespace:FlyleafLib.Controls.WPF;assembly=FlyleafLib
```

The following to add the VideoView ContentControl and bind to it your FlyleafLib.MediaPlayer.Player.

```csharp
<fl:VideoView Player="{Binding YourPlayer}">
    <!-- <Foregound window contents / design here/> -->
</fl:VideoView>
```
