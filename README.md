## TRWP and ROMs

https://nokia-sdm660.github.io/

## Bootloader unlock

https://www.techmesto.com/guide-unlock-bootloader-nokia-android-phones/

The *Nokia USB Drivers*, the *Nokia Bootloader Unlock Tool* and the *Nokia Repartition Tool* require
Windows. I did everything in a Windows 10 VM on Linux with the USB device (the phone) redirected.

## Boot into TWRP

https://nokia-sdm660.github.io/#twrp-for-nokia-phones--temporary-boot-

`fastboot boot twrp.img`

## Install TWRP and your custom ROM

- Download Nokia repartition tool and select [3.5G S 1G V] button.( It will automatically resize your system & vendor partitions and directly boot in to universal twrp. )
- Type adb reboot bootloader
- Download my latest twrp builds from twrp official website or from my webpage
- type fastboot devices 
- Type fastboot boot twrp-xyz.img
- Your phone should boot in to latest twrp build and select swipe to allow modifications
- Select advance
- Select adb sideload
- Type adb sideload rom-xyz.zip
- adb reboot system

## Resources
- https://web.archive.org/web/20230704143437/https://raw.githubusercontent.com/RaghuVarma331/scripts/master/Nokia-SDM660/FIH.txt
- https://nokia-sdm660.github.io
- https://developer.android.com/studio/releases/platform-tools
- Nokia repartition tool - https://sourceforge.net/projects/drg-sprout/files/Nokia-Repartition-Tool/Nokia-Repartition-Tool.zip/download
