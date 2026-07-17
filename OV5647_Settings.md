# OV5647 BIOS Settings
* UP ADLN & ADLP:
<pre>
System Agent (SA) Configuration -> IPU Device (B0:D5:F0)                        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> CVF Support     [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 1 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [24.0 MHz]
PCH Clock Source                [IMGCLKOUT_0]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 2 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [24.0 MHz]
PCH Clock Source                [IMGCLKOUT_1]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 3 [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 4 [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 1        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       OV5647
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 1]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
Camera module name              ov5647
MIPI port                       1
LaneUsed                        [x2]
PortSpeed                       [2]
MCLK                            24000000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C1]
Device                          0
I2C Address                     36
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 2        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       OV5647
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 2]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
Camera module name              ov5647
MIPI port                       2
LaneUsed                        [x2]
PortSpeed                       [2]
MCLK	                        24000000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C5]
Device                          0
I2C Address                     36
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

PCH-IO Congiguration -> SerialIO Congiguration
I2C0-I2C5[Enabled]
</pre>
* UP MTL & ARL:
<pre>
System Agent (SA) Configuration -> IPU Device (B0:D5:F0)                        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> CVF Support     [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 1 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [24.0 MHz]
PCH Clock Source                [IMGCLKOUT_0]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 2 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [24.0 MHz]
PCH Clock Source                [IMGCLKOUT_1]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 3 [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 4 [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 1        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       OV5647
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 1]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
PPR Value                       10
PPR Unit	                A
Camera module name              ov5647
MIPI port                       0
LaneUsed                        [x2]
MCLK                            24000000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C0]
Device                          0
I2C Address                     36
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 2        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       OV5647
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 2]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
PPR Value                       10
PPR Unit	                A
Camera module name              ov5647
MIPI port                       4
LaneUsed                        [x2]
MCLK	                        24000000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C5]
Device                          0
I2C Address                     36
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

PCH-IO Congiguration -> SerialIO Congiguration
I2C0-I2C5[Enabled]
</pre>