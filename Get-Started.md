# Get Started
You can contribute and test this module without touching your Mac's Hard Disk. You just need an USB 3.0 key to install Linux on, on top of your Linux installation Media. Best of both worlds, try Linux until you're ready to commit your internal drive. Please check [linux.com article] (https://www.linux.com/learn/tutorials/718439-how-to-run-fedora-linux-on-the-macbook-air-without-touching-the-ssd)

General knowledge of WebCam support in linux: http://www.tldp.org/HOWTO/Webcam-HOWTO/hardware.html

Getting the driver working is two steps:

 * [Firmware extraction](#firmware-extraction): Either extract the firmware from OS X (the bootcamp one is unsupported at the moment) or from OS X packages as described [here](/patjak/bcwc_pcie/issues/14).
   Gentoo users using the [ebuild](#get-started-on-gentoo) skip this step.
 * [Installation](#installation): Installing the driver itself.

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Firmware extraction

You want to dump the FaceTime drivers while still under OS X. Commands below works on OS X 10.11.2:
* Download the driver (zip version) and extract it
* Under bcwc_pcie-master/firmware edit the "extract_from_ox.sh" script
* Line 2, replace `IN=AppleCameraInterface` with `IN=/System/Library/Extensions/AppleCameraInterface.kext/Contents/MacOS/AppleCameraInterface`
* md5sum is missing from a vanilla OS X 10.11 installation, replace "md5sum" by "md5 -r" (lines 7 & 24)
* Line 5, replace the hash value so it states: `OSX_HASH=ccea5db116954513252db1ccb639ce95`
* Save and execute the script: `./extract_from_ox.sh`
* Result should be like:

```
    $ ./extract_from_osx.sh
    Found matching hash (ccea5db116954513252db1ccb639ce95)
    Firmware successfully extracted (4e1d11e205e5c55d128efa0029b268fe)
```

* There should be a firmware.bin file created in the current directory.

## Installation

Now continue with one of

* [Fedora](#get-started-on-fedora)
* [Debian](#get-started-on-debian)
* [Arch](#get-started-on-arch)
* [Gentoo](#get-started-on-gentoo)
* [OpenSUSE](#get-started-on-opensuse)

## Get Started on Fedora
Tested on Fedora 23. - Extract firmware file as described in [Firmware extraction](#firmware-extraction)
- Become root `sudo su -`
- Move the extracted firmware file to the right place: `mkdir /lib/firmware/facetimehd; cp firmware.bin /lib/firmware/facetimehd/`
- Install packages kernel-devel (if you installed the Wireless Card driver, you likely already have it): `dnf install kernel-devel`
- Clone the driver's code: `git clone https://github.com/patjak/bcwc_pcie.git`
- Change into directory: `cd bcwc_pcie`
- Build the kernel module: `make`
- Install the kernel module: `make install`
- Run `depmod`
- Load the module: `modprobe facetimehd`
- Check if all relevant modules a loaded: `lsmod | grep facetimehd`

Everything should load fine. Check with command dmesg, the main driver should have loaded and ignore the error about the missing .dat file in the firmware directory (these are the calibration files, we do not have then yet).

Time for testing: get mplayer (requires the [RPMfusion repositories] (http://rpmfusion.org/Configuration))

Launch mplayer: `mplayer tv://`    and enjoy your own smily face :-)

The driver breaks on suspend / resume, so add a script to unload / reload the driver:
`vi /usr/lib/systemd/system-sleep/remove-facetimehd.sh`

```
   #!/bin/bash
   [ "$1" = "post" ] && exec /usr/sbin/modprobe facetimehd
   [ "$1" = "pre" ] && exec /usr/sbin/rmmod facetimehd
   exit 0
```
Save and exit then:
```
chmod +x /usr/lib/systemd/system-sleep/remove-facetimehd.sh
```

IF YOU ENCOUNTER ANY ISSUES LOOK AT THE "ADDITIONAL NOTES" SECTION ON THE BOTTOM OF THIS PAGE OR REPORT AN ISSUE

## Get Started on Debian
(very similar to arch instructions, which I copied and altered a bit ;) because I am lazy / efficient)

`#` indicates as root, you can use sudo if you prefer.  
`$` indicates as normal user

- Extract the firmware file as described in [Firmware extraction](#firmware-extraction).
- Move the extracted firmware file to the right place: `# mkdir /lib/firmware/facetimehd` then `# cp firmware.bin /lib/firmware/facetimehd/firmware.bin`
- Install the dependencies : `# apt-get install linux-headers git kmod checkinstall`  
linux-headers may be slightly different e.g. linux-headers-4.3.0-1-amd64, you can check which kernel version you are running with `uname -a`
- Clone the driver's code: `$ git clone https://github.com/patjak/bcwc_pcie.git`
- Change into that dir: `$ cd bcwc_pcie`
- Build the kernel module: `$ make`
- Generate dkpg and install the kernel module, this is easy to uninstall later: `# checkinstall`  
Alternatively if you are really lazy just: `# install`
- Run depmod for the kernel to be able to find and load it: `# depmod`
- Load kernel module: `# modprobe facetimehd`
- try it out: `$ mpv tv://`

IF YOU ENCOUNTER ANY ISSUES LOOK AT THE "ADDITIONAL NOTES" SECTION ON THE BOTTOM OF THIS PAGE OR REPORT AN ISSUE

## Get started on Arch

There is [AUR package](https://aur.archlinux.org/packages/bcwc-pcie-git/) available, and [another one](https://aur.archlinux.org/packages/bcwc-pcie-firmware/) for the firmware itself (the separation will make upgrades less painful, and don't force you to keep `firmware.bin` around forever).

There is also [another package](https://github.com/mauritiusdadd/AUR/tree/master/bcwc_pcie-firmware-osx) that will perform extraction for you (if you have access to a machine running OS X) and [another one] (https://github.com/mauritiusdadd/AUR/tree/master/bcwc_pcie-firmware-bc) that will download and install the firmware from the BootCamp windows driver (which however is versio 1.38 and is not currently working well with bcwc_pcie).

If you want to install the kernel module manually, instead, you should:

- Extract firmware file as described in [Firmware extraction](#firmware-extraction).
- Install dependencies: `sudo pacman -S linux-headers git kmod`
- Clone driver's code: `git clone https://github.com/patjak/bcwc_pcie.git`
- Step into cloned dir: `cd bcwc_pcie`
- Build kernel module: `make`
- Install kernel module: `sudo make install`
- Run depmod for kernel to be able to find and load it: `sudo depmod`
- Move extracted `firmware.bin` to a place where module can find it: `sudo install -Dm 644 firmware.bin /usr/lib/firmware/facetimehd/firmware.bin`
- Load kernel module: `sudo modprobe facetimehd`
- Try it with the application of choice. mpv for example: `sudo pacman -S mpv && mpv tv://`

IF YOU ENCOUNTER ANY ISSUES LOOK AT THE "ADDITIONAL NOTES" SECTION ON THE BOTTOM OF THIS PAGE OR REPORT AN ISSUE

## Get Started on Gentoo

On Gentoo it is no longer necessary to extract the firmware from a running OS X.
Simply use the `bcwc_pcie` ebuild from https://github.com/toaster/gentoo-overlay.git.

The following steps have to be performed as `root`.

### Adding the overlay using `layman`

First create a local overlay list:
```
echo '<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE repositories SYSTEM "/dtd/repositories.dtd">
<repositories xmlns="" version="1.0">
  <repo quality="experimental" status="unofficial">
    <name>toaster</name>
    <description>toasters own ebuilds</description>
    <homepage>https://github.com/toaster/gentoo-overlay</homepage>
    <owner type="project">
       <email>tilo@pruetz.net</email>
       <name>Tilo Prütz</name>
    </owner>
    <source type="git">https://github.com/toaster/gentoo-overlay.git</source>
    <feed>https://github.com/feeds/toaster/commits/gentoo-overlay/master</feed>
  </repo>
</repositories>' > /etc/layman/overlays/toaster.xml
```

Then make it known to layman and add it to your local overlays:
```
layman -L
layman -a toaster
```

### Install the driver

Note that you have to set the `~amd64` keyword for the driver package and for `media-video/apple_facetimehd_firmware`. How this is done in detail depends on how you manage your keywords.

```
emerge -av media-video/bcwc_pcie
```

The firmware ebuild will download a partial OS X 10.11 upgrade and extract the firmware from it. It is not necessary to boot OS X and extract it manually.

IF YOU ENCOUNTER ANY ISSUES LOOK AT THE "ADDITIONAL NOTES" SECTION ON THE BOTTOM OF THIS PAGE OR REPORT AN ISSUE

## Get Started on openSUSE

- You need a least openSUSE Leap 42.1. If you are running openSUSE 13.2 upgrade to openSUSE Leap 42.1 (https://en.opensuse.org/SDB:System_upgrade) or install a kernel >= 3.19 (not tested)
- Extract firmware file as described in [Firmware extraction](#firmware-extraction)
- Become root `su -`
- Move the extracted firmware file to the right place: `mkdir /lib/firmware/facetimehd; cp firmware.bin /lib/firmware/facetimehd/`
- Install packages kernel-devel and git: `zypper install kernel-devel git`
- Clone the driver's code: `git clone https://github.com/patjak/bcwc_pcie.git`
- Change into directory: `cd bcwc_pcie`
- Build the kernel module: `make`
- Install the kernel module: `make install`
- Run `depmod`
- Load the module: `modprobe facetimehd`
- Check if all relevant modules a loaded: `lsmod | grep facetimehd`
```
facetimehd            102400  0 
videobuf2_dma_sg       20480  1 facetimehd
videobuf2_core         57344  1 facetimehd
videodev              176128  3 v4l2_common,facetimehd,videobuf2_core
```
- At the moment the kernel module is not loaded automatically. If you would like the kernel module to be loaded at system startup add the following line to `/etc/init.d/after.local` (Note that this is not yet recommended since the driver is not 100% stable yet) 
```
modprobe facetimehd
```
- In order to get it working after suspend see [below](#make-driver-load-correctly-after-suspend)
- To test the camera install mplayer from Packman repo. If not yet done add Packman repo first
```
zypper addrepo -f http://packman.inode.at/suse/openSUSE_Leap_42.1/ packman
zypper install mplayer
```
- As user start mplayer: `mplayer tv://`
- By the way, the Packman repo provides a driver for the WiFi card (Broadcom):
`zypper install broadcom-wl`
- In order to update the driver later to the newest version, change to the folder where your have cloned the driver's code `cd bcwc_pcie` run `git pull` followed by `make; make install`. 

IF YOU ENCOUNTER ANY ISSUES LOOK AT THE "ADDITIONAL NOTES" SECTION ON THE BOTTOM OF THIS PAGE OR REPORT AN ISSUE

# Additional Notes

## /dev/video not created

In some scenarios, you'll have to unload `bdc_pci` before inserting the kernel module, or `/dev/video` won't be created. Do this with `modprobe -r bdc_pci`.

## Make driver load correctly after suspend

Putting the computer to suspend and trying to use the camera afterwards makes the computer freeze. Here is a fix for that.

### For Ubuntu 15.04 and higher (Should work on some other distros too):

Put this in terminal. Use `gedit` or your favorite text editor: 
`sudo gedit /lib/systemd/system-sleep/99facetimehd`
or if /lib/systemd/system-sleep does not exist:
`sudo gedit /usr/lib/systemd/system-sleep/99facetimehd`

Paste this in the empty file:
```
#!/bin/sh
case $1/$2 in
  pre/*)
    echo "Going to $2..."
    modprobe -r facetimehd
    ;;
  post/*)
    echo "Waking up from $2..."
    modprobe -r bdc_pci
    modprobe facetimehd
    ;;
esac
```

And save.

Make it executable: 
`sudo chmod a+x /lib/systemd/system-sleep/99facetimehd`
or
`sudo chmod a+x /usr/lib/systemd/system-sleep/99facetimehd`

### For Ubuntu 14.10 and lower / Mint 17 (Should work on some other distros too):

Paste this in terminal: `sudo gedit /etc/pm/sleep.d/99_facetimehd`

And paste this in and save file:
```
#!/bin/sh
case $1 in
    resume|thaw)
        logger -t pm 'Loading facetimehd kernel module'
        /sbin/rmmod bdc_pci
        /sbin/modprobe facetimehd
        ;;
    suspend|hibernate)
        logger -t pm 'Removing facetimehd kernel module'
        /sbin/rmmod facetimehd
        exit 0
        ;;
esac
```
And make it executable: `sudo chmod a+x /etc/pm/sleep.d/99_facetimehd`

## If you cannot get mplayer to load after correctly creating /dev/vide0

Try: `mplayer -vo gl tv://`
If that did not work try this: `mplayer -vo gl2 tv://`
And if none of the two above worked try: `mplayer -vo gl3 tv://`

## If you get a corrupted image in Cheese

This is because some linux applications does not support high resolution cameras. To fix this go to Cheese settings and change the resolution to something lower. Then turn the computer OFF, and ON again. (Not reboot). This should fix the corrupted image.
