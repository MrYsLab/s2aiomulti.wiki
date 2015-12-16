The s2aiomulti router, _s2aior_,will automatically create instances of the s2aiomulti Arduino server, _s2aios_,  for each Arduino board in your system. To configure the system properly, a configuration file needs to be edited with the detailed parameters of your system.

**Where is the configuration file located?**

The location for this file varies depending upon the operating system you are using. To see the full path (including file) name for the configuration, after installing s2aiomulti, from a terminal window type:

`
s2aior
`
The path will be printed to the terminal window, and will look something like the following:

```
!!!!!!
The Configuration File is located at: 
/usr/local/lib/python3.5/dist-packages/s2aior/configuration/configuration.cfg 

!!!!!
```

The path will vary depending upon your operating system, and the sample shown is for Linux based system.


**Editing The Configuration File**

It is highly recommended that a copy of the configuration be made and saved, in case you need to restore the file to its original state.

The configuration file contains several configuration data sections. The only areas that need to be modified are the "board" sections. 

Up to 10 Arduino boards can be controlled by s2aiomulti, so the configuration file contains 10 board sections.

Here is a typical board section entry:

```
[board1]
board_id = 1
active = no
com_port = None
http_server_address = None
http_server_port = 50220
arduino_ip_address = None
arduino_ip_port = None
router_address = 127.0.0.1
router_port = 50208
```

Assuming you will be only using a USB cable for all of your Arduino boards, the only items you will need to modify are:

1. active
1. com_port

* **Configuration Items**
  *   **board_id**
    *         DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU.
  *   **active**
    * Set this field to 'yes' for each board that you wish to add to the system.
  *   **com_port**
    * If you are using a USB wired interface for you Arduino, set this field to the COM port that you normally use for this board. So for example, for Linux, this may contain: /dev/ttyACM0, or for Windows, it may be COM3.
If you are using a WiFi interface, set this field set to "None"
  *   **http_server_address**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU.   Each s2aiomulti Arduino server contains its own aiohttp server and this is its IP address. The default is set to 127.0.0.1, the localhost address.
  *   **http_server_port**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU.   Each s2aiomulti Arduino server contains its own aiohttp server and this is the IP port for the server. The value must be unique for each Arduino board.
  *   **arduino_ip_address**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU. This field is used if your Arduino board can be controlled through an Ethernet connection.
  *   **arduino_ip_port**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU. This field is used if your Arduino board can be controlled through an Ethernet connection.
  *   **router_address**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU. This is the IP Address of the s2aiomulti router's HTTP server.
  *   **router_port**
    * DO NOT MODIFY THIS VALUE, IT IS PRESET FOR YOU. This is the IP port of the s2aiomulti router's HTTP server.


You will need to edit a board section for each Arduino board you wish to add to the system. You should modify the board sections sequentially and not skip around. So if you have 3 boards, you should modify board sections 1, 2, and 3. 

**Arduino With WiFi Connection**

If you have an Arduino board that is using a WiFi connection, a typical entry make look something like:

```
[board3]
board_id = 3
active = no
com_port = None
http_server_address = 127.0.0.1
http_server_port = 50216
arduino_ip_address = 192.168.2.194
arduino_ip_port = 2000
router_address = 127.0.0.1
router_port = 50208
```

The com_port is set to none, and the Arduino IP address and port are specified.

Note: Future versions of s2aiomulti may include a GUI edtior for the routing map.