Visual Studio (2019+ recommended) and .NET 5 recommended instead of .NET Framework 4. To use the FlyleafLib solution [.NET 5 SDK](https://dotnet.microsoft.com/download/dotnet/5.0) is required.

If you are going to use .NET 5, make sure that your target framework is **net5.0-windows** (change your .csproj file if required)

```
<TargetFramework>net5.0-windows</TargetFramework>
```

## Working with Samples (Build / Debug)

For the solution make sure that the NuGet dependencies / packages have been restored successfully. (**Right click on the solution -> Restore NuGet Packages** if required)

**Right click -> Set as Start up Project** either WinForms or WPF Samples.
For WPF edit App.xaml and change the StartupUri to the Sample that you want to run.
For WinForms change the Program.cs and uncomment the sample.

(Get rid of BitSwarmLib's NullReference exceptions by adding an exclude rule for the module)

## Creating your own Project (FlyleafLib Package)

You will need to already have FFmpeg **shared .dll** libraries (it is highly recommended to use repository's as they are (avformat-58.dll) patched and compiled (x64) with [FFmpeg-Builds docker](https://github.com/BtbN/FFmpeg-Builds) for a critical [HLS issue](https://patchwork.ffmpeg.org/project/ffmpeg/list/?series=1018)).

Make sure that your application's target platform matches with the ffmpeg libraries (x64 is recommended).

Register FFmpeg libraries with **Master.RegisterFFmpeg**(*ffmpeg_path*)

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

**NOTE:** Before you use any Player's main actions (e.g. Open/Play/Seek) you will need to ensure that the Control's handle has been created.


### Rendering Control Disposal

For WinForms you need to manual dispose the Player with Player.Dispose(). Currently it doesn't dispose the Control but it shouldn't be required. No need to invoke UI thread.

For WPF if you are closing the VideoView ContentControl's window it should be disposed by itself. If that causes any issues you can set Master.PreventAutoDispose=true and dispose it manually with Player.Dispose(). If you are disposing manually you will need to do it from a UI thread as it will dispose the UI windows and controls as well. Currently, VideoView cannot be re-used or transfer Players/Controls with other VideoView.
