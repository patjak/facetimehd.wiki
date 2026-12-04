# Get Started
Getting the driver working is two steps:

 * [Firmware extraction](#firmware-extraction): Run the script to download and install the firmware from Apple.
   [NixOS](http://nixos.org/) users can skip this step.
 * [Installation](https://github.com/patjak/facetimehd/wiki/Installation): Installing the driver itself.

See [Additional Notes](Installation#additional-notes) in case you come across any issues.

## Firmware extraction

Download the firmware extraction tools and following these steps:
* Clone the git repository with `$ git clone https://github.com/patjak/facetimehd-firmware.git`
* Dependencies for make are curl and xzcat (`xz-utils` on Debian and Ubuntu). cpio is needed only for firmware 1.43.0 (`make FW_VER=1.43.0`), and it has to be GNU cpio.
* In the cloned repository type `$ make` and then as root type `# make install`
* `make` downloads only the parts of Apple's macOS 10.12.6 update that hold the camera files, about 18 MB, and extracts firmware 5.60.0 and the eleven sensor calibration files, checking each against a known hash. Result should be like:

```
$ make
Downloading the driver, please wait...
Downloading the camera assistant, please wait...

Found matching hash from macOS, Sierra 10.12.6
==> Extracting firmware...
 --> Decompressing the firmware using gzip...
 --> Deleting temporary files...
 --> Extracted firmware version 5.60.0
Found matching hash from macOS, Sierra 10.12.6
==> Extracting sensor set files...
 --> Extracted 9112_01XX.dat
...
 --> Extracted 1671_01XX.dat
```

* `# make install` copies `firmware.bin` and the calibration files into `/usr/lib/firmware/facetimehd` (or `/lib/firmware/facetimehd` where `/usr/lib/firmware` does not exist).
* `make FW_VER=1.43.0` fetches the previous default, firmware 1.43.0 from OS X 10.11.5, without calibration files. The 12-inch MacBook needs 5.60.0. To switch versions, run `make clean` first or use a fresh clone: `make` reuses the driver it downloaded before, whatever `FW_VER` says. `make clean` deletes the downloaded and extracted files in the cloned directory, calibration files included, but not the installed ones.

**Note:** a reboot may be required after installing the modules before they will work (seems to be the case on MacBook Pro (13", late 2013).

## Sensor calibration files
The driver attempts to continue when a sensor calibration (set) file is missing. Missing calibration can affect image colors. In one [report on a MacBook10,1](https://github.com/patjak/facetimehd/issues/178#issuecomment-5319615292), the ISP reported a fallback geometry of 640×480 without `1675_01XX.dat` and 848×588 once the file was loaded.

`make` in facetimehd-firmware extracts all eleven by default (see above). To extract them yourself from a Boot Camp driver see: [Extracting the sensor calibration files](https://github.com/patjak/facetimehd/wiki/Extracting-the-sensor-calibration-files)

## Installation
See the [Installation page](https://github.com/patjak/facetimehd/wiki/Installation) for instructions

## If you cannot get mplayer to load after correctly creating /dev/video0

Try: `mplayer -vo gl tv://`
If that did not work try this: `mplayer -vo gl2 tv://`
And if none of the two above worked try: `mplayer -vo gl3 tv://`

## If you get a corrupted image in Cheese

This is because some Linux applications do not support high resolution cameras. To fix this go to Cheese settings and change the resolution to something lower. Then turn the computer OFF, and ON again. (Not reboot). This should fix the corrupted image.

If the picture is still corrupted, [try a direct V4L2 capture](https://github.com/patjak/facetimehd/wiki/Reporting-a-camera-problem#the-camera-appears-but-an-application-shows-no-picture) to check whether the problem also occurs outside Cheese.