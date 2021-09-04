## Camera related URLs in firmware

With firmware running, you can access the camera using URLs below (192.168.1.10 is an example IP address):

* http://192.168.1.10:8888 - HLS live streaming
* http://192.168.1.10:8888/image.jpg - JPEG image shapshot
* http://192.168.1.10:8888/image.heif - HEIF image snapshot
* http://192.168.1.10:8888/image.jpg?width=640&height=360&qfactor=73&color2gray=1
* http://192.168.1.10:8888/image.dng - snapshot from sensor in RAW (Adobe DNG) format (only for v>=2 HiSilicon processors)
* http://192.168.1.10:8888/mjpeg.html - MJPEG & MP3 streaming
* http://192.168.1.10:8888/video.mp4 - fMP4 video
* http://192.168.1.10:8888/audio.mp3 - MP3 audio stream
* http://192.168.1.10:8888/audio.pcm - Raw PCM audio stream
* http://192.168.1.10:8888/audio.opus - Experimentally in new versions
* http://192.168.1.10:8888/audio.m4a - Experimentally in new versions
* rtsp://192.168.1.10:554/stream=0 - Main channel of RTSP stream (section "video0:" in config )
* rtsp://192.168.1.10:554/stream=1 - Second channel RTSP streamer (section "video1:" in config )
