## Prerequisites

* A maestro-e220-unit, with [this](https://github.com/ioEYE/ioeye-maestro-e220/blob/master/maestro-e220-v220RC10-G-13042017.bin) image flashed.   
* The maestro-e220-unit must be pingable and sshable over 192.168.1.1.   
  Following are two possibilities     
    
  * If the maestro-e220-unit is connected with a linux-machine, then all tools are already available on the linux-machine.   
  * If the maestro-e220 unit is connected with a windows-machine, then kindly install git-for-windows on the windows-machine, to provide all tools like **ssh** etc.  
* From now on, we work on the linux-machine/windows-machine.     
  
  Whenever we want to visit the maestro-e220-unit, we run the following on the linux-machine/windows-machine   
                                          
  **ssh root@192.168.1.1**


## Provisioning Details

* **Provisioning-Id** 
 
  MAC-Address of interface **eth0.2** in small-letters, as displayed by running the command **ifconfig** on the maestro-e220-unit.

* **Provisioning-Activation-Key**

  **test**

* **Provisioning via SMS**

  Not required

## Installing the binary on maestro-e220-unit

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


   Do **Restart Client**
