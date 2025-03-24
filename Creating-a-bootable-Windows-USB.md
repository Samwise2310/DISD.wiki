1. Download the Windows ISO
2. Mounting the ISO: Right click on the ISO and choose 'Mount' _(Let's assume the ISO mounted as drive letter D:)_
3. Prepare the USB Drive: Use a USB flash drive (at least 16GB) and format it as FAT32. _(Let's assume it's drive letter E:)_

# Create the Bootable USB:
### To copy the files and create a bootable USB
1. Open Command Prompt as Administrator and run the following commands: <br>
`robocopy D: E: /s /max:3800000000` <br>
_Where drive "D:" is the source image and drive "E:" is the destination USB drive. (Note: max is 38 followed by 8 zeros)_
2. `DISM /Split-Image /ImageFile:D:\sources\install.wim /SWMFile:E:\sources\install.swm /FileSize:3800` <br>
_(Note: This step will take a while and won't show any progress on the console. You can pull up the Task Manager and go to the 'Performance' tab and you will see the usage for your drive E: should be very high until the process is finished.)_

