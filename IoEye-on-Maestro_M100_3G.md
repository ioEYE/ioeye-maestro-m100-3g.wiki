## Prerequisites

* A maestro-m100-3g-unit.       

* A windows-machine, with Developer-Studio (http://updatesite.sierrawireless.com/developerStudio3/installer/OpenATAFOnlineInstaller_v2.4.exe) installed.    

  Follow [this](https://github.com/ioEYE/ioeye-maestro-m100-3g/wiki/Installation-Screens-for-Developer-Studio-on-Windows), showing the installation-screens-workflow.    

* A usb-cable for connecting the maestro-m100-3g-unit with the windows-machine.


## Provisioning Details

* **Provisioning-Id** 
 
  IMEI-number (as printed on the back of the maestro-m100-3g-unit).

* **Provisioning-Activation-Key**

  Any key would do.

* **Provisioning via SMS**

  Required.   

  **Please note, that for maestro-m100-3g, the provisioning-step MUST be done after the binary has been installed, and the binary is running. The step is done when creating the device on ioEYE. Devices > + Gateway Wizard**

## Installing the binary on maestro-e220-unit

1. Get the latest binary from https://github.com/ioEYE/ioeye-maestro-m100-3g

   If the SIM is to be used in 2G-mode, install the binary with -2g in its name, else if the SIM is to be used in 3G-mode, install the binary with -3g in its name.


2. Flash it onto the maestro-m100-3g-unit, by following the following steps ::

   * Connect the USB-cable between the windows-machine and maestro-m100-3g-unit.
   * Open developer studio on windows-machine.
   * Go to Target-Management perspective.To open Target Management window: **Window > Perspective > Open Perspective > Other > Target Management**
   * Click Refresh Port List 
   * Select the serial/usb port (checkbox) on which the device is connected.
   * Click "Open the Port". This will open the serial/usb port for communication with the device.
   * Click Download (Download is under Advanced action tab). Select all file types in the file explorer instead of *.dwl to list the ioeye binary file. Select the file and upload the ioeye binary you had downloaded to the device.

3. Run the following command in developer-studio console ("Console View" is under Devices > Open View > Console View) :

   **at+wopen=1**

4. If diagnostic-logging is to be seen for the maestro-m100-3g-unit, do not remove the USB-cable, and open the **Traces** window, and ensure that Level-4 is selected.

## Updating the binary (when there is already older binary)

1. Run the following in developer-studio console

   **at+wopen=0**

2. Ensure that the following returns 0

   **at+wopen?**

3. Download the binary

4. Run the following

   **at+wopen=1**


## Post-Steps

Once the device comes online, fill in the following parameters, and restart whenever mentioned


1. **NUM_PORTS_IN_USE**

   Initially **0**    
   Change it to **1**

   Do **Restart Client**


2. **PORT_1_TYPE**

   Initially empty.      
   Leave this as it is, as Modbus-TCP is not supported on this device.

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


5. **PORT_1_SERIAL_DELIMITER**

   Initially empty.

   * If the end-device works over Modbus-RTU, leave the field empty.     
   * If the end-device works over a protocol that responds via a delimiter, fill in the decimal-value of the
delimiter-value. For example, if the command-response is of the type 01020D0A, this
field should be set to **10** (decimal equivalent of 0A).


6. **MAX_SECONDS_FOR_GPS_GSM_TIME_SYNC**

   Initially **0**

   Enter a large enough value, so that the time-sync can happen within that period via GPS/GSM. A value of **900** should be a reasonable value anywhere in the world.

   Do **Restart Client**


