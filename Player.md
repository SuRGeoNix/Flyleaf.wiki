# Open

## Workflow

Preparing the Player. You select the purpose / usage of the Player with Config.Player.Usage (AVS/Audio/VideoLowLatency) you choose the Min/Max Buffer Duration with Config.Player.MinBufferDuration and Config.Demuxer.BufferDuration. For more options available check [Config.cs](https://github.com/SuRGeoNix/Flyleaf/blob/master/FlyleafLib/Config.cs), [FFmpeg Formats](https://ffmpeg.org/ffmpeg-formats.html) and [FFmpeg Protocols](https://ffmpeg.org/ffmpeg-protocols.html)

1. You call Player.Open() or Player.OpenAsync() and provide a **Url** (string) or a **Custom IO Stream** (System.IO.Stream)
2. **Plugins** will process your input and they will provide you their own **AudioInputs / VideoInputs / SubtitlesInputs**
3. If you set **defaultInput=false** you will have to choose one from the plugins available (Player.Audio/Video/Subtitles.Inputs) otherwise Plugins will choose for you
4. If you set **defaultVideo=false** you will have to choose one from the streams available (Player.Video.Streams) otherwise the Plugins will choose for you (currently **based on the max resolution** of your connected monitors)
5. if you set **defaultAudio=false** you will have to choose one from the streams available (Player.Audio.Streams) otherwise the Plugins will choose for you (currently **based on Config.Audio.Languages** by priority and **based on program** that the selected video is to avoid extra bandwidth in case of network stream)
6. If you set **defaultSubtitles=false** you will have to choose one from the streams available (Player.Subtitles.Streams) otherwise the Plugins might search online (Config.Subtitles.UseOnlineDatabases) / choose for you (currently **based on Config.Subtitles.Languages** by priority and **based on program** that the selected video is to avoid extra bandwidth in case of network stream)
7. Finally, you will get Event notifications from **OpenCompleted** for your provided input, **OpenInputCompleted** for each input from Audio/Video/Subtitles that might opened and **OpenStreamCompleted** for each stream from Audio/Video/Subtitles that might opened on both fail or success

### Example 1 - Simple (url)

1. You call Player.OpenAsync(*video_file_path*) with all the defaults
2. Plugins will provide only one VideoInput with the provided *video_file_path*
3. Player will Open the VideoInput
4. Player will Open the default AudioStream/VideoStream/SubtitlesStream (you will be notified from OpenStreamCompleted for each one that actually opened)
5. You will be notified by the OpenCompleted(o,e) event for e.Success and e.Type = MediaType.Video and you can start Playing your video

### Example 2 - Complex (Plugins: youtube-dl / bitswarm)

1. You call Player.OpenAsync(*youtube_url*) with no defaults
2. You will be notified by the OpenCompleted(o,e) event for e.Success and e.Type = MediaType.Video but you can't play yet
3. You select from Player.Video.Inputs one from the available inputs and you Player.OpenAsync(*selected_video_input*)
4. You will be notified by the OpenInputCompleted(o,e) event for e.Success and e.Type == MediaType.Video but you still can't play
5. You select from Player.Video.Streams on from the available streams and you Player.OpenAsync(*selected_video_stream*)
6. You will be notified by the OpenStreamCompleted(o,e) event for e.Success and e.Type == MediaType.Video</br>
(Note: VideoInput could provide you Audio/Subtitles streams already)
7. You follow the steps 3 to 6 for Audio and Subtitles if required
8. When you have selected all the required Inputs/Streams you will be able to start playing

A similar example could be with torrent streaming (BitSwarm) plugin while you open a Season torrent with multiple video files. It could choose for you (as it does by default the first from the sorted list) or you could have your own way to choose (so you open with defaultInput=false)

## Switch Inputs / Streams

Switching between inputs or streams does not require to Pause the Player. It can happened while IsPlaying. When switching has completed, it will resync the inputs / streams and you will be notified with the changes by the Open*Completed events with e.Old(Input/Stream) and the e.(Input/Stream)

If you switching video streams it is recommended to use the defaultAudio=true to allow it to follow the new VideoStream in case of network streams to avoid additional bandwidth (AudioStream might enables also another VideoStream and you get the bandwidth of 2 videos)

If you Open multiple streams during initial Open (e.g. for Audio/Video/Subtitles streams) at once, disable the resync to avoid multiple seeks and set it only at the last one.

## Open vs OpenAsync

Open will block when OpenAsync won't. Events will be fired in any case but when you call blocking Open you can get the open results (args) directly. Useful when you want to run a complex open workflow as above to do all the steps in a single thread. From the other hand, OpenAsync calls with defaults have the advantage of thread-safe and fast aborts embedded functionality.

# Mouse & Key Bindings

## Playback

| <div style="width:200px">Action</div>| <div style="width:200px">Keys</div>|
| :-------------:               |:-------------:|
| Open                          | O or Mouse Drag & Drop |
| Copy / Paste Url              | Ctrl + C / Ctrl + V |
| Toggle Play / Pause           | P or Space |
| Seek Backward / Forward       | Left / Right Arrows |
| Seek Backward 2 / Forward 2   | Ctrl + Left / Right Arrows |
| Slow / Fast / Reset Speed     | - / + / 0|
| Flush Cache / Buffer          | Ctrl + X |
| Toggle Seek Accurate          | Ctrl + S |
| Toggle Reverse Playback       | Backspace |
| Toggle / Exit Fullscreen      | Double Click or F / Escape |


## Audio

| <div style="width:200px">Action</div>| <div style="width:200px">Keys</div>|
| :-------------:               |:-------------:|
| Toggle On / Off               | Shift + A |
| Decrease / Increase Delay     | [ / ] |
| Decrease / Increase Delay 2   | Ctrl + [ / ] |
| Mute / Unmute                 | M |
| Volump Up / Down              | Up / Down Arrows |


## Subtitles

| <div style="width:200px">Action</div>| <div style="width:200px">Keys</div>|
| :-------------:               |:-------------:|
| Toggle On / Off               | Shift + S |
| Decrease / Increase Delay     | ; / ' |
| Decrease / Increase Delay 2   | Ctrl + ; / ' |
| Font Size (WPF Control)                    | Alt + Left / Right Arrows |
| Height Location  (WPF Control)             | Alt + Up / Down Arrows |



## Video

| <div style="width:200px">Action</div>| <div style="width:200px">Keys</div>|
| :-------------:               |:-------------:|
| Toggle On / Off               | Shift + V |
| Toggle Seek Accurate          | Ctrl + S |
| Toggle Video Acceleration     | Ctrl + H |
| Toggle Recording              | Ctrl + R |
| Toggle Fill / Keep Ratio      | R |
| Take Snapshot                 | Ctrl + T |
| Prev / Next Frame             | Shift + Left / Right Arrows |
| Pan Movement                  | Ctrl + Mouse Drag |
| Pan Zoom In / Out             | Ctrl + + / Ctrl + - </br> or <br> Ctrl + Mouse Wheel |
| Pan Reset (Location/Zoom)     | 0 |

# Audio / Subtitles Delay

# Enable / Disable Streams

# Seek

# Pause / Play

# Stop / Dispose

# Playback Speed

# Record

# Take Snapshot

# Zoom