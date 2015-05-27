#Ethernet

Ethernet is the part of the OSI ISO protocol that allows devices to communicate on the same network.

##Methods

###`createMac`

As you may know, each network interface receives a unique mac which will allow it to be identified by other machines. In our case the mac is generated using the following algorithm:  
```lua
local macBuffer = tostring(Utils.DecToBase(os.computerID() * 6 + sidesTable[side],16))
return string.rep("0",12-#macBuffer).. macBuffer
```
In other terms,
