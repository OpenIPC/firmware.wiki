
```
mkdir -p /tmp/openipc_experiments
cd /tmp/openipc_experiments
git clone --depth 1 https://github.com/Haivision/srt
cd srt
./configure
make
# make install 
```

```
mkdir -p /tmp/openipc_experiments
cd /tmp/openipc_experiments
git clone --depth 1 https://github.com/FFmpeg/FFmpeg.git ffmpeg
cd ffmpeg
./configure --extra-ldflags="-latomic" --arch=armel --target-os=linux --enable-gpl --enable-libmp3lame --enable-libfdk-aac --enable-libfreetype --enable-libx264 --enable-libx265  --enable-omx --enable-omx-rpi --enable-nonfree --enable-mmal --enable-libsrt  
make  
```

```
# untested receiver
ffplay udp://192.168.1.5:1234

# untested transmitter
ffmpeg  -i myfile.mp4 -vcodec libx264 -crf 12 -f mpegts udp://192.168.1.5:1234

# stream copy
ffmpeg -re -i input.mp4 -c copy -f mpegts srt://192.168.1.5:1234

# re-encode
ffmpeg -re -i input.mp4 -c:v libx264 -b:v 4000k -maxrate 4000k -bufsize 8000k -g 50 -f mpegts srt://192.168.1.5:1234
```