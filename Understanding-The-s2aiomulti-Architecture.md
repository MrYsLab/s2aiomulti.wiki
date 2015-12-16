# THIS PAGE IS UNDER CONSTRUCTION
**s2aiomulti** is a pure Python 3.5 asyncio application that allows the user to connect to, control and monitor several Arduino boards from a single instance of a Scratch 2.0 off-line project.

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/highlevel.png)

It consists of 2 major software components:
* The s2aior router (1 per system)
* The s2aios Arduino server
  * One per Arduino.

The router and associated servers communicate via HTTP Scratch extension messages. The command messages from Scratch contain a "board identifier" field, and the router uses this field to forward the message to the appropriate router.

Messages originated from the Arduino board (reporter messages) also contain a board identifier, so that the user can identify a reported value with the correct Arduino.

The Arduino servers contain an instance of pymata_aio. The server translates command and reporter messaging to and from the Firmata Protocol to provide a consistent interface to the Arduino boards.





Both of these components are based on [s2aio](https://github.com/MrYsLab/s2aio/wiki)

The diagram below shows the typical s2aiomulti dataflow.

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/dataFlow.png)

**Scratch Command Block Processing**

When Scratch executes a command block, such as writing to a digital pin, or moving a servo, it sends an HTTP extension message to the router. The message contains a board identifier, and the router uses this identifier to forward the message to 