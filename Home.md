# Welcome to the 6502/65C02 Emulator DevEnv wiki!

## Quick overview of em6502 ([em6502 Summary](https://github.com/justlostintime/em6502/wiki/Brief-Summary-of-em6502-65c02))

## NEW
### Version 1.2.4  - Mar 9, 2023
 - Installation package is available from [Installation repository PPA](https://github.com/justlostintime/ppa).<br>
 - Many updates and fixes have been made to improve the stability and usefulness of the package.
 - It now cleary requires Gambas 3.18 runtime. See bellow where to find this.
 - c library is now included for cc65, for use with the ctmon65 monitor.
 - a console machine has been defined which startes the emulator withing the current terminal
   `em6502 -c console` -  will start the tiny concurrent basic in the terminal.
 - Graphics device has been added to the device set, allowing 320X200 graphics, still a little rough
   but working on it.
 - VCF Badge emulator has been added for VCF-MW 12 6502 Badge by
    >> Hardware design by Lee Hart, Software design by Daryl Rictor
``
     em6502 -c badge6502
``
 . This will start the emulator loading the firmware and open the hex display.
![image](https://user-images.githubusercontent.com/2708327/224149272-715e9de1-b052-4652-b363-7c75cc86dd5d.png)

 - Added a number of different ways to debug assembler source code from listing files

### Version 1.1.21 - Sep 20,2022

 Ability to debug using Source code to set breakpoints and debug programs. 
 Some updates to the Concurrent tiny basic interpreter. Improved performance by 60%
 Added and fixed a few fun old time games.
 Fixed a number of bugs with the virtual cpu instruction set....Oh boy.
 Set the default interface to single screen again.
 Lots of fun with old time assembly programs!

Aug. 27 2022
 Gambas3 Updated the byte code set, versions 1.1.19 reverts the bytecode for stable releases of Gambas3 3.17.3 and before.

May 01 2022
 Updated Gambas3 Changed how GUI events are polled, you must update to the latest EM6502 as with the latest daily Gambas build
 the emulator stopped working, the latest em6502 is patched to bypass this.

 Now supporting 65C02 Instructions and provide XA assembler project info.

 Updated cli support -- does not crash anymore
 Added instruction level profiling, reporting the total cycle count for each line of assembler code. See the Profiling menu entry under the Debugging main menu.
 Added CLI interface such that from the command line it is possible to directly start any computer configuration.
 example:
```
  em6502 -c Default
```
# NOTE
The ~/6502 directory is created and contains the default config information.

# 6502/65C02 Emulator-DevEnv
This emulator's Development environment is written in Gambas3
you will need the latest gambas Daily build from gambas-daily PPA or 3.17 version.

## Adding this PPA to your system
You can update your system with this PPA by adding 
ppa:gambas-team/gambas-daily to your system's Software Sources. (Read about installing)
```
   sudo add-apt-repository ppa:gambas-team/gambas-daily
   sudo apt-get update
   
   sudo apt install gambas3

Then add this repository to get binary version of em6502
On New Releases of Debian/Mint/Ubuntu use

sudo -i
curl -s --compressed "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/KEY.gpg" | gpg --dearmor > /etc/apt/trusted.gpg.d/westwood-archive-key.gpg
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/gsh.list"
sudo apt update

On older Release of Debian/Mint/Ubuntu use

curl -s --compressed "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/KEY.gpg" | sudo apt-key add -
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/gsh.list"
sudo apt update
sudo apt install em6502
```
Everything one needs to develop 6502 applications\

Symbolic debugging, memory monitoring etc. Virtual device development support. Edit and assemble projects right in the IDE.

The emulator is written in pure gambas3, One of the most amazing open source projects. 
Thanks to the efforts of Benoît Minisini a most amazing developer.
The JIT built into Gambas3 is what allows such awesome speed!

It includes a portable system monitor and tiny basic.\
Both of which were modified slightly for this environment.\
Corsham Techologies, LLC 6502 monitor CTMON65\
CTMON65 rev 0.3\
09/20/2018 by Bob Applegate K2UT, bob@corshamtech.com\
Bob's Tiny BASIC v1.0.1
https://github.com/CorshamTech/6502-Tiny-BASIC.

Both of these were used as the default profile computer.

The basic and monitor have been modified and extended\
by me. Both are open sourced!\
It also provides emulators for SS-50 ct6502
Device Emulation  including the PIA  sd Ardiuno interface. and Serial monitor interface
for now.\
This environment will emulate a clock speed of about 3-4mhz at best on a 1.2ghz cpu
![6502emulator](https://user-images.githubusercontent.com/2708327/154165566-bbf2f34c-3fe9-420d-b196-e67cb7416e9c.png)

Will add more information soon
