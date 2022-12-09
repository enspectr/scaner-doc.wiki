## Communication bus
The main controller board communicates with its peers by means of the CAN protocol. The CAN is serial protocol with framing, check sums and conflicts resolutions readily available. It makes it very convenient as common communication bus connecting several parts of the system. The downside is small maximum message size of only 8 bytes for legacy protocol version. So the larger blocks of information should be split onto multiple small pieces. Every message has numeric ID uniquely identifying its sender and format. So the message IDs are typically chosen in advance so that the sets of ID used by different parts of the system don't overlap. Only one device may transmit to the bus at the same time while all devices are able to listen to the message simultaneously. There are no means of message reception confirmation built in to the protocol itself. So the communicating have to implement such confirmation themselves or rely on the fully asynchronous messaging.

## Communication model
The typical Smart Scan system has only two devices connected to the CAN bus - the main controller (MC) and user interface controller (UIC) providing interface to the user and optionally connected to other devices by means of separate communication channels. Those two devices use completely asynchronous communication model. The MC is sending events of several types representing its state with fixed intervals or in case the relevant part of its state changed. The UIC may send a command message to MC to change its operation mode. No response is expected to either message. The UIC may detect reception of the command by observing MC state changes delivered in the relevant event messages sent by MC.

## Message types
Currently the following message IDs are in use:

| Symbolic name        | Value | Direction | Description                                       |
|----------------------|-------|-----------|---------------------------------------------------|
| CAN_ID_SCANER_CMD    | 0x311 | UIC -> MC | scanner command sent to controller                |
| CAN_ID_SCANER_INFO   | 0x321 | MC -> UIC | scanner version and status info sent periodically |
| CAN_ID_SCANER_CFG    | 0x322 | MC -> UIC | scanner configuration message sent periodically   |
| CAN_ID_SCANER_STATUS | 0x325 | MC -> UIC | scanner status message sent periodically          |
| CAN_ID_SCANER_MON    | 0x326 | MC -> UIC | scanner monitoring message sent periodically      |

The first message type represents the command sent to the MC to change its operation mode. Other message types represent events sent by MC with fixed intervals or in case the relevant part of its state changed. Note that changes in operation mode are not persistent. The MC will fall back to default operation mode on restart or after power loss. Typically the UIC uses the following algorithm to control MC operation mode:
1. UIC saves operation mode selected by user in non volatile memory
2. UIC monitors events sent by MC to observe its operation mode
3. UIC sends commands in order to change operation mode if it detects that current mode does not match the one selected by user

