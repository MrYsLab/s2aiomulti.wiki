**s2aiomulti** is a pure Python 3.5 asyncio application that allows the user to connect to, control and monitor several Arduino boards from a single instance of a Scratch 2.0 off-line project.

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/highlevel.png)

It consists of 2 major software components:
* The s2aior router
  * One router connects to all of the s2aios Arduino Servers.
* The s2aios Arduino server
  * Each Arduino has an associated server. Each server connects to the router.

Both of these components are based on [s2aio](https://github.com/MrYsLab/s2aio/wiki)

The diagram below shows the typical s2aiomulti dataflow.

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/dataFlow.png)

**Scratch Command Block Processing**

When Scratch executes a command block, such as writing to a digital pin, or moving a servo, it sends an HTTP extension message to the router. The message contains a board identifier, and the router uses this identifier to forward the message to 