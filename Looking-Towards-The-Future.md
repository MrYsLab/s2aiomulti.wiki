This project is highly experimental and the ultimate goal is to provide a library/application that will:

* Allow multiple routers to communicate with each other.
  * Current thinking is to use either [0mq](http://zeromq.org/) or [rabbitmq](https://www.rabbitmq.com/). This will allow for:
    * Publish/Subscribe services.
    * Service advertisement/discovery
    * Remote procedure calls.
* Provide a unified s2aio server for Linux based microcontrollers using [Ubuntu Snappy](https://developer.ubuntu.com/en/snappy/)
  * The goal is to have a single code set that would support boards like, the [BeagleBone Black](http://beagleboard.org/BLACK) or [BeagleBone Green](http://beagleboard.org/green), [Raspberry Pi](https://www.raspberrypi.org/), and [Pine64](http://pine64.com/)
* Allowing intercommunication between boards via a high level unified messaging protocol.

