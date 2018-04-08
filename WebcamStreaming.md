# Live Streaming with `ffmpeg`

Stream to a web browser using HLS.

* Source is a Microsoft LifeCam 5000 v4l2 device at `/dev/video0`
* View supported formats/resolutions with `ffmpeg -f v4l2 -list_formats all -i /dev/video0`
* Resolution is 1280 x 720.
* Frame rate is 10fps.
* CPU has Intel HD Graphics 4000, which supports hardware h264 encoding via vaapi.
  * Encoding is done with very little CPU usage

```
ffmpeg -vaapi_device /dev/dri/renderD128 -i /dev/video0 -vf 'format=yuyv422,hwupload' -codec:v h264_vaapi -qp 18 -f hls -hls_flags delete_segments /var/www/html/stream0.m3u8
```