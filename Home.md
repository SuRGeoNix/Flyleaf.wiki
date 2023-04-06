# Welcome to Flyleaf Wiki !

<br/>

* [Development Requirements](#Development-Requirements)
* [Quick Player Setup (WinUI 3)](#quick-player-setup-winui-3)
* [Quick Player Setup (WPF)](#quick-player-setup-wpf)
* [Quick Player Setup (WinForms)](#quick-player-setup-winforms)

<br/>

## Development Requirements

Flyleaf's solution is developed on **Visual Studio 2022** with **.NET 7** and it supports / requires **.NET 4.72/6/7 SDKs**.

Flyleaf's main NuGet package is [FlyleafLib](https://www.nuget.org/packages/FlyleafLib). For WinUI you will need [FlyleafLib.Controls.WinUI](https://www.nuget.org/packages/FlyleafLib.Controls.WinUI) NuGet package. If you use WPF you might want to have look on [FlyleafME](https://www.nuget.org/packages/FlyleafLib.Controls.WPF), an existing media element control based on FlyleafLib which can be customized to your needs and save you from coding a control from scratch.

For .NET 5+ you will need to ensure that your projects is targeting windows desktop frameworks, e.g. :-

```xml
<TargetFramework>net7.0-windows</TargetFramework>
```

Video Acceleration, Decoding & Rendering is based on Direct3D 11 through [Vortice](https://github.com/amerkoleci/Vortice.Windows) bindings and even if it supports older Direct3D features, it might not properly work on old systems. For Windows 7, you might require to install the [KB36805](https://www.microsoft.com/en-us/download/details.aspx?id=36805) windows update and ensure you have the latest GPU drivers as well.

Flyleaf is based on [FFmpeg](http://ffmpeg.org) media framework for demuxing and decoding through [FFmpeg.AutoGen](https://github.com/Ruslan-B/FFmpeg.AutoGen) **v4** bindings so you will need to make sure that you properly link FFmpeg's shared libraries through the Flyleaf's Engine configuration.

Even if FlyleafLib uses FFmpeg.Autogen v5 package, it supports and you could upgrade your application to use **v6** and link FFmpeg's v6 shared libraries respectively.

**NOTE 1:** FFmpeg libraries platform **(x86/x64)** must match with your applications platform<br/>
**NOTE 2:** Don't update FlyleafLib's FFmpeg.Autogen package to v6 directly it will not work<br/>
**NOTE 3:** It is highly recommended to use Flyeaf's FFmpeg shared libraries as they are (avformat-5X.dll) patched and compiled (x64) with [FFmpeg-Builds docker](https://github.com/BtbN/FFmpeg-Builds) for a critical [HLS issue](https://patchwork.ffmpeg.org/project/ffmpeg/list/?series=1018)).

<br/>

## Quick Player Setup (WinUI 3)

* *Install-Package FlyleafLib.Controls.WinUI*

1) **App.xaml.cs**

```csharp
using FlyleafLib;
using Microsoft.UI.Xaml;

namespace FlyleafSample;

public partial class App : Application
{
    public App()
    {
        InitializeComponent();

        Engine.Start(new EngineConfig()
        {
            FFmpegPath          = @"C:\Flyleaf\FFmpeg",
            FFmpegDevices       = false,    // Prevents loading avdevice/avfilter dll files. Enable it only if you plan to use dshow/gdigrab etc.

            #if RELEASE
            FFmpegLogLevel      = FFmpegLogLevel.Quiet,
            LogLevel            = LogLevel.Quiet,

            #else
            FFmpegLogLevel      = FFmpegLogLevel.Warning,
            LogLevel            = LogLevel.Debug,
            LogOutput           = ":debug",
            //LogOutput         = ":console",
            //LogOutput         = @"C:\Flyleaf\Logs\flyleaf.log",                
            #endif

            //PluginsPath       = @"C:\Flyleaf\Plugins",

            UIRefresh           = false,    // Required for Activity, BufferedDuration, Stats in combination with Config.Player.Stats = true
            UIRefreshInterval   = 250,      // How often (in ms) to notify the UI
            UICurTimePerSecond  = true,     // Whether to notify UI for CurTime only when it's second changed or by UIRefreshInterval
        });
    }
    protected override void OnLaunched(LaunchActivatedEventArgs args)
    {
        m_window = new MainWindow();
        m_window.Activate();
    }

    private Window m_window;
}
```

2) **MainWindow.xaml.cs**


```csharp
using FlyleafLib;
using FlyleafLib.MediaPlayer;
using Microsoft.UI.Xaml;
using System.Threading.Tasks;
using System.Threading;

namespace FlyleafSample;

public sealed partial class MainWindow : Window
{
    public Player Player { get; set; }
    public Config Config { get; set; }

    public MainWindow()
    {
        Config = new Config();
        Config.Video.BackgroundColor = System.Windows.Media.Colors.DarkGray;

        Player = new Player(Config);

        InitializeComponent();
        rootGrid.DataContext = this;

        // Keyboard focus fix
        FSC.FullScreenEnter += (o, e) => flyleafHost.KFC.Focus(FocusState.Keyboard);
        FSC.FullScreenExit += (o, e) => Task.Run(() => 
            { Thread.Sleep(10); Utils.UIInvoke(() => flyleafHost.KFC.Focus(FocusState.Keyboard)); });
    }
}
```

3) **MainWindow.xaml**

```xml
<Window
    x:Class="FlyleafSample.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:FlyleafSample"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:fl="using:FlyleafLib.Controls.WinUI"
    mc:Ignorable="d">

    <Grid x:Name="rootGrid">
        <fl:FullScreenContainer x:Name="FSC">
            <fl:FlyleafHost x:Name="flyleafHost" Player="{Binding Player}">
                <TextBlock Text="Hello Flyleaf!" Foreground="DarkOrange" HorizontalAlignment="Center" VerticalAlignment="Center" FontSize="50"/>
            </fl:FlyleafHost>
        </fl:FullScreenContainer>
    </Grid>
</Window>

```

## Quick Player Setup (WPF)

* *Install-Package FlyleafLib*

1) **App.xaml.cs**

```csharp
using FlyleafLib;
using System.Windows;

namespace FlyleafSample
{
    public partial class App : Application
    {
        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);

            Engine.Start(new EngineConfig()
            {
                FFmpegPath          = @"C:\Flyleaf\FFmpeg",
                FFmpegDevices       = false,    // Prevents loading avdevice/avfilter dll files. Enable it only if you plan to use dshow/gdigrab etc.

                #if RELEASE
                FFmpegLogLevel      = FFmpegLogLevel.Quiet,
                LogLevel            = LogLevel.Quiet,

                #else
                FFmpegLogLevel      = FFmpegLogLevel.Warning,
                LogLevel            = LogLevel.Debug,
                LogOutput           = ":debug",
                //LogOutput         = ":console",
                //LogOutput         = @"C:\Flyleaf\Logs\flyleaf.log",                
                #endif

                //PluginsPath       = @"C:\Flyleaf\Plugins",

                UIRefresh           = false,    // Required for Activity, BufferedDuration, Stats in combination with Config.Player.Stats = true
                UIRefreshInterval   = 250,      // How often (in ms) to notify the UI
                UICurTimePerSecond  = true,     // Whether to notify UI for CurTime only when it's second changed or by UIRefreshInterval
            });
        }
    }
}
```

2) **MainWindow.xaml.cs**

```csharp
using System.Windows;
using System.Windows.Media;

using FlyleafLib;
using FlyleafLib.MediaPlayer;

namespace FlyleafSample
{
    public partial class MainWindow : Window
    {
        public Player Player { get; set; }
        public Config Config { get; set; }

        public MainWindow()
        {
            Config = new Config();
            Config.Video.BackgroundColor = Colors.DarkGray;

            Player = new Player(Config);

            InitializeComponent();
            
            DataContext = this;
        }
    }
}

```

3) **MainWindow.xaml**

