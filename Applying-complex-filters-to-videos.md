### 1. Combining several videos together:
```
ffmpeg -i inputfile1.mp4 -i inputfile2.mp4 -filter_complex "[0:0][0:1][1:0][1:1] concat=n=2:v=1:a=1" outputfile.mp4
```
* _**[0:0]:**_ InputFile 1, Stream 0
* _**concat**_ Concat filter to concatenate several streams
    * _**n**_ number of input streams
    * _**v**_ number of output video streams
    * _**a**_ number of output audio streams

### 2. Overlay an image on video:

```
ffmpeg -i inputfile1.mp4 -i inputfile2.jpg -filter_complex "[1] scale=w=200:h=100 [tmp]; [0][tmp] overlay=x=10:y=10" outputfile.mp4
```

* _**[1]:**_ selects inputfile2.jpg
* _**scale**_ Scale an inputfile to specified size
    * _**w**_ width of inputfile
    * _**h**_ height of inputfile
* _**overlay**_ Overlay image on inputfile
    * _**x**_ x-coordinate to start image overlay
    * _**y**_ y-coordinate to start image overlay

### OR

```
ffmpeg -i inputfile1.mp4 -lavfi "movie=inputfile2.jpg:s=v, scale=w=200:h=100 [tmp]; [0][tmp] overlay=x=10:y=10" outputfile.mp4
```
* _**movie**_ Specifies a video source


### 3. Left to Right Scrolling Effect to Overlay image:

```
ffmpeg -i inputfile1.mp4 -i inputfile2.jpg -filter_complex "[1] scale=100:100 [tmp]; [0][tmp] overlay=x='if(gte(t,2), t*100, 10)':y=30" outputfile.mp4
```

* _**if**_ if expression. Evaluates to second argument if condition is true otherwise, it defaults to third argument.
*  _**t**_ timestamps in seconds
* _**gte**_ greater than or equal to expression

### 5. Fade filter to image
```
ffmpeg -i inputfile1.mp4 -loop 1 -i inputfile2.jpg -filter_complex "[1] format=rgba, scale=200:100, fade=t=out:st=1:d=4:alpha=1 [over]; [0][over] overlay=x=10:y=10:shortest=1" outputfile.mp4
```

* _**loop**_ loops image infinitely
*  _**rgba**_ specifies rgba pixel format for stream
*  _**fade**_ filter to fade input video streams

### 4. Mirror Effect to input video
```
ffmpeg -i inputfile.mp4 -filter_complex "split [left][tmp]; [tmp] hflip[right]; [left][right] hstack" outputfile.mp4
```
* _**split**_ Splits a stream into two streams identical to the original stream
* _**hflip**_ flips a stream in the x-direction
* _**hstack**_ places two video streams side by side

### 5. Use Audio music as background of video
```
ffmpeg -i inputfile1.mp4 -i inputfile2.mp3 -filter_complex "[0][1] amix=inputs=2" outputfile.mp4
```
* _**amix**_ filter merges various audio streams into a single output stream

### 6. Double the playing speed of a video
```
 ffmpeg -i inputfile.mp4 -filter_complex "[0:v] setpts=0.5*PTS [v]; [0:a] atempo=2.0 [a]" -map [v] -map [a] outputfile.mp4
```