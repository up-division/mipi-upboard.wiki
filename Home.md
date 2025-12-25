# Welcome to the UP MIPI Camera Tool Kit
The UP MIPI Camera Tool is integrate Intel IPU6 modules from Linux kernel mainline and user space libraries to help camera vendors porting or users application integration.
 

## Camera Connection
- [UPCR-D3-CRD](https://up-shop.org/TC/mpattachment/file/download/id/557/)
- [UPCR-MCP22P](https://up-shop.org/TC/mpattachment/file/download/id/564/)

## BIOS Setting
MIPI Camera Configuration is in CRB Setup menu, press "del" when power on then enter password: upassw0rd

- [AR0234 (D3)](https://github.com/up-division/mipi-upboard/wiki/Ar0234-Settings)

- [OV5647 (RPi Camera Module 1)](https://github.com/up-division/mipi-upboard/wiki/OV5647_Settings)

- [IMX219 (RPI Camera Module2)](https://github.com/up-division/mipi-upboard/wiki/Imx219_Settings)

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

## Gstreamer Preview
Go to demos folder and run sensors scripts in each sensor folder 
- AR0234 
```
sudo ./ar0234.sh
```
