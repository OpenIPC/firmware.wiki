


## Compile SRT lib

```
mkdir -p /tmp/openipc_experiments
cd /tmp/openipc_experiments
git clone --depth 1 https://github.com/Haivision/srt
cd srt
./configure
make
```

## Compile FDK-AAC lib

```
mkdir -p /tmp/openipc_experiments
cd /tmp/openipc_experiments
git clone --depth 1 https://github.com/mstorsjo/fdk-aac fdk-aac   
cd fdk-aac  
autoreconf -fiv  
./configure  
make   
```

## Compile FFMPEG

```
mkdir -p /tmp/openipc_experiments
cd /tmp/openipc_experiments
git clone --depth 1 https://github.com/FFmpeg/FFmpeg.git ffmpeg
cd ffmpeg
./configure --extra-ldflags="-latomic" --arch=armel --target-os=linux --enable-gpl --enable-libmp3lame --enable-libfdk-aac --enable-libfreetype --enable-libx264 --enable-libx265  --enable-omx --enable-omx-rpi --enable-nonfree --enable-mmal --enable-libsrt  
make  
```

## Some FFMPEG + SRT examples

```
# Transmitter, capture desktop
ffmpeg -video_size 1920x1080 -framerate 25 -f x11grab -i :0.0 -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, stream from file
ffmpeg -re -i input.mp4 -c copy -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, stream from file with re-encode
ffmpeg -re -i input.mp4 -c:v libx264 -b:v 4000k -maxrate 4000k -bufsize 8000k -g 50 -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, copy codec from ipcam with majestic
ffmpeg -i 'rtsp://172.19.32.179:554/stream=0' -c copy -f mpegts 'srt://172.17.32.18:12345'

# Transmitter, slow latency from ipcam with majestic
ffmpeg -fflags nobuffer -i 'rtsp://172.19.32.179:554/stream=0' -c copy -f mpegts 'srt://172.17.32.18:12345?mode=caller&transtype=live&latency=100'  

# Receiver, untested
ffplay 'srt://172.17.32.18:12345'
```