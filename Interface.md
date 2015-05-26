#Interface

The interface is the driver that acts as a link between the physical modem and Ethernet protocol.

##Methods

###`wrap`

The wrap method takes care of wrapping all the available modems, be they wireless or not. This function is automatically run when the API is loaded into memory.

Usage: `Interface.wrap()`

###`open`

The open method tells the specified modem that it should listen to `modem_message` events.

Usage: `Interface.open(side)`  
@side: defines which side should be opened

##Variables
