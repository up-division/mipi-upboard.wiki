# Welcome to the UP MIPI Camera Tool Kit
The UP MIPI Camera Tool is integrate Intel IPU6 modules from Linux kernel mainline and user space libraries to help camera vendors porting or users application integration.
 

## Camera Connection
- [UPCR-D3-CRD](https://up-shop.org/TC/mpattachment/file/download/id/557/)
- [UPCR-MCP22P](https://up-shop.org/TC/mpattachment/file/download/id/564/)

## BIOS Setting
MIPI Camera Configuration is in CRB Setup menu, press "del" when power on then enter password: upassw0rd

- [AR0234 (D3)](https://github.com/up-division/mipi-upboard/wiki/Ar0234-Settings)

- [OV5647 (RPi Camera Module 1)](https://github.com/up-division/mipi-upboard/wiki/OV5647_Settings)

- [IMX219 (RPI Camera Module 2)](https://github.com/up-division/mipi-upboard/wiki/Imx219_Settings)

- [IMX477 (RPi HD Camera)](https://github.com/up-division/mipi-upboard/wiki/Imx477-Settings)

- [IMX708 (RPi Camera Module 3)](https://github.com/up-division/mipi-upboard/wiki/Imx708_Settings)

## Software Installation
```
git clone https://github.com/up-division/mipi-upboard.git
cd mipi-upboard/upmipi
./env_setup.sh
```

## Image Capture
Go to demos folder
- AR0234
```
./isys-capture.sh 'ar0234 0-0010' 0 0 1280x960 SGRBG10_1X10
```
- IMX477
```
./isys-capture.sh 'imx477 0-001a' 0 0 4056x3040 SRGGB12_1X12
```
- IMX708
```
./isys-capture.sh 'imx708' 0 0 4608x2592 SRGGB10_1X10
```

## Image Preview
Go to demos\process folder

./live-stream.sh [DeviceName] [Port] [ISYS Capture Channel] [Resolution] [Format] [Mode]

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

## Gstreamer Preview
Go to demos folder and run sensors scripts in each sensor folder 
- AR0234 
```
sudo ./ar0234.sh
```


## GMSL BRING UP
```
#下面指令16要根據dmesg出現的des mux i2c bus決定 有可能會不是16
SER_I2C=16
sudo modprobe max96717_driver
echo "max96717 0x40" | sudo tee /sys/bus/i2c/devices/i2c-$SER_I2C/new_device

#下面指令19要根據dmesg出現的ser mux i2c bus決定 有可能會不是19
ISX_I2C=19
sudo modprobe isx031_driver
echo "isx031 0x1a" | sudo tee /sys/bus/i2c/devices/i2c-$ISX_I2C/new_device

media-ctl -l '"Intel IPU6 CSI2 1":1 -> "Intel IPU6 ISYS Capture 8":0[1]'
media-ctl -V '"Intel IPU6 CSI2 1":0 [fmt:UYVY8_1X16/1920x1536 field:none]'
media-ctl -V '"max96724 1-0027":0 [fmt:UYVY8_1X16/1920x1536 field:none]'
media-ctl -V '"max96724 1-0027":4 [fmt:UYVY8_1X16/1920x1536 field:none]'
#media-ctl -V '"ser 1-0021":0 [fmt:UYVY8_1X16/1920x1536 field:none]'
#media-ctl -V '"ser 1-0021":1 [fmt:UYVY8_1X16/1920x1536 field:none]'
media-ctl -V '"isx031 19-001a":0 [fmt:UYVY8_1X16/1920x1536 field:none]'
media-ctl -p -d /dev/media0 | awk -v RS= '/- entity [0-9]+: (Intel IPU6 CSI2 1|max96724|ser|isx)/'

v4l2-ctl -d /dev/video8 --set-fmt-video=width=1920,height=1536,pixelformat=UYVY --get-fmt-video
v4l2-ctl -d /dev/video8 --stream-mmap --stream-count=5 --stream-to=camera_real.raw
```