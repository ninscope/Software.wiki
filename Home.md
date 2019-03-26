The files in the Software repository is a Processing sketch.
Please use the following instructions to install on Windows, Linux and MacOSX.

# Windows
- Download Processing from the website https://processing.org/download/.
- Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
- Extract this to the processing library folder. This folder will be generated after running processing once.
- Restart Processing.
- Install the G4P library. ( Menu: Sketch->Import Library... -> Add Library...)
- Copy the NINscope folder from the github and start the NINscope sketch inside the folder.
- Download de serial port drivers from the github
- Connect the DAQ with your computer.

# Linux
- Download Processing from the website https://processing.org/download/.
- Install the G4P library.
- Download the video library for NINscope https://scope.nin.knaw.nl/video.zip.
- Extract this to the processing library folder.
- Run the following command to load the driver for the serial port

_sudo modprobe usbserial vendor=0x04b4 product=0xf139_
- Run the following command to give processing permission to connect to the serial port. 
( <user> = your linux username)

_sudo chown <user> /dev/ttyUSB0_


# Mac

Note that cameras have to be selected from a numbered list instead of by name as in Linux or under Windows since all video devices (including internal webcams) are detected as an enumerated list.

- Download Processing from the website https://processing.org/download/.
- Install the G4P library.
-