# Live Streaming with `ffmpeg`

## Preparation for Raspbian

* Create `/usr/lib/sysusers.d/ffmpeg.conf` with the following contents

      u ffmpeg - "ffmpeg streaming user"
      m ffmpeg video

* Run `sudo systemd-sysusers`
* To prevent wearing out the SD card, a RAM disk can hold the transient transport streams as they are served to the browser.
* Create `/etc/tmpfiles.d/video.conf` with the following contents

      d /var/run/video 2775 ffmpeg ffmpeg

* Run `sudo systemd-tmpfiles --create`
* Install Apache with `sudo apt install apache2`. I am old and codgy, so I still use Apache. Trendy people use nginx.
* Create a symlink to the RAM disk containing the temporary transport files `sudo ln -s /run/video /var/www/html/video`
* Enable Apache with `sudo systemctl enable apache2`
* Start Apache with `sudo systemctl start apache2`

## Example: Stream to a web browser using HLS.

* Source is a USB webcam v4l2 device at `/dev/video0`
* View supported formats/resolutions with `ffmpeg -f v4l2 -list_formats all -i /dev/video0`
* Resolution is 1280 x 720.
* Frame rate is 10fps.
* CPU has Intel HD Graphics 4000, which supports hardware h264 encoding via vaapi.
  * Encoding is done with very little CPU usage

```
/usr/bin/ffmpeg \
    -vaapi_device /dev/dri/renderD128 \
    -i /dev/video0 \
    -vf 'format=yuyv422,hwupload' \
    -codec:v h264_vaapi \
    -qp 18 \
    -f hls \
    -hls_flags delete_segments \
    /var/www/html/stream0.m3u8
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

## Example: Stream to a web browser using MPEG_DASH.

* Source is a USB webcam v4l2 device at `/dev/video1`
* View supported formats/resolutions with `ffmpeg -f v4l2 -list_formats all -i /dev/video0`
* Resolution is 1280 x 720.
* Frame rate is 30fps.
* Video format off the camera is mjpeg
* CPU has Intel HD Graphics 4000, which supports hardware h264 encoding via vaapi.
  * Encoding is done with 30% CPU usage since jpeg needs to be decoded

```
/usr/bin/ffmpeg -y -f v4l2 -input_format mjpeg -video_size 1280x720 -framerate 30 -i /dev/v4l/by-id/usb-046d_Logitech_Webcam_C930e_A0573C0E-video-index0 -vf format=yuyv422,hwupload -vaapi_device /dev/dri/renderD128 -vcodec h264_vaapi -qp 18 -f dash -min_seg_duration 1000 -use_template 1 -use_timeline 0 -init_seg_name init-video0-\$RepresentationID\$.mp4 -media_seg_name video0-\$RepresentationID\$-\$Number\$.mp4 -remove_at_exit 1 -window_size 1 /var/www/html/video/video0.mpd
```

I had bad luck with this method. See below for configuration of MPEG-DASH player in web page.

## Example: Stream to a web browser using MPEG_DASH

* Source is the Raspberry Pi Camera v2 at `/dev/video0`
* View supported formats/resolutions with `ffmpeg -f v4l2 -list_formats all -i /dev/video0`
* Resolution is 1280 x 720.
* Frame rate is 30fps.
* The Raspberry Pi has OpenMAX IL H.264 video encoder, which supports hardware h264 encoding via h264_omx encoder.
  * Encoding is done with very little CPU usage

```
/usr/bin/ffmpeg -y \
    -f v4l2 \
    -video_size 1080x720 \
    -framerate 30 \
    -i /dev/video0 \
    -vcodec h264_omx \
    -keyint_min 0 \
    -g 100 \
    -map 0:v \
    -b:v 2000k \
    -f dash \
    -min_seg_duration 1000 \
    -use_template 1 \
    -use_timeline 0 \
    -init_seg_name init-video0-\$RepresentationID\$.mp4 \
    -media_seg_name video0-\$RepresentationID\$-\$Number\$.mp4 \
    -remove_at_exit 1 \
    -window_size 1 \
    /run/video/video0.mpd
```

To automatically stream in the background, configure a systemd service.

```systemd
[Unit]
Description=ffmpeg streaming
After=network.target

[Service]
ExecStart=/usr/bin/ffmpeg -y \
    -f v4l2 \
    -video_size 1280x720 \
    -framerate 30 \
    -i /dev/video0 \
    -vcodec h264_omx \
    -keyint_min 0 \
    -g 100 \
    -map 0:v \
    -b:v 2000k \
    -f dash \
    -min_seg_duration 1000 \
    -use_template 1 \
    -use_timeline 0 \
    -init_seg_name init-video0-$RepresentationID$.mp4 \
    -media_seg_name video0-$RepresentationID$-$Number$.mp4 \
    -remove_at_exit 1 \
    -window_size 1 \
    /run/video/video0.mpd
Type=simple
User=ffmpeg
Group=ffmpeg
Restart=always

[Install]
WantedBy=multi-user.target
```
Obtain required javascript libraries and place in `js` subdirectory.

* dash.all.min.js
* shaka-player.compiled.js
* videojs-dash.min.js

Create an html file `video0_dash_shaka.html` with a streaming player.

```html
<!DOCTYPE html>
<html>
  <head>
  </head>
  <body>
    <video id="video0" width="960" height="540" controls autoplay>
    </video>
    <script src="js/shaka-player.compiled.js"></script>
    <script>
      var manifestUri = "video/video0.mpd";
      var video = document.getElementById('video0');
      var player = new shaka.Player(video);
      player.load(manifestUri);
    </script>
  </body>
</html>
```