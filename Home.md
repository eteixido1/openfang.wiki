# Welcome to the openfang wiki!
This is the place for solutions which were discussed in the issues

## WebUi
WebUi is a light portal where you can configure standard setting for your device. After Installing Openfang you can acces via browsre at https://192.168.14.1 and you can see three menus at upper-right of the page:
* Manage
* Services
* Logout

## Manage
General:
*   Hardware:
1.     Model:  Here you can select your device for enable the concrete setting for your device.
*   System:
1.     Tz : TimeZone
1.     NTP Server: Select one of free ntpd servers in your TimeZone (EU: 0.europe.pool.ntp.org)
1.     Hostname: Write the new hostname for your device
*   HTTP Password:
1.     New Password: You can change your admin password.
*   LED:
1.     Blue Led: Turns On/Off the blue led in front of the camera
1.     Yellow Led: Turns On/Off the yellow led in front of the camera
    _Remember only one color should be turned on._
*   Version:
1.     Version of the Openfang Compilation that device has installed.
*   Factory Reset:
1.     Return de Configutation to its initial state.
General:
*   IR:
1.     IR LED: Turns On/Off the IR Led needed to provide a night vision
1.     IR CUT: Turns On/off the IR Cut (Filter to improve night vision in some devices, its give a red colour image in a good light conditions)
  Auto Night Mode:
    ON/OFF: Turns On/Off the **Auto**-night mode (this not enable IR LED neither IR CUT)
    Number of measurements: This value indicate the number of snaps compared to Turn On/Off Night Mode. 1 should turn On/Off light mode quick and 15 to slow.
`Lights in a room could affect at the begining of the record/captures with a quick change in slow value, slow change is recomended for no artifical light close`
  IMP:
    Night Mode: Turns On/Off night mode immediately
    Flip: Rotate image 180º
  Video Settings:
    Video Size: Resolution of Camera image (Remember that Quality affect at device memory use)
    Video Format: FixedQP, CBR, VBR, SMART is the encoding format from fixed to variable
    Bitrate: Recomended 500
`For SXJ02ZM Ingenic 64Mb Recomended value could be 1600x900, VBR, 1500`
  RTSP Settings:
    Enable Audio: Enable Audio recording on rtsp
    Stream: H264/MJPEG
    Port: 8554
    Path:
  Timelapse:
    Iterval: 2.0
    Duration: 0
> Set to 0 for unlimited
OSD:



    