```xml
<Window x:Class="FlyleafSample.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:FlyleafSample"
        xmlns:fl="clr-namespace:FlyleafLib.Controls.WPF;assembly=FlyleafLib"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
    <Grid>
        <fl:FlyleafHost Player="{Binding Player}" AttachedDragMove="Both" KeyBindings="Both">
            <Viewbox>
                <TextBlock Text="Hello Flyleaf Overlay!" Foreground="DarkOrange"/>
            </Viewbox>
        </fl:FlyleafHost>
    </Grid>
</Window>
```

<br/>

## Quick Player Setup (WinForms)

* *Install-Package FlyleafLib*
* *Add FlyleafHost from your toolbox to the Form*

1) **Program.cs**

```csharp
using FlyleafLib;

namespace FlyleafSample
{
    internal static class Program
    {
        [STAThread]
        static void Main()
        {
            Engine.Start(new EngineConfig()
            {
                FFmpegPath          = @"C:\Flyleaf\FFmpeg",
                FFmpegDevices       = false,    // Prevents loading avdevice/avfilter dll files. Enable it only if you plan to use dshow/gdigrab etc.

                #if RELEASE
                FFmpegLogLevel      = FFmpegLogLevel.Quiet,
                LogLevel            = LogLevel.Quiet,

                #else
                FFmpegLogLevel      = FFmpegLogLevel.Warning,
                LogLevel            = LogLevel.Debug,
                LogOutput           = ":debug",
                //LogOutput         = ":console",
                //LogOutput         = @"C:\Flyleaf\Logs\flyleaf.log",                
                #endif

                //PluginsPath       = @"C:\Flyleaf\Plugins",

                UIRefresh           = false,    // Required for Activity, BufferedDuration, Stats in combination with Config.Player.Stats = true
                UIRefreshInterval   = 250,      // How often (in ms) to notify the UI
                UICurTimePerSecond  = true,     // Whether to notify UI for CurTime only when it's second changed or by UIRefreshInterval
            });

            ApplicationConfiguration.Initialize();
            Application.Run(new Form1());
        }
    }
}
```

2) **Form1.cs**

```csharp
using FlyleafLib;
using FlyleafLib.MediaPlayer;

namespace FlyleafSample
{
    public partial class Form1 : Form
    {
        public Player Player { get; set; }
        public Config Config { get; set; }

        public Form1()
        {
            Config = new Config();
            Config.Video.BackgroundColor = System.Windows.Media.Colors.DarkGray;

            Player = new Player(Config);

            InitializeComponent();

            // flyleafHost1 has been added from toolbox
            flyleafHost1.Player = Player;
        }
    }
}
```