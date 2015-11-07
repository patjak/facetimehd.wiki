The Mac OS X driver can be found at `/System/Library/Extensions/AppleCameraInterface.kext`. Metadata:

    CFBundleIdentifier: com.apple.driver.AppleCameraInterface
    CFBundleVersion: 1.0.0
    IOClass: AppleCamIn
    IOPCIMatch: 0x157014E4
    IOPCITunnelCompatible: true
    IOProbeScore: 3096
    IOProviderClass: IOPCIDevice

Looking at the strings in the kext bundle, there are references to DDR memory, loading of firmware, an IPC queue, [I2C](https://en.wikipedia.org/wiki/I2C), [ACPI](https://en.wikipedia.org/wiki/Advanced_Configuration_and_Power_Interface) and [ASPM](https://en.wikipedia.org/wiki/Active_State_Power_Management). There may be different raw, metadata and output buffers. It may be able to do face-detection.

## Working with kexts
* [Kernel Extensions Programming Topics](https://developer.apple.com/library/mac/documentation/Darwin/Conceptual/KEXTConcept/) (Apple)
* [Resolving kernel symbols](http://ho.ax/posts/2012/02/resolving-kernel-symbols/)
* [A Kernel Extension ... by hand](http://unixjunkie.blogspot.nl/2006/12/kernel-extension-by-hand.html)
* [KEXT Debugging on Mac](http://praveenmatanam.wordpress.com/2008/05/22/kext-debugging-on-mac/)

## Enabling debug output on the AppleCamera driver
Enter the following command as superuser and reboot the system:

    nvram boot-args="camLogging=0xffffffff"