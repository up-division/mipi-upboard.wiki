# <b> Welcome to the UP MIPI Camera Tool Kit </b>
The UP MIPI Camera Tool is integrate Intel IPU6 modules from Linux kernel mainline and user space libraries to help camera vendors porting or users application integration.
 

## <b> Camera Connection </b>
- [UPCR-D3-CRD](https://up-shop.org/TC/mpattachment/file/download/id/557/)
- [UPCR-MCP22P](https://up-shop.org/TC/mpattachment/file/download/id/564/)

## <b> BIOS Setting </b>
MIPI Camera Configuration is in CRB Setup menu, press "del" when power on then enter password: upassw0rd

- [AR0234 (D3)](https://github.com/up-division/mipi-upboard/wiki/Ar0234-Settings)

- [OV5647 (RPi Camera Module 1)](https://github.com/up-division/mipi-upboard/wiki/OV5647_Settings)

- [IMX219 (RPI Camera Module 2)](https://github.com/up-division/mipi-upboard/wiki/Imx219_Settings)

- [IMX477 (RPi HD Camera)](https://github.com/up-division/mipi-upboard/wiki/Imx477-Settings)

- [IMX708 (RPi Camera Module 3)](https://github.com/up-division/mipi-upboard/wiki/Imx708_Settings)

- [GMSL   (MAX96724f+MAX96717f+ISX031)](https://github.com/up-division/mipi-upboard/wiki/GMSL(MAX96724f-MAX96717f-ISX031)_Settings)

## <b> Software Installation </b>
```
git clone https://github.com/up-division/mipi-upboard.git
cd mipi-upboard/upmipi
./env_setup.sh
```

## <b> Image Capture/Preview or Record </b>
Go to demos/mipi folder

./live_stream.sh [DeviceName] [Port] [ISYS Capture Channel] [Resolution] [Format] [Mode]

[DeviceName]、[Port]、[ISYS Capture Channel] search by media-ctl -p

[Mode]: picture、live、record, default=live
- OV5647
```
./live_stream.sh 'ov5647 0-0036' 0 0 2592x1944 SBGGR10_1X10 live
```
- IMX219
```
./live_stream.sh 'imx219 5-0010' 0 0 1920x1080 SRGGB10_1X10 picture
```
- IMX708
```
./live_stream.sh 'imx708' 0 0 1536x864 SRGGB10_1X10 record
```

## <b> GMSL Image Preview </b>
#### <b> One Camera Stream by V4L2 --stdbuf--> Python </b> 
Turn on four different terminal than go to `demos/gmsl/OneCam/` folder
```
cd demos/gmsl/OneCam/
./live_stream.sh <csi_port> <video_node>
```
```
./live_stream.sh 4 32
./live_stream.sh 4 33
./live_stream.sh 4 34
./live_stream.sh 4 35
```
#### <b> Eight Cameras Stream by V4L2 --stdbuf--> Gstreamer </b>
Turn on one terminal than go to `demos/gmsl/EightCam/` folder

```
cd demos/gmsl/EightCam/
./start_8cams.sh`
```

if you don't like default parameter
```
CAMERA_PROFILE=topology \
AUTO_DETECT=1 \
DISPLAY_W=480 \
DISPLAY_H=540 \
PROBE_TIMEOUT=6 \
PROBE_COUNT=1 \
POST_PROBE_SETTLE=3 \
STREAM_START_GAP=0.3 \
WRITER_RESTART_DELAY=0.5 \
FULLSCREEN=1 \
SHOW_LABEL=1 \
KEEP_LOG=0 \
./start_8cams.sh
```