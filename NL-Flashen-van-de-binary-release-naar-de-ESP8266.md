Om de binary release te flashen

Kan je ook een esptool downloaden vanaf deze pagina: 
https://github.com/igrr/esptool-ck/releases/download/0.4.13/esptool-0.4.13-win32.zip

Het CLI commando voor flashen is dan:
* `esptool -cp COM3 -cd nodemcu -cb 921600 erase_flash -cf ino.bin -ca 0x200000 -cf fs.bin`

