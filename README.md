## Overview/Introduction
I wanted an updatable BIOS on my old thinkpad. I also wanted to be able to upgrade some of the components like CPU and Network card which cannot be done with a stock BIOS. 
## Project Details

#### Disasemble Laptop
#### Backup and flash bios
#### Configure and compile rom
#### Flash new rom to board and test. 

## Technical Deep Dive
To begin I had to completely dissasemble the thinkpad in order to remove the main board. Once I had the board out I used a CH341A to backup the board's bios. It's recommeneded to take several backup pulls from the chip then use checksums or the diff command to ensure they are all exactly the same. If the backup files differ it means that the programmer isn't sitting on the chip correctly. It also ensures that you have a working backup file. 

I then downloaded the most recently updated official bios file. Coreboot uses parts of the bios that it will replace when it is built. In order for the board to work optimally it is recommended to update the bios before flashing. I flashed the updated bios on the chip. I put the screen, keyboard CMOS and power supply back on the computer to boot it and make sure that the bios update was successful.

I stripped the it back down to the board and backed up the bios three times again. When I checked them against each other there was no difference so I knew that the clip was sitting correctly. 

Next I configured and compiled the coreboot.bin file and flashed it to the board. I again partially reassembled the machine to test that the flash was successful. I then reassembled the whole machine.

## Challenges and Solutions
Most sources recommended updating the bios before disassembly. I didn't do this because I was on linux and the most common way of updating the bios requires windows. There is a way to update the bios without flashing the board, it involves cloning the update iso file to a disk and booting from that. 
Finding the updated bios file was also a difficulty but I was able to locate one on the internet archive. 
Another challenge that I ran into was that the drive I was using before I flashed no longer booted after flashing. Aparently this had something to do with SeaBios using a legacy boot system while the previous bios had used UEFI.  

## Lessons Learned
This was my first time ever exterally flashing anything. I've corebooted other machines before but it was always internally. I learned how to use a usb programmer and backup/flash boards and bios chips. 
## Improvements and Future Work
I wanted to nueter the Intel Management Engine but I couldn't find a working version of IMEcleaner. I also tried to add a custom splash screen on boot but I must have formatted it wrong because I just get a black screen currently. 
I would also like to upgrade the Wifi card and the CPU in the future. The current Wifi card doesn't support WPA3 so I want to upgrade to one that does now that the whitelist is removed. I would also like to upgrade to a four core Ivy Bridge i7 processor now that I can use CPUs from that generation. 