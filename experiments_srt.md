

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


```
libavutil/avconfig.h is unchanged
libavfilter/filter_list.c is unchanged
libavcodec/codec_list.c is unchanged
libavcodec/parser_list.c is unchanged
libavcodec/bsf_list.c is unchanged
libavformat/demuxer_list.c is unchanged
libavformat/muxer_list.c is unchanged
libavdevice/indev_list.c is unchanged
libavdevice/outdev_list.c is unchanged
libavformat/protocol_list.c is unchanged
ffbuild/config.sh is unchanged

./configure \
    --enable-cross-compile --cross-prefix=${CROSS} --arch=arm --target-os=linux \
    --disable-iconv --disable-debug --enable-small \
    --disable-armv6 --disable-armv6t2 --disable-neon --disable-vfp \
    --disable-ffprobe \
    --disable-swresample \
    --disable-avdevice \
    --disable-decoders \
    --disable-encoders --enable-decoder=aac,h264 \
    --disable-parsers --enable-parser=aac,h264 \
    --disable-demuxers --enable-demuxer=rtp,rtsp,sdp \
    --disable-muxers --enable-demuxer=aac,h264 --enable-muxer=flv \
    --disable-protocols --enable-protocol=http,rtp,rtsp,rtmp,file \
    --disable-filters \
    --disable-bsfs --enable-bsf=aac_adtstoasc \
    --disable-indevs \
    --disable-outdevs

```