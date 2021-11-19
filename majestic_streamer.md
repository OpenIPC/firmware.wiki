## Preamble

Majestic is a video streaming application, the heart of our firmware (in relation to camera/video surveillance functionality). It's configurable via file /etc/majestic.yaml and by default has many features/services enabled. Unneded options can be turned off for better security and performance.

## Camera related URLs in firmware

With firmware running, you can access the camera using URLs below (192.168.1.10 is an example IP address):

### Live video

* http://192.168.1.10/ - HLS live streaming
* http://192.168.1.10/mjpeg.html - MJPEG & MP3 streaming
* http://192.168.1.10/video.mp4 - fMP4 video
* rtsp://192.168.1.10 - Main channel of RTSP stream (section "video0:" in config )
* rtsp://192.168.1.10/stream=1 - Second channel RTSP streamer (section "video1:" in config )

### Still image

* http://192.168.1.10/image.jpg - image shapshot in JPEG 
* http://192.168.1.10/image.heif - image snapshot in HEIF
* http://192.168.1.10/image.jpg?width=640&height=360&qfactor=73&color2gray=1
* http://192.168.1.10/image.dng - snapshot from sensor in RAW (Adobe DNG) format (only for v>=2 HiSilicon processors)
* http://192.168.1.10/image.yuv - snapshot in YUV420 format

### Audio input

* http://192.168.1.10/audio.mp3 - MP3 audio stream
* http://192.168.1.10/audio.pcm - Raw PCM audio stream
* http://192.168.1.10/audio.opus - Opus audio stream
* http://192.168.1.10/audio.m4a - AAC audio stream
* http://192.168.1.10/audio.g711a - G.711 Alaw audio stream

To play it from the command line use `ffplay -ar 8000 -ac 1 -f alaw http://192.168.1.10/audio.g711a`

### Playing audio on camera via network (Hisilicon/Goke only)

`curl -T test.pcm http://10.216.128.66:8888/play_audio`

pcm file format can be prepared using sox:

`sox speech.mp3 -t raw -r 8000 -e signed -b 16 -c 1 test.pcm`

### API

Night API endpoint (make sure `nightAPI` in `nightMode` is enabled or use it from a camera without restrictions):

* http://192.168.1.10/night/on - Turn on night mode
* http://192.168.1.10/night/off - Turn off night mode (set to day)
* http://192.168.1.10/night/invert - Invert current mode