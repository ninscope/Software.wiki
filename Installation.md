[ [Hardware](https://github.com/ninscope/Hardware/wiki) ]
[ [Firmware](https://github.com/ninscope/Firmware/wiki) ]
[ [Software](https://github.com/ninscope/Software/wiki) ]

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

8. Clone or download the NINscope folder from Github and start the NINScope.pde sketch inside the folder.

# Mac
Note that cameras have to be selected from a numbered list instead of by name as in Linux or under Windows since all video devices (including internal webcams) are detected as an enumerated list.

1. Download Processing from the website https://processing.org/download/.
2. Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
3. Extract this to the Processing library folder. This folder will be generated after running Processing once.
 ( Location: /Users/\<username>\/Documents/Processing/libraries )
4. Restart Processing.
5. Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
6. Connect the DAQ to your computer using the USB cable.
7. Clone or download the NINscope folder from Github and start the NINScope.pde sketch inside the folder.

# Windows
1. Download Processing from the website https://processing.org/download/ and install.
2. Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
3. Extract this to the Processing library folder. Note that this folder will be generated in the Processing folder located in 'My Documents' the first time Processing is run.
4. Restart Processing.
5. Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
6. Clone or download the NINscope folder from Github and start the NINScope.pde sketch inside the folder.
7. :warning: *Windows 10 will install the drivers automatically after connecting the DAQ to your computer using a USB cable. Check in the Device Manager to see what COM port ## corresponds to NINscope. If you are using Windows 7 follow the steps below.* 
8. Download and extract the serial port drivers from Github https://github.com/ninscope/Software/blob/master/WinDriver.zip .
9. Connect the DAQ to your computer using the USB cable.
10. Open Windows Device Manager.
11. A USB device with the name NINscope will appear in the tree under "Other devices". 
12. Right click NINscope and select "Update Driver Software...". 
13. Select "Browse my computer for driver software" in the next window.
14. Then select "Let me pick from a......". 
15. Select "Show All Devices" and click on the "Next" button. 
16. Click on "Have Disk..". Browse to your folder with the files you just downloaded. 
17. Select the "CypressSerial.inf" file and select "USB to UART Adapter". Click Next.
18. Click Yes to install even if Windows is not recommending it. 
19. A second Device will appear in the tree under "Other devices" named "Virtual Serial Port Device 00". 
20. This time install the driver the same but don't select "USB to UART Adapter" but "USB Serial Port". 
21. A new device will appear under "Ports" with the name "USB Serial Port (COM##). 
22. Remember the number COM port ## because you have to select it in the drop down menu of the application.


***