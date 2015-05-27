#Ethernet

Ethernet is the part of the OSI ISO protocol that allows devices to communicate on the same network.

##Methods

###`createMac`

As you may know, each network interface receives a unique mac which will allow it to be identified by other machines. In our case the mac is generated using the following algorithm:  
```lua
local macBuffer = tostring(Utils.DecToBase(os.computerID() * 6 + sidesTable[side],16))
return string.rep("0",12-#macBuffer).. macBuffer
```
In other terms, we take the ID of the computer and multiply it by 6. To this number we add the number corresponding to the side the interface is on. We then convert the number to base 16 and add zeros in the front in order to make the resulting number 12 symbols long. This guarantees that all the macs will be unique and no problems will occur.

Usage: `Ethernet.createMac(side)`  
@side: the side of the interface

###`getMac`

This method returns the mac address of the desired side. If no address has been defined, it will create one using the `createMac` method.

Usage:
