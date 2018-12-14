Welcome to the ArmTOS wiki!

## What is ArmTOS?
ARM is a re-implementation of an Atari TOS like OS on ARM based systems.  At first it will start with some Hardware drivers and handling code with a 68020 emulator to boot and run a modified EmuTOS on ARM computers using the BCM2835/BCM2836/BCM2837 SoC, as used in the Raspberry Pi.   For simplicity sake I am only worried about getting the BCM2835 version (Pi models Zero/A/B/A+/B+) working until enough of the MiNT implementation runs native on the ARM in order to ease the addition of SMP support for the multi core CPU's.

Over time more and more of the OS will be either re-implemented or ported to run native on the ARM.  This will provide performance improvements to the system as it is done.  This will take some time, and be a slow process.  Though I have finally gotten myself to the point of spending enough time in Linux on the RPi to get some work towards this goal done.

***

## RoadMap, For now, up to v00.01:

It is likely to be months before v00.01 is reached.

PreAlpha0 : Get basic support for USB Keyboard/Mouse, SD-Card and framebuffer video working to usable.

PreAlpha1 : Get the 68020 emulation working.

PreAlpha2 : Get EmuTOS to boot, with FAT32 SD card support.

v00.01-Alpha : Once EmuTOS is able to run a few GEM based programs we are here.