[ [Hardware](https://github.com/ninscope/Hardware/wiki) ]
[ [Firmware](https://github.com/ninscope/Firmware/wiki) ]
[ [Software](https://github.com/ninscope/Software/wiki) ]

### :floppy_disk: Data folder structure and data logs 

When one starts an acquisition a root folder is created with the current date. In this root folder a subfolder is created for every subsequent acquisition. The name of the subfolders is Rec_hh_mm_ss (where hh: hours, mm: minutes, ss: seconds). Inside this subfolder, for each connected scope another subfolder (listed as Scope1, or Scope2), or webcam (Behavior). The scope folder contain 8-bit grayscale numbered tiffs with minimal headers. The file LogData.csv is also stored and contains 6 columns (frame #, sample # collected from accelerometer, x acceleration, y acceleration, z acceleration, presence (1) or absence (0) of a stimulus). There is also a TimeStamp.csv file which contains 3 columns (name of device, frame #, timestamp (ms)). Finally, a notes files exists to which comments can be appended during acquisition. An additional file with settings can be saved from within the NINscope acquisition software to load previously used settings.