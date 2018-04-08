# Live Streaming with `ffserver` and `ffmpeg`

## Streaming webm to a web browser

Using a Microsoft LifeCam 5000, the maximum resolution and framerate my intel Core i5-3230M supports with ffmpeg encoding is 10fps at a resolution of 640x360.

Here is the `ffserver` configuration:

```
<Stream feed1.webm>
Feed feed1.ffm
Format webm
NoAudio
VideoCodec libvpx
VideoSize 640x360
VideoFrameRate 10
AVOptionVideo flags +global_header
AVOptionVideo cpu-used 0
AVOptionVideo qmin 10
AVOptionVideo qmax 42
AVOptionVideo quality good
AVOptionAudio flags +global_header
PreRoll 15
StartSendOnKey
VideoBitRate 400
</Stream>
```

Here is the ffmpeg command line:

```
ffmpeg -i /dev/video0 -video_size 640x360 http://localhost:8090/feed1.ffm
```