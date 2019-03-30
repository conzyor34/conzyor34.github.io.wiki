# Convert .mp3 files for SparkFun sound effects board.

```
n=1; for file in *.mp3; do outfile=$(printf "%02d" $n);ffmpeg -i "${file}" -vn -c:a libvorbis -ac
1 -q 0 -ar 11025 T${outfile}.ogg; $((n=n+1)); done
```