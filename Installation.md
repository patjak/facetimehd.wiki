# Installation

The driver needs the camera firmware first: see [Firmware extraction](Get-Started#firmware-extraction). Packages that install the firmware for you are noted below.

* [Fedora](#get-started-on-fedora)
* [Debian and Ubuntu](#get-started-on-debian-and-ubuntu)
* [Arch](#get-started-on-arch)
* [Gentoo](#get-started-on-gentoo)
* [openSUSE](#get-started-on-opensuse)
* [NixOS](#get-started-on-nixos)
* [Setting up DKMS (auto-compile on kernel update)](#setting-up-dkms-auto-compile-on-kernel-update)

## Get Started on Fedora

DKMS RPMs are [available](https://copr.fedorainfracloud.org/coprs/frgt10/facetimehd-dkms/) for active Fedora versions ([packaging code](https://github.com/frgt10/facetimehd-dkms)).

Kmod RPMs are [available](https://copr.fedorainfracloud.org/coprs/mulderje/facetimehd-kmod/) for active Fedora versions ([packaging code](https://github.com/mulderje/facetimehd-kmod-rpm)). Note: forked from the abandoned [original kmod packaging code](https://github.com/ktdreyer/facetimehd-kmod-rpm).

To build from source instead, install `dkms` and the kernel headers (`# dnf install dkms kernel-devel git`) and follow [Setting up DKMS](#setting-up-dkms-auto-compile-on-kernel-update).

## Get Started on Debian and Ubuntu

`#` indicates as root, you can use sudo if you prefer.  
`$` indicates as normal user

- Extract and install the firmware as described in [Firmware extraction](Get-Started#firmware-extraction). Its default download needs `curl`, `xz-utils` and `make`: `# apt install curl xz-utils make`
- Install the build dependencies, with the headers of the kernel you are running: `# apt install git dkms linux-headers-$(uname -r)`
    - So that DKMS can rebuild the module for future kernels, also install the headers metapackage of your kernel flavour, which pulls in the headers of each new kernel: for the standard kernels, `linux-headers-amd64` on Debian and `linux-headers-generic` on Ubuntu.
- Clone the driver's code: `$ git clone https://github.com/patjak/facetimehd.git`
- Follow [Setting up DKMS](#setting-up-dkms-auto-compile-on-kernel-update).

To only try the driver without DKMS: `$ cd facetimehd`, `$ make`, `# make install`, `# depmod`, `# modprobe facetimehd`. A module installed this way has to be rebuilt by hand after every kernel update.

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Get started on Arch

There is an AUR package for the driver, [`facetimehd-dkms`](https://aur.archlinux.org/packages/facetimehd-dkms), along with [`facetimehd-firmware`](https://aur.archlinux.org/packages/facetimehd-firmware) for firmware 1.43.0 and an optional package for the sensor calibration data, [`facetimehd-data`](https://aur.archlinux.org/packages/facetimehd-data). The 12-inch MacBook needs firmware 5.60.0 instead, from [Firmware extraction](Get-Started#firmware-extraction).

DKMS builds the module when `facetimehd-dkms` is installed, so install the headers of the kernel you run first: `linux-headers` on Arch, or the package for your kernel on Manjaro, for example `linux618-headers` for 6.18. Without them the package still installs, with only a `Missing ... kernel headers` error from the DKMS hook and no module ([#363](https://github.com/patjak/facetimehd/issues/363)).

If you want to install the kernel module manually instead:

- Extract firmware file as described in [Firmware extraction](Get-Started#firmware-extraction)
- Install dependencies: `pacman -S linux-headers git kmod`
- Clone git repository: `git clone https://github.com/patjak/facetimehd.git && cd facetimehd`
- Build kernel module: `make`
- Install kernel module: `make install`
- Run depmod for kernel to be able to find and load it: `depmod`
- Load kernel module: `modprobe facetimehd`
- Try it with an application of choice, mpv for example: `mpv av://v4l2:/dev/video0`

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Get Started on Gentoo

Earlier versions of this page pointed to the ebuilds in the [toaster overlay](https://github.com/toaster/gentoo-overlay) (`media-video/bcwc_pcie`, `media-video/apple_facetimehd_firmware`). They no longer work with current Gentoo: the driver ebuild inherits the `eutils` and `linux-mod` eclasses, which Gentoo removed in 2024 and 2026, and the overlay was last updated in March 2020.

Build from source instead. Install the firmware as described in [Firmware extraction](Get-Started#firmware-extraction), then either `emerge sys-kernel/dkms` and follow [Setting up DKMS](#setting-up-dkms-auto-compile-on-kernel-update), or build it manually: `emerge dev-vcs/git`, clone the driver (`git clone https://github.com/patjak/facetimehd.git && cd facetimehd`), run `make`, and as root `make install`, `depmod` and `modprobe facetimehd`. Both need the sources or headers of the running kernel. These steps have not been tested on Gentoo.

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Get Started on openSUSE
Prebuilt packages are available for Leap 16.0 and Tumbleweed in the `hardware` repository:

(https://software.opensuse.org/search?utf8=%E2%9C%93&baseproject=ALL&q=facetimehd)

You need to install the facetimehd-kmp-default and facetimehd-firmware package. The facetimehd-firmware package will download and install firmware 1.43.0 when it is installed, so an internet connection is required. It does not install the sensor calibration files, and the 12-inch MacBook needs firmware 5.60.0: for either, use [Firmware extraction](Get-Started#firmware-extraction) instead. On Tumbleweed:
```sh
zypper addrepo https://download.opensuse.org/repositories/hardware/openSUSE_Tumbleweed/hardware.repo
zypper install facetimehd-kmp-default facetimehd-firmware
```
On Leap 16.0, use `https://download.opensuse.org/repositories/hardware/16.0/hardware.repo` instead.

To build from source instead, install `kernel-default-devel`, `git` and `dkms` and follow [Setting up DKMS](#setting-up-dkms-auto-compile-on-kernel-update).

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Get Started on NixOS

[NixOS](http://nixos.org/) has built-in facetimehd support starting 16.03. Enabling the [NixOS module](https://github.com/NixOS/nixpkgs/blob/master/nixos/modules/hardware/video/webcam/facetimehd.nix) will extract the firmware online, blacklist bdc_pci and add rmmod/modprobe hooks during suspend.

1. Make sure the following lines (or its equivalent) are in `/etc/nixos/configuration.nix`

```ini
  hardware.facetimehd.enable = true;
  nixpkgs.config.allowUnfree = true;
```

   Add `hardware.facetimehd.withCalibration = true;` to install the sensor calibration files as well.

2. Execute `nixos-rebuild boot` to rebuild the configuration
3. Reboot

See [Additional Notes](#additional-notes) below in case you come across any issues.

## Setting up DKMS (auto-compile on kernel update)

DKMS builds the module for the running kernel. `dkms.conf` sets `AUTOINSTALL="yes"`, so the distribution's DKMS integration rebuilds the module when a new kernel is installed, as long as that kernel's headers are installed too. This needs the `dkms` package and the kernel headers.

Run these in one shell, from the cloned `facetimehd` directory. The DKMS version comes from `PACKAGE_VERSION` in the driver's `dkms.conf`:
```sh
V=$(sed -n 's/^PACKAGE_VERSION=//p' dkms.conf); echo "$V"
sudo mkdir /usr/src/facetimehd-$V
sudo cp -r * /usr/src/facetimehd-$V/
sudo dkms add -m facetimehd -v $V
sudo dkms build -m facetimehd -v $V
sudo dkms install -m facetimehd -v $V
sudo modprobe facetimehd
```
If you work in a root shell instead of using `sudo`, set `V` in that shell.

To update to a newer driver revision, remove the installed one first, since `dkms.conf` keeps the same version. `sudo dkms status facetimehd` shows the installed version (for example `facetimehd/0.7.0.1, ...`); use it here:
```sh
OLD=0.7.0.1    # the version dkms status shows
sudo dkms remove -m facetimehd -v "$OLD" --all &&
    sudo rm -r -- "/usr/src/facetimehd-$OLD"
```
Then `git pull` and repeat the steps above. Installing the new module does not replace the one already loaded: it takes effect after a reboot, or after closing every application that uses the camera and running `sudo modprobe -r facetimehd && sudo modprobe facetimehd`.

With Secure Boot enabled, the kernel only loads modules signed with a key it trusts; this page does not cover setting that up.

# Additional Notes

## /dev/video not created

On kernels before 5.12, you may have to unload `bdc_pci` before inserting the kernel module, or `/dev/video` (or `/dev/video0`) won't be created. Do this with `modprobe -r bdc_pci`, followed by `modprobe -r facetimehd` and then `modprobe facetimehd`. If that doesn't help you can try `modprobe -r bdc_pci` and `modprobe -a v4l2-common videobuf2-dma-sg videobuf2-core videobuf2-v4l2`. To keep `bdc_pci` from loading on later boots, add a file `/etc/modprobe.d/blacklist-facetimehd.conf` with the line `blacklist bdc_pci`. Linux 5.12 removed `bdc_pci`, so newer kernels are not affected.

## Suspend and resume

The driver refuses to suspend while any application has the camera device open, even if it is not streaming, and logs `camera is in use; close video applications before suspend`; close video applications before suspending. Otherwise it shuts the camera down on suspend and tries to bring it back up on resume; whether that works may depend on the machine.

If the camera does not come back after resume on your machine, a hook that unloads the module before suspend and loads it again afterwards may work around it. Unloading fails while an application has the camera open. On systemd-based systems, create `/usr/lib/systemd/system-sleep/99facetimehd` (or `/lib/systemd/system-sleep/99facetimehd` where that directory exists) with:
```sh
#!/bin/sh
case $1/$2 in
  pre/*)
    echo "Going to $2..."
    modprobe -r facetimehd
    ;;
  post/*)
    echo "Waking up from $2..."
    modprobe facetimehd
    ;;
esac
```

And make it executable: `sudo chmod a+x /usr/lib/systemd/system-sleep/99facetimehd`. On kernels before 5.12, add `modprobe -r bdc_pci` before `modprobe facetimehd`. A [systemd unit](https://gist.github.com/mauron85/f764c88d2dc47af157487a7a318dd35b) that unloads the modules listed in `/etc/suspend-modules.conf` does the same.

## Make driver load correctly on startup

The module is loaded automatically at boot, through the camera's PCI ID. If it is not on your system, load it explicitly. On most `systemd`-based systems:
```sh
echo facetimehd | sudo tee /etc/modules-load.d/facetimehd.conf
```
On Debian and Ubuntu, `echo facetimehd >> /etc/modules` also works.