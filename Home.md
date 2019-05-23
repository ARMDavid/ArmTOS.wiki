Welcome to the ArmTOS wiki!

## What is ArmTOS?

ARMTOS is pretty much exactly what its name implies, an ARM based Operating System that is API compatible with Atari TOS, and shares many similarities with Atari TOS.

As for the structure of the system, it is largely based on the structure of TOS, with a bit more modularity in mind.   With traditional Atari TOS we have:

*BIOS
* XBIOS
* GEMDOS/MiNT
* VDI
* VDI Drivers
* AES
* DeskTop
* Desk Accessories

With ARMTOS the structure is (incomplete section):

* Core, Provides the core memory management and task switching functions, used by everything else, and manages drivers.
* DISKBIOS, Takes care of low level (BIOS/XBIOS) block mass storage operations.
* CONBIOS, Takes care of BIOS/XBIOS level Console Input/OUTPUT.
* TIMEBIOS, BIOS Level time keeping.
* SCREENBIOS, XBIOS level screen operations.
* MOUSEBIOS, XBIOS level mouse functions.
* SOUNDBIOS, XBIOS level sound functions.
* DMABIOS, XBIOS DMA functions.
* BIOSUTIL, BIOS/XBIOS Utility functions.
* DOSFILE, File and directory related functions of GEMDOS.
* DOSCON, Console related functions of GEMDOS.
* DOSTIME, Date/Time related functions of GEMDOS.
* DOSMEM, GEMDOS memory management functions.
* DOSPROC, Process management functions.
* DOSUTIL, Various support functionality of GEMDOS.
* VDISCREEN, VDI Screen management functions.
* VDIVECT, VDI vector functions.
* VDIRAST, VDI Raster based functions.

The above list is far from complete, it is just a quick overview, and a work in progress.

***

## RoadMap, For now, up to v0.1.0 (PreAlpha):

It is likely to be months before v0.1.0 is reached.

DONE: 0.0.0 : Get basic support for USB Keyboard/Mouse, SD-Card and framebuffer video working to usable, have a usable USB Mass Storage device and filesystem support.

DONE: 0.0.1 : Get far enough to run some GEM based applications compiled for ARM big endian.  This includes a usable amount of the VDI, AES, GEMDOS, and BIOS being implemented.

WIP : 0.0.2: Get far enough to be fully self hosting for development.   This includes a good assembler, a good AHCC syntax compatible C compiler targeting ARM (BE and LE).

v0.1.0: Have a complete core system (minus networking), in pre alpha state.  Also want to have enough applications to make it worth testing.