 [Hardware](https://github.com/ninscope/Hardware/) -
 [Firmware](https://github.com/ninscope/Firmware/wiki/NINscope-firmware) -
[Software](https://github.com/ninscope/Software/wiki/NINscope-Software) 


Please use the following instructions to install on [Windows](https://github.com/ninscope/Software/wiki/Software-installation#windows), [Linux](https://github.com/ninscope/Software/wiki/Software-installation#linux) and [Mac](https://github.com/ninscope/Software/wiki/Software-installation#mac).

To learn more about how to use the software go to the [Acquisition Software](https://github.com/ninscope/Software/wiki/Acquisition-Software) page.

To learn more about how data is logged go to the [Info about data logging](https://github.com/ninscope/Software/wiki/info-about-data-logging) page.

## Acquisition Software

### Start software and connect a NINscope 

The software is written in the Processing language and you can open and run a Processing "sketch" to operate NINscope after you have followed the instruction for software installation. You can also compile the sketch in Processing to create a standalone executable. The video below shows the opening of the sketch, a connection being made with a connected miniscope and the camera controls that can be set. 

[![NINscope control software panning](https://img.youtube.com/vi/Q2-njqD600E/0.jpg)](https://www.youtube.com/watch?v=Q2-njqD600E)

### Turn on / off the accelerometer and display x,y,z channels

The accelerometer is turned on or off in the software and the x,y,z channels are displayed 'realtime' in the GUI. The accelerometer data is logged to disk in a file named LogData.csv.

[![NINscope control software panning](https://img.youtube.com/vi/TPmDy2z_TzU/0.jpg)](https://www.youtube.com/watch?v=TPmDy2z_TzU)


### Expand NINscope acquisition window, translate field-of-view and view pixel histogram 

In the main control panel of NINscope acquisition software one can choose to display the connected miniscope in an expanded window. Once this window opens a cursor in a box at the bottom center of the window can be moved around to shift the field-of-view. This feature is useful if one wants to move away from blood vessels or shift the field to a region with more activity. There is also a check box to display a 'real-time' histogram of pixel intensity values.

[![NINscope control software panning](https://img.youtube.com/vi/5jVQCcMj_a8/0.jpg)](https://www.youtube.com/watch?v=5jVQCcMj_a8)

### Settings panel

The settings panel is used to set the optogenetic stimulation parameters, let the NINscope wait for an active high trigger to record a set number of frames, or have NINscope collect a predefined number of frames without waiting for a trigger. If the trigger input is checked, NINscope will be waiting for an incoming 3.3V active high trigger that starts the acquisition (the manual acquisition button will disappear from the main GUI). Check the auto button for automatic stimulus. The stimulus will start after every recording with a delay set at "start delay". 

:warning: Please check the maximum current of the LED before setting the current. Combinations of resistance of the cable , the current of the excitation LED and the current of the stimulus LED may result in a voltage drop on the image sensor and will give visible lines in recordings.

[![NINscope control software panning](https://img.youtube.com/vi/tKePWgOxTAk/0.jpg)](https://www.youtube.com/watch?v=tKePWgOxTAk)

### Detecting connected NINscopes

In the main window there is a 'Detect' button. This button serves to determine which NINscope is connected to which serial port. Hitting the button will let the indicator/tracking LED on top of the NINscope blink a number of  times. This is useful when two scopes are connected and one has to determine which scope is connected to which serial port.

[![NINscope control software panning](https://img.youtube.com/vi/l69TjeD-5yI/0.jpg)](https://www.youtube.com/watch?v=l69TjeD-5yI)

### Example of NINscope use with 2 NINscopes, 1 webcam

Below an example of a recording in which 2 NINscopes were mounted, the accelerometer was switched on and the webcam connected.

[![NINscope control software panning](https://img.youtube.com/vi/vYXVKK3ltAo/0.jpg)](https://www.youtube.com/watch?v=vYXVKK3ltAo)

## Data logging

### :floppy_disk: Data folder structure and data logs 

When one starts data acquisition, a root folder is created with the current date. In this root folder, a subfolder is created for every subsequent acquisition. The name of the subfolder is Rec_hh_mm_ss (where hh: hours, mm: minutes, ss: seconds). Inside this subfolder, for each connected scope another subfolder is created (listed as Scope1, or Scope2, or webcam (Behavior)). The scope folder contains 8-bit grayscale numbered tiffs with minimal headers. The file LogData.csv is also stored and contains 6 columns (frame #, sample # collected from accelerometer, x acceleration, y acceleration, z acceleration, presence (1) or absence (0) of optogenetic stimulation). There is also a TimeStamp.csv file that contains 3 columns (name of device, frame #, timestamp (ms)). Finally, a notes files exists to which comments can be appended during acquisition. An additional file with settings can be saved from within the NINscope acquisition software to load previously used settings.
