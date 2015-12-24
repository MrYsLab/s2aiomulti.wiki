Before starting _s2aior_, the s2aiomulti router, you must configure a routing map. A graphical board editor called s2aiobe is included to create the configuration file. 

This editor uses tkinter, so please make sure that it is installed as part of your Python distribution.

If you configured a map manually with a previous release of s2aiomulti, you will need to reconfigure using the editor.

To start the editor, open a terminal window and type:

`f
s2aiobe
`

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/s2aiobe.png)

To create an entry, select the board number from the drop down list. You should use sequential board number entries, starting with board number 1. 

Next set the board to active by select "yes" from the drop down list.

Then enter the connectivity information. If you are using a USB cable, enter the COM port for the board.
If you are using a wireless connection, fill in the IP address and Port number. It is assumed for wireless operation that you are using a device, such as the [WiFly](https://www.sparkfun.com/products/11048) module that converts TCP/IP to serial data. 

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/s2aiobe2.png)

You may only enter a COM port or an IP ADDRESS/PORT, not both. If you do, you will see the following error dialog box:

![](https://github.com/MrYsLab/s2aiomulti/blob/master/documentation/entryError.png)

When you have completed filling out the information for the selected board, click "Update Board Information". You may then select another board to configure.

When you are done configuring all boards, click "Save All Changes". 

An updated configuration file will be saved in the default configuration directory. The default directory is s2aior_boards located in your home directory.

That directory will contain both the latest configuration data and a backup of the previous data.

You may change the default location for the configuration directory and its files by supplying a command line option to s2aiobe. For example if you would like the configuration files to be located in C:\mystuff,
invoke s2aiobe as follows:

`s2aiobe -p C:\mystuff
`

This create an s2aio_boards directory in C:\mystuff


The s2aiomulti router, _s2aior_,will automatically create instances of the s2aiomulti Arduino server, _s2aios_,  for each Arduino board in your system. To configure the system properly, a configuration file needs to be edited with the detailed parameters of your system.

If you use this command line option, you will also have to start the router using the same option so that it can find the configuration file:

`
s2aior -p C:\mystuff
`
