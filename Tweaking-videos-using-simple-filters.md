### 1. Reduce volume of audio
```
ffmpeg -i inputfile.mp4 -af "volume=0.4" outputfile.mp4
```
* _**af:**_  Simple Audio Filter
* _**volume:**_ Volume filter

### 2. Apply echo effect to audio

```
ffmpeg -i inputfile.mp4 -af "aecho=delays=1000:decays=0.5" outputfile.mp4
```
* _**aecho:**_  Audio echo filter
    * _**delays:**_ Time delay for reflected audio signal
    * _**decays:**_ Volume of reflected signal

### 3. Write Text on Video

```
ffmpeg -i inputfile.mp4 -vf "drawtext=text=Andela:fontfile=rout.ttf:x=20:y=100:fontcolor=" outputfile.mp4
```

* _**drawtext:**_  Filter for drawing text on video
    * _**text:**_ The text to be drawn
    * _**fontfile:**_ The font to use
    * _**x:**_ x-coordinate of the text to be drawn
    * _**y:**_ y-coordinate of the text to be drawn

### 4. Crop out specific portions of video

```
ffmpeg -i inputfile.mp4 -vf "crop=w=200:h=100:x=10:y=10" outputfile.mp4
```

* _**crop:**_  Filter for cropping out video portions
    * _**w:**_ Width of the the cropped video
    * _**h:**_ Height of the cropped video
    * _**x:**_ x-coordinate to start the cropping
    * _**y:**_ y-coordinate to start the cropping


### 5. Applying a mask to remove watermark

```
ffmpeg -i inputfile.mp4 -vf "delogo=x=10:y=10:h=200:w=100:band=10" outputfile.mp4
```