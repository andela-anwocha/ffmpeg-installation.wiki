### 1. Map out an audio stream to a file
```
ffmpeg -i inputfile.mp4 -map 0:1 outputfile.mp3
```
_**map**_ selects a specific stream from inputfie

### 2. Map out only video stream to output file

```
ffmpeg -i inputfile.mp4 -map 0:0 outputfile.mp4
```

#### OR

```
ffmpeg -i inputfile.mp4 -map 0:a outputfile.mp4
```

### 3. Mute an audio channel from input file
```
ffmpeg -i inputfile.mp4 -map_channel -1 -map_channel 0.0.1 outputfile.mp4
```
_**map_channel**_ selects a specific channel from audio file

### 4. Exchange audio channels from input file
```
ffmpeg -i inputfile.mp4 -map_channel 0.1.1 -map_channel 0.1.0 outputfile.mp4
```
