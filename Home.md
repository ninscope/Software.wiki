[ [Hardware](https://github.com/ninscope/Hardware/wiki) ]
[ [Firmware](https://github.com/ninscope/Firmware/wiki) ]
[ [Software](https://github.com/ninscope/Software/wiki) ]

The files in the Software repository is a Processing sketch.

Please use the following instructions to install on [Windows](https://github.com/ninscope/Software/wiki#windows), [Linux](https://github.com/ninscope/Software/wiki#linux) and [Mac](https://github.com/ninscope/Software/wiki#mac).

To learn more about how to use the software go to the [Software usage](https://github.com/ninscope/Software/wiki/Software-Usage) page.

To learn more about how data is logged go to the [Data collection](https://github.com/ninscope/Software/wiki/Data-collection) page.

# Linux
- Download Processing from the website https://processing.org/download/.
- Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
- Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
- Extract this to the processing libraries folder. (Location: /home/\<username\>/sketchbook/libraries)
- Run the following command to load the driver for the serial port:

_sudo modprobe usbserial vendor=0x04b4 product=0xf139_

- Run the following command to grant processing permission to connect to the serial port. 
( \<username\> = your linux username)

_sudo chown \<username\> /dev/ttyUSB0_


# Mac
Note that cameras have to be selected from a numbered list instead of by name as in Linux or under Windows since all video devices (including internal webcams) are detected as an enumerated list.

- Download Processing from the website https://processing.org/download/.
- Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
- Extract this to the Processing library folder. This folder will be generated after running Processing once.
 ( Location: /Users/\<username>\/Documents/Processing/libraries )
- Restart Processing.
- Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
- Copy the NINscope folder from Github and start the NINscope sketch inside the folder.

# Windows
- Download Processing from the website https://processing.org/download/.
- Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
- Extract this to the Processing library folder. This folder will be generated after running Processing once.
- Restart Processing.
- Install the G4P library. (Processing Menu: Sketch > Import Library... > Add Library...)
- Copy the NINscope folder from Github and start the NINscope sketch inside the folder.
- Download de serial port drivers from Github https://github.com/ninscope/Software/blob/master/WinDriver.zip .
- Connect the DAQ with your computer.
-  :warning: *Windows 10 will install the drivers automatically. If you are using windows 7 follow the steps below.* 
- In the device manager a USB device with the name NINscope will appear in the tree under "Other devices". 
- Right click NINscope and select "Update Driver Software...". 
- Select " Browse my computer for driver software" in the next window.
- Then select "Let me pick from a......". 
- Select "Show All Devices" and click on the "Next" button. 
- Click on "Have Disk..". Browse to your folder with the files you just downloaded. 
- Select the "CypressSerial.inf" file and select "USB to UART Adapter". Click Next.
- Click Yes to install even if Windows is not recommending it. 
- A second Device will appear in the tree under "Other devices" named "Virtual Serial Port Device 00". 
- This time install the driver the same but don't select "USB to UART Adapter" but "USB Serial Port". 
- A new device will appear under "Ports" with the name "USB Serial Port (COM##). 
- Remember the number ## because you have to select it in the drop down menu of the application.


***
