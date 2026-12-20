# Canon CanoScan LiDE 25
Software mirror for Canon CanoScan LiDE 25 scanner.
> It was made to preserve the software for an obsolete, yet completely functional scanner.
> I am not an author of any drivers provided there. Their original version can be downloaded from official Canon website, for now at least.

## Requirements:
Technical specification of the device can be read in the included manual `.pdf` file. 
The most important part is you have to be aware of is connection with PC. Scanner doesn't use external power connector, so its only way of connection with computer is through <ins>USB Type B standard plug</ins> (the almost square-like one). 

Make sure the cable is **short and decent quality** (preferably no longer than 20cm/8"). Those scanners are known to pack weird communication issues and it is better to avoid them that way. If your cable is too short, simple USB Male to USB Female connectors are a viable option not causing connections issues. Take this paragraph with a grain of salt, because I have to officially confirm the technical issue.

# Installation Guides:
The following software will be referred as: 
- *Toolbox* - original: `CanoScan Toolbox` 
- *Driver* - the file you download for your specific device, with a starting name of `lide25`

## [1] Windows:
1. Download appropriate set of files for your system (Toolbox & Driver). Connect the scanner via USB Type B plug.
2. Place Driver in a suitable, secure location and double click it
3. Enter the newly created folder and double click `SetupSG.exe` file. If it closes, you encounter error or you use unsupported Windows version, use a software such as 7Zip and extract the `SetupSG.exe` file through the contet menu.
4. [ONLY IF YOU HAD A PROBLEM IN STEP 3]. Go to the newly extracted folder and search for a file with `.inf` extension. Right click on it and click "Install" in the context menu. If the operation succeeded, you are going to be granted with a notification about success.
5. Install Toolbox software. If it crashes - turn on compatibility mode.
6. Restart the PC. Check in the Device Manager if the Scanner is recognized properly.
7. Run the Toolbox software, check if the scanner is visible and if you can use it to scan with default settings.
8. Continue using Toolbox or search for other TWAIN compatible software such as [NAPS2](https://www.naps2.com/).
### Troubleshooting:
1. On newer or unsupported Windows versions the scanner may not always or completely work.
2. Even if your version of Windows is supported, it is known that versions other than 32bit may not be functional and your device may not be detected in scanner software.
3. When you try to scan but you get errors, try to add `C:\Windows\twain_32\CNQL25` to your system environmental variables (`PATH`)

## [2] Mac OS X:
1. Refer to the Windows part, your way should be similar. I do not currently posses any OS X compatible device to prepare a guide for OS X. You have to work it out on you own.

## Troubleshooting:
1. Refer to a point ***[4] UNIX-like (Others)*** if the official route wasn't successful for you.

## [3] UNIX-like (Linux):
1. Driver support for Linux is covered by SANE backend, `sane-plustek` to be precise. It is responsible for scanner drivers under your system. If you don't know if you have them installed run a command: `sane-find-scanner`. Your distro is most likely to come with it built in, but if it didn't, you can get them from [there](http://www.sane-project.org/source.html)
2. Download a SANE Frontend for your liking - graphical interface connected to a driver to make your experience pleasurable. Different flavors of frontends can be accessed from [this](http://www.sane-project.org/sane-frontends.html) site.
3. Some of distros and desktop environments setups already have some sort of built-in scanner software (e.g *Document Scanner* program for GNOME DE).


### Troubleshooting:
1. If none of the frontends works with your device, my last suggestion is `XSane` as in my case it was the only piece of software that worked flawlessly.
2. If none of your frontends work with your device, it is also a good idea to try different distro from a Live CD USB - preferably something with proper program built-in such as: [Lubuntu](https://lubuntu.me/) (this one comes with XSane) 

## [4] UNIX-like (Other):
1. If you happen to use other UNIX-like operating systems, take a look into [binaries](http://www.sane-project.org/source.html) provided by the **SANE Project**. This point also applies for MacOS X if the official route wasn't successful for you.

# Other useful Software
Software mentioned in `[USER_GUIDE].pdf`: [ArcSoft Photo Studio 5.5 (Internet Archive)](https://archive.org/details/arcsoft-photo-studio-5.5-4.3)



## Credits:
**Last update:** December 21, 2026

**Created by:** gamelsz

**With a knowledge support of:**
- blitpxl 
- JavelinPC
- qwertie64982
