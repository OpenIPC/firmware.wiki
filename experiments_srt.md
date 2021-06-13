

## Some FFMPEG + SRT examples

```
# Transmitter, capture desktop
./ffmpeg -video_size 1920x1080 -framerate 25 -f x11grab -i :0.0 -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, stream from file
./ffmpeg -re -i input.mp4 -c copy -f mpegts 'srt://172.17.32.18:12345'

# 
./ffmpeg -re -stream_loop -1 -i input.mp4 -f rtsp -rtsp_transport tcp 'rtsp://localhost:554/stream=0'

# Transmitter, stream from file with re-encode
./ffmpeg -re -i input.mp4 -c:v libx264 -b:v 4000k -maxrate 4000k -bufsize 8000k -g 50 -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, copy codec from ipcam with majestic
./ffmpeg -i 'rtsp://172.19.32.179:554/stream=0' -c copy -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, slow latency from ipcam with majestic
./ffmpeg -fflags nobuffer -i 'rtsp://172.19.32.179:554/stream=0' -c copy -f mpegts 'srt://172.17.32.18:12345?mode=caller&transtype=live&latency=100'  

# Receiver, untested
ffplay 'srt://172.17.32.18:12345'
```