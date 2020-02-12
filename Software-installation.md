 [Hardware](https://github.com/ninscope/Hardware/) -
 [Firmware](https://github.com/ninscope/Firmware/wiki/NINscope-firmware-wiki) -
[Software](https://github.com/ninscope/Software/wiki/NINscope-Software-Wiki) 

Please use the following instructions to install on [Windows](https://github.com/ninscope/Software/wiki/Installation#windows), [Linux](https://github.com/ninscope/Software/wiki/Installation#linux) and [Mac](https://github.com/ninscope/Software/wiki/Installation#mac).

For computer requirements check [here](https://github.com/ninscope/Hardware#computer-requirements).

# Linux
1. Download Processing from the website https://processing.org/download/.
2. Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
3. Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
4. Extract this to the processing libraries folder. (Location: /home/\<username\>/sketchbook/libraries)
5. Connect the DAQ to your computer using the USB cable.
6. Run the following command to load the driver for the serial port:

_sudo modprobe usbserial vendor=0x04b4 product=0xf139_

7. Run the following command to grant processing permission to connect to the serial port. 
( \<username\> = your linux username)

_sudo chown \<username\> /dev/ttyUSB0_

8. Clone or download the NINscope folder from Github (https://github.com/ninscope/Software) and start the NINScope.pde sketch inside the folder.

# Mac
Note that cameras have to be selected from a numbered list instead of by name as in Linux or under Windows since all video devices (including internal webcams) are detected as an enumerated list.

1. Download Processing from the website https://processing.org/download/.
2. Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
3. Extract this to the Processing library folder. This folder will be generated after running Processing once.
 ( Location: /Users/\<username>\/Documents/Processing/libraries )
4. Restart Processing.
5. Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
6. Connect the DAQ to your computer using the USB cable.
7. Clone or download the NINscope folder from Github (https://github.com/ninscope/Software) and start the NINScope.pde sketch inside the folder.

# Windows

⚠️ For **Windows 7** follow all steps, for **Windows 10** start at step 15. 
1. Connect the DAQ to your computer using the USB cable.
2. Open Windows Device Manager.
3. A USB device with the name NINscope will appear in the tree under "Other devices". 
4. Right click NINscope and select "Update Driver Software...". 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/UpdateDriverNINscope.png)

5. Select "Browse my computer for driver software" in the next window.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/BrowseForDrivers.png)

6. Then select "Let me pick from a......". 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/LetmePick.png)

7. Select "Show All Devices" and click on the "Next" button. 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/ShowAll.png)

8. Click on "Have Disk..". Browse to the folder containing the driver files. You can download these here: https://github.com/ninscope/Software/blob/master/WinDriver.zip and extract them to a local folder.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/HaveDisk.png)

9. Select the "CypressSerial.inf" file and select "USB to UART Adapter". Click Next.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/LocateFile.png)

10. Click Yes to install even if Windows is not recommending it. 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/NotRecommended.png)

11. A second Device will appear in the tree under "Other devices" named "Virtual Serial Port Device 00". 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/VirtualDevice00.png)

12. This time install the driver the same but don't select "USB to UART Adapter" but "USB Serial Port". 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/USB-Serial-Port.png)

13. A new device will appear under "Ports" with the name "USB Serial Port (COM##). 

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/07/USBSerialPort.png)

14. Remember the COM port # because you have to select it in the drop down menu of the application.

Once driver installation is complete on Windows 7 proceed with the following steps. 
If you use **Windows 10** start below:

15. Download Processing from the website https://processing.org/download/ and install.
16. Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
17. Extract this to the Processing library folder. Note that a Video folder will be generated in the Processing folder located in 'My Documents' the first time Processing is run. *This folder needs to be overwritten with the downloaded Video library folder.*
18. Restart Processing.
19. Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
20. Clone or download the NINscope folder from Github (https://github.com/ninscope/Software) and start the NINScope.pde sketch inside the folder after connecting NINscope to the DAQ box and the DAQ box to your computer.

**We recommend turning off Windows 10 Real-Time protection as it causes a slow loading of the GUI**





***