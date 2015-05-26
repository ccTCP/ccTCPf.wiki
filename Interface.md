#Interface

The interface is the driver that acts as a link between the physical modem and Ethernet protocol.

##Methods

###`wrap`

The wrap method takes care of wrapping all the available modems, be they wireless or not. This function is automatically run when the API is loaded into memory.

Usage: `Interface.wrap()`

###`open`

The open method tells the specified modem that it should listen to `modem_message` events. If no side is specified, then it will use the first modem that was wrapped.

Usage: `Interface.open(side)`  
@side: defines which side should be opened

###`close`

The name of the method says it all. Works in the same way open does.

Usage: `Interface.close(side)`  
@side: defines which side should be closed

###`send`

This method sends the specified message. The modem that will be use does *not* have to be open.

Usage: `Interface.send(data,side)`  
@data: the string that will be sent
@side: the modem that should be used

###`receive`

The receive method is generally called by the Ethernet layer. It waits for a `modem_message` and returns the massage itself and the interface.

Usage: `Interface.receive()`

##Variables
