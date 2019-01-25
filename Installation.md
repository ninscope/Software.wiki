Processing 

## Windows 
1. Download and install Processing. https://processing.org/download/
2. Install G4P Library. Select from the menu Sketch->Import Library...->Add Library. Type into the Filter edit box "G4P". Select the library from Peter Lager and hit install.
3. Install the modified video library by downloading it from < link >. Extract the zip file and place the files in the folder "C:\Users\<username>\Documents\Processing". This folder is created after you run Processing. Restart Processing to activate the library. 
4. When you connect the DAQ with the correct firmware and with the correct modifications on the DAQ you have to install the cypress Serial to USB converter. In the device manager a USB device with the name NINscope will appear in the tree at "other devices". Right click NINScope and select "Update Driver Software...". Select " Browse my computer for driver software" in the next window. Then select "Let me pick from a......". Select "Show All Devices" and click on the "Next" button. Click on "Have Disk..". Browse to your folder with files you just downloaded. Select the "CypressSerial.inf" file and select the "USB to UART Adapter". Click Next. Click Yes to install even windows is not recommending it. A second Device will appear in the tree at "Other devices" with the name "Virtual Serial Port Device 00". Install the driver the same but don't select "USB to UART Adapter" but "USB Serial Port". A new device will appear at "Ports" with the name "USB Serial Port (COM##). Remember the number ## because you have to select this number in the drop down menu in the application.


## Linux
1. Download and install Processing. https://processing.org/download/
2. Install G4P Library. Select from the menu Sketch->Import Library...->Add Library. Type into the Filter edit box "G4P". Select the library from Peter Lager and hit install.
3. Install the modified video library by downloading it from < link >. Extract the zip file and place the files in the folder "/<username>/home/sketchbook/libraries". This folder is created after you run Processing. Restart Processing to activate the library.
4. Enter the following in a shell to load the module for the serial to USB convertor:

    _sudo modprobe usbserial vendor=0x04b4 product=0xf139_

    And give it permission to use it:

    _sudo chown <username> /dev/ttyUSB0_ 

