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

* **Configuration Items**
  *   **board_id**
  *   **active**
  *   **com_port**
  *   **http_server_address**
  *   **http_server_port**
  *   **arduino_ip_address**
  *   **arduino_ip_port**
  *   **router_address**
  *   **router_port**


You will need to edit a board section for each Arduino board you wish to add to the system. You should modify the board sections sequentially and not skip around. So if you have 3 boards, you should modify board sections 1, 2, and 3. 