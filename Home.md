# Welcome to the bcwc_pcie wiki!
The goal of this project is to write a Linux driver for the Broadcom 1570 PCIe webcam.

# Motivation
Get the webcam included in the current Macbooks (mid 2013 and later) working on Linux.
The webcam seems to be what Apple is shipping with their latest hardware. The switch from iSight to Broadcom is due to the increased bandwidth requirement for high definition video streaming.

# Difficulties
It uses the PCIE bus rather than USB. The USB standard includes a generic interface for video devices but unfortunately PCI/PCIE does not. No documentation or official statement regarding a Linux driver has been given by Broadcom so far.

# Approach
It's a mix of probing, reverse engineering, reading up on similar hardware, guessing, etc.

# Current Status
The driver is not working and it is not recommended that you try it on real hardware unless you're a developer and you're fine with frying your (probably expensive) computer.

# Roadmap
These are the needed steps identified so far. Some of them needs to be done in parallel. There are probably more stuff and the difficulty of each step is unknown. The roadmap will be updated when more information is available.
* ~~PCI driver prototype~~
  * ~~Resource allocation~~
  * ~~PCIE link init~~
* ~~Initial SoC bootup and config~~
  * ~~PLL reset~~
  * ~~PLL init~~
* DDR PHY
  * ~~Controller soft reset~~
  * ~~Controller init~~
  * ~~Save / Restore configuration~~
  * Timings calibration
    * ~~Memory verification~~
    * ~~RD DATA DELAY FIFO~~
    * ~~RE BYTE FIFO~~
    * ~~One RE FIFO~~
    * RD DQS (started)
    * WR DQ
    * WR DM
    * ADDR
* Sensor(s)
* Image signal processor
  * IPC
  * Firmware loading
* Control interface / Command stream
* Interrupts
* Memory management / sync
* Runtime power management
* ...
* Add V4L2 interface
* Prepare for mainline inclusion

# Other Questions
### Can we use firmware from osx drivers?
~~Yes, we need to load the firmware onto the device and I'm assuming that it can be extracted from the OSX driver. I haven't looked much at the firmware loading parts yet so not sure how it works or if the firmware is licensed in a way that allows us to distribute it with this driver.~~

So far, only the ISP seems to be loading a firmware. Hopefully this is already available on the chip in flash memory.

### How can I help?
* Code contributions are welcome.
* Star the repo. Perhaps numbers might give Broadcom a reason to help out.
* If someone could convince Broadcom to release the specs it would be immensely helpful.

Why not leave them a courteous request to provide information with a link to this repo:
[http://www.broadcom.com/contact/feedback.php](http://www.broadcom.com/contact/feedback.php)

* You can also make a donation on bountysource which gets passed on when the driver becomes sufficiently functional.

Note that this was started independently by members of the crowd here to help encourage and thank the developer(s) and never asked for by the developer(s).

[https://www.bountysource.com/issues/7700750-basic-functionality](https://www.bountysource.com/issues/7700750-basic-functionality)