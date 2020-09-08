# Creating an Animated GIF with ffmpeg

Teams seems to like these:

```
 ffmpeg -i 20200908_111529.mp4 -filter_complex "[0:v] fps=12,scale=480:-1,split [a][b];[a] palettegen [p];[b][p] paletteuse" 20200908_111529.gif
```