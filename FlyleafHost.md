**FlyleafHost** has been designed to host a DPI aware D3D rendering surface for Flyleaf Player within a WinForms or WPF application with an optional transparent overlay.

A D3D rendering surface requires a separate handle which cannot be used in parallel with user's controls / drawing. In Winforms every Control has a different handle which make it easier to incorporate with the rest controls. Contrary, in WPF the Controls does not have handles (only the windows) and a custom implementation with a follower Window to a hosted control is required. As the user cannot use the same surface to draw other controls an additional (owned by surface) overlay is required to accomplish this. Both the surface and overlay are transparent, borderless and non-styled windows and custom resize, move, minimize, maximize, close implementations should be in place.

Currently supported features by FlyleafHost (incorporate with Player / Renderer) :-

<i><b>

* Attach / Detach
* Drag Move (Self / Owner)
* Drag & Drop Swap
* Drag & Drop Open
* Full / Normal Screen
* Idle Mode
* Key Bindings
* Pan Move
* Pan Zoom
* Pan Rotation
* Resize (+Keep Ratio)

</i></b>

All the features can be assigned on surface, overlay or both windows. In addition to the mouse bindings, Player already supports key bindings with the embedded functions or you can assign your own custom actions.

<i>NOTE: FlyeafHost is included in the main FlyleafLib package and no additional packages are required.</i>

[WPF](https://github.com/SuRGeoNix/Flyleaf/blob/master/FlyleafLib/Controls/WPF/FlyleafHost.cs)
---

For all the below examples you will need to add this namespace to your xaml:-
* *xmlns:fl="clr-namespace:FlyleafLib.Controls.WPF;assembly=FlyleafLib"*

<sub>For more examples check WpfFlyleafHost project under Tests in the solution.</sub>

1) **Hosted with direct Content**

```xml
<fl:FlyleafHost Width="200" Height="120" Player="{Binding Player}">

    <fl:FlyleafHost.DetachedContent>
    
        <!-- Detached Content Here -->
        <Viewbox>
            <TextBlock Text="Hello Flyleaf Host!" Foreground="DarkRed"/>
        </Viewbox>
        
    </fl:FlyleafHost.DetachedContent>
    
    <!-- Overlay Content Here -->
    <Viewbox>
        <TextBlock Text="Hello Flyleaf Overlay!" Foreground="DarkRed"/>
    </Viewbox>

</fl:FlyleafHost>
```

2) **Hosted with Style Template (possible binding failures until transfer to overlay)**

```xml
<Grid>
    <Grid.Resources>
        <ResourceDictionary>
            <Style TargetType="{x:Type fl:FlyleafHost}" BasedOn="{StaticResource {x:Type fl:FlyleafHost}}">
                <Setter Property="Width" Value="200"/>
                <Setter Property="Height" Value="120"/>
                <Setter Property="AttachedDragMove" Value="Surface"/>
                <Setter Property="Template">
                    <Setter.Value>
                        <ControlTemplate TargetType="{x:Type fl:FlyleafHost}">
                            <Grid>
                                
                                <!-- Detached Content Here -->
                                <Viewbox>
                                    <TextBlock Text="Hello Flyleaf Host!" Foreground="DarkRed"/>
                                </Viewbox>
                                
                                <Grid x:Name="PART_OverlayContent">
                                    <!--Required Grid Here-->
                                    <Grid>
                                        <!-- Overlay Content Here -->
                                        <Viewbox>
                                            <TextBlock Text="Hello Flyleaf Overlay!" Foreground="DarkRed"/>
                                        </Viewbox>
                                    </Grid>
                                </Grid>
                                
                            </Grid>
                        </ControlTemplate>
                    </Setter.Value>
                </Setter>
            </Style>
        </ResourceDictionary>
    </Grid.Resources>

    <fl:FlyleafHost Player="{Binding Player}"/>
</Grid>
```

3) **Hosted with Style Content (x:Shared="False" when used for multiple hosts, has design mode issues)**

```xml
<Grid>
    <Grid.Resources>
        <ResourceDictionary>
            <Style TargetType="{x:Type fl:FlyleafHost}" BasedOn="{StaticResource {x:Type fl:FlyleafHost}}" x:Shared="False">
                <Setter Property="Width" Value="200"/>
                <Setter Property="Height" Value="120"/>
                <Setter Property="AttachedDragMove" Value="Surface"/>
                
                <Setter Property="Content">
                    <Setter.Value>
                        <Grid>
                            <!-- Overlay Content Here -->
                            <Viewbox>
                                <TextBlock Text="Hello Flyleaf Overlay!" Foreground="DarkRed"/>
                            </Viewbox>
                        </Grid>
                    </Setter.Value>
                </Setter>
                
                <!--Must be after Content-->
                <Setter Property="DetachedContent">
                    <Setter.Value>
                        <Grid>
                            <!-- Detached Content Here -->
                            <Viewbox>
                                <TextBlock Text="Hello Flyleaf Host!" Foreground="DarkRed"/>
                            </Viewbox>
                        </Grid>
                    </Setter.Value>
                </Setter>
            </Style>
        </ResourceDictionary>
    </Grid.Resources>

    <fl:FlyleafHost Player="{Binding Player}"/>
</Grid>
```

4) **Hosted with Custom Overlay Window (will not work in design mode)**

```xml
<Window ...
    >
    
<Window.Resources>
    <<!--Creating a new Instace of OverlayWindow-->
    <local:OverlayWindow x:Key="OverlayWindow"/>
</Window.Resources>


<Grid>
    <!--Providing the Overlay Window to FlyleafHost-->
    <fl:FlyleafHost Player="{Binding Player}" Overlay="{StaticResource OverlayWindow}"/>
</Grid>
```

5) **Stand Alone Overlay Window**

```csharp
// Ensure Engine.Start() at App.OnStartup()
using FlyleafLib.Controls.WPF;
using FlyleafLib.MediaPlayer;

public partial class MainWindow : Window
{
    // Creates the Surface and assign this Window as the Overlay
    public FlyleafHost FlyleafHost { get; set; } = new FlyleafHost();
    
    // We pass a new Player to FlyleafHost
    public Player Player { get; set; } = new Player();

    public MainWindow()
    {
        FlyleafHost = new FlyleafHost(this)
        {
            KeyBindings = AvailableWindows.Both,
            DetachedResize = AvailableWindows.Both,
            IsAttached = false,

            Player = Player
        };

        InitializeComponent();

        DataContext = this;
    }
}
```


[WinForms](https://github.com/SuRGeoNix/Flyleaf/blob/master/FlyleafLib/Controls/WinForms/FlyleafHost.cs)
---

You just need to add FlyleafHost Control from your toolbox and after creating your own FlyleafLib.MediaPlayer.Player you will need to pass the Control to it.

```csharp
Player player = new Player();
flyleafControl1.Player = Player;
```

Currently, not all functionality is supported (such as Overlay/Detached/Resize etc.) for WinForms but it will be added in the future.