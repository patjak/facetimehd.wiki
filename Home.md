# Welcome to the FacetimeHD linux driver wiki!
This repository contains a Linux driver for the Apple FacetimeHD PCIe webcams.

## Installation
See [Installation](https://github.com/patjak/facetimehd/wiki/Installation) for how to install on your distro

## Issues and discussion
Questions and problem reports go to the [GitHub issues](https://github.com/patjak/facetimehd/issues). Please make sure your issue is not already answered and/or not covered in the "Known issues" section below.

[Reporting a camera problem](https://github.com/patjak/facetimehd/wiki/Reporting-a-camera-problem) lists what to include in a report and the commands that collect it.

## Current Status
The driver is now able to stream video. It can be accessed through the V4L2 API. It is still experimental so your mileage may vary.

Note that this module requires **Linux kernel 4.4 or later** (it is currently unknown which earlier kernels it will work with). 
 
The driver binds to the Broadcom PCIe FaceTime HD camera with PCI ID `14e4:1570`. Run `lspci -nn -d 14e4:1570` to check whether Linux detects this device.

The FaceTime HD camera in the Apple Thunderbolt Display uses USB ([#232](https://github.com/patjak/facetimehd/issues/232#issuecomment-746538050)).

The 12-inch MacBook (MacBook8,1, 9,1 and 10,1) needs firmware 5.60.0, which [facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) now fetches by default, and the `1675_01XX.dat` calibration file.

See [Getting Started](Get-Started) for instructions on driver installation and usage.

Confirmed to work on MacBook Pro (13", Late 2013) by Hamish McIntyre-Bhatty.

# Known issues
* The driver refuses to suspend while any application has the camera device open, even if it is not streaming: it logs `camera is in use; close video applications before suspend` and the suspend fails. Close video applications before suspending. Otherwise it shuts the camera down on suspend and tries to bring it back up on resume; whether that works may depend on the machine. (See: [workarounds](#workarounds))
* Firmware: [facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) fetches version 5.60.0 by default, which the 12-inch MacBook needs. Version 1.43.0, the previous default, is still available with `make FW_VER=1.43.0`.
* The default firmware download does not use cpio. The 1.43.0 download (`make FW_VER=1.43.0`) does, and it needs GNU cpio: BusyBox cpio cannot read Apple's archive format, and GNU cpio 2.11 had a bug that broke it (See: https://bugzilla.redhat.com/show_bug.cgi?id=1318084).
* The driver attempts to continue when a sensor calibration (set) file is missing. Missing calibration can affect image colors. In one [report on a MacBook10,1](https://github.com/patjak/facetimehd/issues/178#issuecomment-5319615292), the ISP reported a fallback geometry of 640×480 without `1675_01XX.dat` and 848×588 once the file was loaded. For a missing set file, the kernel may report ```Direct firmware load for facetimehd/1871_01XX.dat failed with error -2```, followed by ```set file facetimehd/1871_01XX.dat is missing, continuing without calibration```. `make` and `make install` in [facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) install all eleven calibration files along with the firmware.
* On kernels before 5.12, no /dev/video0 device may appear after loading the module, because the bdc_pci module claims the camera first. Unload or blacklist bdc_pci before loading the facetimehd module: ```modprobe -r bdc_pci```. Linux 5.12 removed bdc_pci, so newer kernels are not affected.
* If bdc_pci was already loaded, a reboot may be required after installing and compiling the modules, as was the case on a MacBook Pro (13", Late 2013).
* A regression introduced in [#343](https://github.com/patjak/facetimehd/pull/343) could make the picture freeze after the first frame in GNOME Snapshot and other applications using PipeWire's GStreamer source ([#358](https://github.com/patjak/facetimehd/issues/358)). [#359](https://github.com/patjak/facetimehd/pull/359) fixed how the driver reports the frame interval, and the fix was tested with PipeWire 1.4.2. PipeWire 1.4.10 fixed the overflow in the GStreamer plugin. On Debian 13 (amd64), an updated plugin is available in [trixie-backports](https://packages.debian.org/trixie-backports/gstreamer1.0-pipewire).

# Workarounds
* You can use [facetimehd-toggle](https://github.com/Chamal1120/facetimehd-toggle) to toggle webcam only when needed. This way the driver will be unloaded when not in use, so it cannot block a suspend.