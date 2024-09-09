# An ffmpeg command line explained

```
/usr/bin/ffmpeg 
-loglevel warning 
-r 30                                               # framerate
-progress pipe:5                                    # send progress updates to pipe with FD 5
-analyzeduration 1000000                            # the input is probed to determine the file format
-probesize 1000000                                  # probing size in bytes
-fflags +igndts                                     # format flags; ignore dts is pts is set
-rtsp_transport tcp             
-hwaccel vaapi 
-vaapi_device /dev/dri/renderD128 
-i rtsp://192.168.2.229:554/ch01/0 
-preset ultrafast                                   # H.264 encoding preset
-c:v copy                                           # Video encoder is "copy"
-f hls                                              # output format is HLS
-strict -2                                          # strictly adhear to HLS specification, I think -2 is a relic of the older f_strict option
-hls_time 2                                         # target segment length
-hls_list_size 3                                    # number of playlist entries
-start_number 0                                     # start from playlist sequence number 0
-hls_allow_cache 0                                  # specify to not cache segments
-hls_flags +delete_segments+omit_endlist            # delete old segments
/dev/shm/streams/bd2HrSLKOo/FHML7kMNJL/s.m3u8       # the HLS playlist

-update 1 
-r 1 
-s 1920x1280 
/dev/shm/streams/bd2HrSLKOo/FHML7kMNJL/s.jpg 

-y 
-r 2 
-s 640x480 
-an 
-c:v pam 
-pix_fmt gray 
-f image2pipe pipe:3 
-c:a copy 
-c:v copy 
-f hls 
-tune zerolatency 
-g 1 
-hls_time 2 
-hls_list_size 4 
-start_number 0 
-live_start_index -3 
-hls_allow_cache 0 
-hls_flags +delete_segments+omit_endlist 
/dev/shm/streams/bd2HrSLKOo/FHML7kMNJL/detectorStream.m3u8
```

Remove the first 8 bytes from a .mp4 file masquerading as a .png:

```
dd if=video\ \[video\].mp4 of=fixed.mp4 ibs=8 skip=1
```