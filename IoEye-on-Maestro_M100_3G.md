## Prerequisites

* A maestro-m100-3g-unit.    
* A windows-machine, with Developer-Studio (http://updatesite.sierrawireless.com/developerStudio3/installer/OpenATAFOnlineInstaller_v2.4.exe) installed   
* A usb-cable for connecting the maestro-m100-3g-unit with the windows-machine.


## Provisioning Details

* **Provisioning-Id** 
 
  IMEI-number (as printed on the back of the maestro-m100-3g-unit).

* **Provisioning-Activation-Key**

  Any key would do.

* **Provisioning via SMS**

  Required.   

  **Please note, that for maestro-m100-3g, the provisioning-step MUST be done after the binary has been installed, and the binary is running.**

## Installing the binary on maestro-e220-unit

1. Get the latest binary from https://github.com/ioEYE/ioeye-maestro-m100-3g

   If the SIM is to be used in 2G-mode, install the binary with -2g in its name, else if the SIM is to be used in 3G-mode, install the binary with -3g in its name.


2. Flash it onto the maestro-m100-3g-unit, by following the following steps ::

   * Connect the USB-cable between the windows-machine and maestro-m100-3g-unit.
   * Open developer studio on windows-machine.
   * Go to Target-Management perspective.
   * Open Port.
   * Download.

3. Run the following command in developer-studio console ::

   **at+wopen=1**

4. If diagnostic-logging is to be seen for the maestro-m100-3g-unit, do not remove the USB-cable, and open the **Traces** window, and ensure that Level-4 is selected.

# Updating the binary (when there is already older binary)

1. Run the following in developer-studio console

   **at+wopen=0**

2. Ensure that the following returns 0

   **at+wopen?**

3. Download the binary

4. Run the following

   **at+wopen=1**

1. On the base-machine (linux/windows), run the following command if doing for first time
 
   **git clone git@github.com:ioEYE/ioeye-maestro-e220.git**   
   **cd ioeye-maestro-e220**     

   If this is the second time onwards, then run the following commands   
              
   **cd ioeye-maestro-e220**         
   **git pull**

2. On the base-machine (linux/windows), run the following command

   **ls -lrth ioeye_maestro-e220_***

   This command would display the latest binary to be installed.      
   At the time of writing this, the file name is **ioeye_maestro-e220_11.9.0_11.9.0**

   So, run the following command ::

   **sh rc10-setup.sh ioeye_maestro-e220_11.9.0_11.9.0**       

3. Once step 2. completes, reboot the maestro-e220-unit.

4. Upon reboot, run

   **tail -f /home/sensegrow/instamsg.log**   

   Running logs should be seen by the use of tail command.


## Post-Steps

Once the device comes online, fill in the following parameters, and restart whenever mentioned


1. **NUM_PORTS_IN_USE**

   Initially **0**    
   Change it to **1**

   Do **Restart Client**


2. **PORT_1_TYPE**

   Initially empty.

   * If the end-device works over Modbus-RTU, leave the field empty.     
   * If the end-device works over Modbus-TCP, fill **wifi** in this field.        
   * If the end-device works over a protocol that responds via a delimiter, leave the field empty.

3. **PORT_1_COMMANDS**

   Initially empty.    
   Fill in comma-separated stringified-hex commands to be fired on serial-port.


4. **PORT_1_SERIAL_PARAMS**

   Initially empty.

   This specifies the baud-rate etc. of serial-port, over which all communication will occur.

   The format is ::   
   **baud,parity,odd-parity,chars,blocking,two-stop-bits,hw-control**

   For example, some value-examples ::

   9600 baud,   8 bit, no-parity,   1 stop-bit    =>    **9600,0,0,8,1,0,0**            
   115200 baud, 7 bit, even-parity, 2 stop-bits   =>    **115200,1,0,7,1,1,0**            
   384000 baud, 8 bit, odd-parity,  1 stop-bit    =>    **384000,1,1,8,1,0,0**                    


   * If the end-device works over Modbus-RTU, fill the field as described above.     
   * If the end-device works over Modbus-TCP, leave the field empty.        
   * If the end-device works over a protocol that responds via a delimiter, fill the field as described above.


5. **PORT_1_SERIAL_DELIMITER**

   Initially empty.

   * If the end-device works over Modbus-RTU, leave the field empty.     
   * If the end-device works over Modbus-TCP, leave the field empty.        
   * If the end-device works over a protocol that responds via a delimiter, fill in the decimal-value of the
delimiter-value. For example, if the command-response is of the type 01020D0A, this
field should be set to **10** (decimal equivalent of 0A).


6. MAX_SECONDS_FOR_GPS_GSM_TIME_SYNC

   Initially **0**

   Enter a large enough value, so that the time-sync can happen within that period via GPS/GSM. A value of **900** should be a reasonable value anywhere in the world.

   Do **Restart Client**


