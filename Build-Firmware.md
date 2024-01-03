To build the firmware, you can use different variants.

1) Arduino IDE
2) Visual Studio Code - Platform IO IDE

- clone the Github Project
- open Arduino IDE or Visual Studio Code - Platform IO IDE
- ehe files required for both variants are in the `.\src` folder<br>

### Variant 1) Arduino IDE
- open in `.\src\arduino-ide\cc1101_rf\ the file cc1101_rf.ino`
- sometimes custom definitions in the `config.h` file may need to be adjusted
- select your board and processor
- compile the firmware and upload it to the uC
- upload the file system and restart the uC

### Variant 2) Platform IO
- select 'Open Folder' `.\src\platformio`
- build your firmware in the “PROJECT TASKs” window<br>
(if your uC is not there, create it specifically in the platformio.ini file)
- after build process, upload firmware to uC
- after upload the firmware you must upload the filesystem data

_notes:_
***
- the file system is only for processors with WLAN
- devices with WiFi generate a hotspot that can be accessed to configure the WiFi (configuration and operation directly via the website or FHEM)
- devices without WiFi can be connected directly (configuration via uC command or for example FHEM)