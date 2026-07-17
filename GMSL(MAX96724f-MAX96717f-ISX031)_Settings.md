# GMSL BIOS Settings
* UP ADLN & ADLP:
<pre>
System Agent (SA) Configuration -> IPU Device (B0:D5:F0)                        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> CVF Support     [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 1 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [19.2 MHz]
PCH Clock Source                [IMGCLKOUT_0]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 2 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [19.2 MHz]
PCH Clock Source                [IMGCLKOUT_1]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 3 [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 4 [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 1        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       MAX96724
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 1]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
Camera module name              max96724
MIPI port                       1
LaneUsed                        [x4]
PortSpeed                       [2]
MCLK                            19200000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C1]
Device                          0
I2C Address                     27
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 2        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       MAX96724
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 2]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
Camera module name              max96724
MIPI port                       2
LaneUsed                        [x4]
PortSpeed                       [2]
MCLK	                        19200000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C5]
Device                          0
I2C Address                     27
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
Input Clock                     [19.2 MHz]
PCH Clock Source                [IMGCLKOUT_0]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 2 [Enabled]
Control Logic Type              [Discrete]
CRD Version                     [CRD-D]
Input Clock                     [19.2 MHz]
PCH Clock Source                [IMGCLKOUT_1]
Number of GPIO Pins             0

System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 3 [Disabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Control Logic 4 [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 1        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       MAX96724
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 1]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
PPR Value                       10
PPR Unit	                A
Camera module name              max96724
MIPI port                       0
LaneUsed                        [x4]
MCLK                            19200000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C0]
Device                          0
I2C Address                     27
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

System Agent (SA) Configuration -> MIPI Camera Configuration -> Camera 2        [Enabled]
System Agent (SA) Configuration -> MIPI Camera Configuration -> Link options
Sensor Model                    [User Custom]
Video HID                       MAX96724
Lanes Clock division            [4 4 2 2]
GPIO control                    [Control Logic 2]
Camera position                 [Back]
Flash Support                   [Disabled]
Privacy LED                     [Driver default]
Rotation                        [0]
PPR Value                       10
PPR Unit	                A
Camera module name              max96724
MIPI port                       4
LaneUsed                        [x4]
MCLK	                        19200000
EEPROM Type                     [ROM_NONE]
VCM Type                        [VCM_NONE]
Number of I2C                   1
I2C Channel                     [I2C5]
Device                          0
I2C Address                     27
Device Type                     [Sensor]
Flash Driver Selection          [Disabled]

PCH-IO Congiguration -> SerialIO Congiguration
I2C0-I2C5[Enabled]

</pre>