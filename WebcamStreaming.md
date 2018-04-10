# Live Streaming with `ffmpeg`

## Stream to a web browser using HLS.

* Source is a Microsoft LifeCam 5000 v4l2 device at `/dev/video0`
* View supported formats/resolutions with `ffmpeg -f v4l2 -list_formats all -i /dev/video0`
* Resolution is 1280 x 720.
* Frame rate is 10fps.
* CPU has Intel HD Graphics 4000, which supports hardware h264 encoding via vaapi.
  * Encoding is done with very little CPU usage

```
ffmpeg -vaapi_device /dev/dri/renderD128 -i /dev/video0 -vf 'format=yuyv422,hwupload' -codec:v h264_vaapi -qp 18 -f hls -hls_flags delete_segments /var/www/html/stream0.m3u8
```

To automatically stream in the background, configure a systemd service.

```systemd
[Unit]
Description=ffmpeg streaming
After=network.target

[Service]
ExecStart=/usr/bin/ffmpeg -vaapi_device /dev/dri/renderD128 -i /dev/video0 -vf 'format=yuyv422,hwupload' -codec:v h264_vaapi -qp 18 -f hls -hls_flags delete_segments /var/www/html/video/stream0.m3u8
Type=simple
User=user
Group=group
Restart=always

[Install]
WantedBy=multi-user.target
```

Streaming HLS requires the use of some external Javascript libraries since native support does not exist in desktop Chrome and other browsers. Here is an example HTML page utilizing the `video.js` javascript library with the `videojs-contrib-hls` plugin to play HLS content in all browsers.

```html
<head>
  <link href="http://vjs.zencdn.net/6.6.3/video-js.css" rel="stylesheet">
</head>

<body>
  <video id="stream0" class="video-js" controls autoplay preload="auto" width="640" height="360" data-setup="{}">
  </video>

  <script src="https://vjs.zencdn.net/6.6.3/video.js"></script>
  <script src="https://unpkg.com/videojs-contrib-hls/dist/videojs-contrib-hls.js"></script>
  <script>
    const player = videojs('stream0');
    player.src({
      src: 'stream0.m3u8',
      type: 'application/x-mpegURL'
    });
  </script>
<body>
```

## Stream to a web browser using MPEG_DASH

## Web server preparation for Raspberry Pi

To prevent wearing out the SD card, a RAM disk can hold the transient transport streams as they are served to the browser.

Create `/usr/lib/sysusers.d/ffmpeg.conf` with the following contents

```
u ffmpeg - "ffmpeg streaming user"
```

Run

```
sudo systemd-sysusers
```

Create `/etc/tmpfiles.d/video.conf` with the following contents

```
d /var/run/video 2775 ffmpeg ffmpeg
```

Run 

```
sudo systemd-tmpfiles --create
```

