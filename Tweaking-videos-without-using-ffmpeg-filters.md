### 1. Convert from one file format to another:
```
ffmpeg -i inputfile.mp4 outputfile.avi
```

### 2. Convert from one file format to another changing codec of both video and audio:
```
ffmpeg -i inputfile.mp4 -c:v libx264 -c:a libmp3lame outputfile.mp4
```
* _**c:v**_ video codec
* _**c:a**_ audio codec
* _**libx264**_ x264 codec library
* _**libvorbis**_ vorbis codec library

### 3. Change video bitrate maintaining audio bitrate and codec:
```
ffmpeg -i inputfile.mp4 -b:v 900k outputfile.mp4
```
* _**-b:v**_ Video bitrate

### 4. Change audio bitrate maintaining video bitrate and codec:
```
ffmpeg -i inputfile.mp4 -b:a 100k outputfile.mp4
```
* _**-b:a**_ Audio bitrate

### 5. Strip out video stream from file, leaving only audio:
```
ffmpeg -i inputfile.mp4 -v:n outputfile.mp4
```
* _**vn**_ Off video stream

### 6. Strip out audio stream from file, leaving only video stream:
```
ffmpeg -i inputfile.mp4 -a:n outputfile.mp4
```
* _**an**_ Off audio stream

### 7. Capture picture frame from video at the 10th second:
```
ffmpeg -i inputfile.mp4 -ss 10 -vframes 1 outputfile.jpg
```
* _**ss**_ Start time in seconds
* _**vframes**_ Number of video frames

### 8. Capture from 10th second to 30th second in video file:
```
ffmpeg -i inputfile.mp4 -ss 10 -t 20 outputfile.mp4
```
* _**ss**_ Start time in seconds
* _**t**_ Time duration in seconds

### 9. Change video resolution:
```
ffmpeg -i inputfile.mp4 -s 100x100 outputfile.mp4
```




