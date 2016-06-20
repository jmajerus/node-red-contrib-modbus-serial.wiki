# node-red-contrib-modbus-serial
Modbus subset RTU commands for 2 &amp; 4 channel RS485 Relay PLC Controller UART Serial port Switch 

Minimum modbus subset for working with less-than-$10 modbus relay modules now available on eBay. (search product listings for "modbus", 
sort by price+shipping=lowest to higest)

### 2 channel:
![Modbus 2chan](https://raw.githubusercontent.com/jmajerus/images/master/Modbus-2chan.png)
### 4 channel:
![Modbus 4chan](https://raw.githubusercontent.com/jmajerus/images/master/Modbus-4chan.png)

##Using the node red module:

Select or create a new configuration node:

![modbus serial config](https://raw.githubusercontent.com/jmajerus/images/master/modbus-serial-config.png)

Edit the module's configuration node to specify serial port and either RTU or ASCII (RTU currently supported).

![edit modbus master config](https://raw.githubusercontent.com/jmajerus/images/master/edit-modbus-master-config.png)

This project uses the following node npm packages:
[Modbus-serial](https://www.npmjs.com/package/modbus-serial),
[serialport](https://www.npmjs.com/package/serialport)