## Console access to Cisco MLS ##

-Plug serial console cable (light blue) into USB port on Workstation

-Open Device Manager to see what COM port it is using

-Open Putty on Workstation

-Open the connection tab then fill out the serial section as needed for the particular instance.
 
(for Lab 4-1 we set the connection line to the COM port we found earlier, 9600 bits per second, 8 data bits, parity set to none, stop bits set to 1, and lastly flow control set to none)

-Open the session tab and change the serial line to the correct COM port

## Clear configuration from Cisco Catalyst
 
-If setup wizard pops up select no

-Enter privileged mode

-Run the `write erase` command (this erases the NVRAM file system)

-Confirm that you want to erase all files

-Run the `reload command` followed by `no` when prompted

-Reboot the switch and once again say no to the wizard.
