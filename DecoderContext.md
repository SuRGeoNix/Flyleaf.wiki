<div style="text-align:center"><img src="Images/DecoderContext.png" /></div>

The purpose of DecoderContext is to support plugins and include all the required demuxers, decoders, remuxers and handle the low level configuration and synchronization of them.
All the higher level media contexts (such as Player, Downloader, Extractor) should be based on this and only use direct instances of remuxers, demuxers and decoders only if really required.
Use default enableDecoding if you are planning to use decoders and want the demuxers to split the packages to audio, video and subtitles.

It exposes the following main classes:-

* `Video Demuxer` Main demuxer which can demux all media (audio, video, subtitles)
* `Audio Demuxer` When main demuxer is in use (e.g. for video) it is required to use an external demuxer to handle the audio
* `Subtitles Demuxer` When the main demuxer is in use it is required to use an external demuxer to handle the subtitles

* `Video Stream` The currently main enabled video stream from the video demuxer 
* `Audio Stream` The currently main enabled audio stream from the audio or video demuxer
* `Subtitles Stream` The currently main enabled subtitles stream from the subtitles or video demuxer

* `Video Decoder` Decodes packets of a video stream from the video demuxer 
* `Audio Decoder` Decodes packets of an audio stream from the audio or video demuxer
* `Subtitles Decoder` Decodes packets of an subtitles stream from the subtitles or video demuxer