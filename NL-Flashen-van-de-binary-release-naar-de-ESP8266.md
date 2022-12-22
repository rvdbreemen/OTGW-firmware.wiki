Om de binary release te flashen

Kan je ook een esptool downloaden vanaf deze pagina: https://github.com/igrr/esptool-ck/releases 

Het CLI commando voor flashen is dan:
* `esptool -cd nodemcu -cb 921600 -cf OTGW-firmware.ino.bin -ca 0x200000 -cf OTGW-firmware.mklittlefs.bin`

