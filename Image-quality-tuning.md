## HiSilicon based boards

### EV300 family

#### Run server module on OpenIPC boards

```console
$ curl https://raw.githubusercontent.com/widgetii/pqtools/master/hi3516ev300/ittb_ev300_V1.0.1.2.tgz | gzip -d - | tar xvf - -C /tmp
$ cd /tmp/ittb_ev300_V1.0.1.2/
$ ./start.sh
dev mounted
libs mounted
pqtools:begin to run
the s32Result is 1
g_bUseSpecAWB is 0
port is : 4321

<HI_PQT_Network_Init>(1486)bind ok!
pqtools:server(port:4321)begin to listen
pqtools:Waiting for connection from client!
```

#### Run server module on XM boards

#### Run client software on Windows

[Download](https://drive.google.com/file/d/1c4XZRbJKXjMBwfMJaLl5jUPcVqMbO936/view?usp=sharing) and install desktop program to adjust ISP settings.

Use [the manual](https://drive.google.com/file/d/1mY1lXMZVNz2Ia5CPvTF-K-907eIioSYU/view?usp=sharing) as a reference.