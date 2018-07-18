## Can't connect to ESP via WiFi
* First of all, WebREPL must be running. Since micropython 1.8.6, it's not running by default and needs to be turned on after flashing with `import webrepl_setup` command. You can use UART and uPyLoader terminal to set it up. For a more complete instructions, see [this guide](https://learn.adafruit.com/micropython-basics-esp8266-webrepl/access-webrepl).
* If connecting via ESP access point, make sure the IP is `192.168.4.1` and port is `8266`.
* If connecting via network ESP is connected to, you will need to determine what IP address was ESP assigned. You can use IP scanner utilities or information from router. The port stays `8266`.

## Can't initialize transfer scripts/files
* 

## Random transfer errors start appearing, nothing was changed
* It may be that you've reached lifespan of the flash memory that's used with the ESP to store files. Due to the way filesystem is currently implemented in micropython (read: simple), when overwriting files same memory blocks get used and over time they get worn out, making random errors appear until you're no longer able to work with the device. To confirm this is the issue, try using another (new) device. Unfortunately, this means you can throw out the chip because repair would be tedious and maybe more expensive than buying new ESP. To mitigate this issue, only transfer files that really changed and use PC port ([windows](https://github.com/micropython/micropython/tree/master/ports/windows), [unix](https://github.com/micropython/micropython/tree/master/ports/unix)) of micropython to simulate first whenever possible.