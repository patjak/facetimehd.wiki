Note: I've only tested this on 1871_01XX.dat. Use at your own risk and report any errors.

When using the set files (sensor calibration settings) the colors look much better. I only know how to extract them from the windows bootcamp driver. These are the steps you can follow:

1) Download driver package from https://support.apple.com/kb/DL1837
2) Unzip the package with `unzip`
3) Extract AppleCamera64.exe by running `cd BootCamp/Drivers/Apple/ && unrar x AppleCamera64.exe`

You should now have the AppleCamera.sys file which is the driver containing the set files.

4) Run the following commands:
```
dd bs=1 skip=1663920 count=33060 if=AppleCamera.sys of=9112_01XX.dat
dd bs=1 skip=1644880 count=19040 if=AppleCamera.sys of=1771_01XX.dat
dd bs=1 skip=1606800 count=19040 if=AppleCamera.sys of=1871_01XX.dat
dd bs=1 skip=1625840 count=19040 if=AppleCamera.sys of=1874_01XX.dat
```
You should now have the four .dat files with the follow md5sum checksums:
```
a1831db76ebd83e45a016f8c94039406  1771_01XX.dat
017996a51c95c6e11bc62683ad1f356b  1871_01XX.dat
3c3cdc590e628fe3d472472ca4d74357  1874_01XX.dat
479ae9b2b7ab018d63843d777a3886d1  9112_01XX.dat
```

5) Copy the .dat files into your facetimehd firmware directory (eg. /lib/firmware/facetimehd/)
6) Reload the driver

Check that you don't get the "Direct firmware load for facetimehd..." error.

You should now have correct colors.

## MacBookPro14,1 and MacBookPro14,2

The steps above are for the older Boot Camp package, and its four offsets do not apply to the newer one: run them against the newer `AppleCamera.sys` and all four files come out wrong. That newer package is the one for these two models, Apple product 041-89042, and it carries eleven set files, including `1571_01XX.dat` and `1575_01XX.dat`. The driver selects a set file based on the detected sensor.

```
wget http://swcdn.apple.com/content/downloads/32/09/041-89042-A_XVZ2U8XKG2/06ub1qfep6wv3g8bb68smwt3ac25xyng83/BootCampESD.pkg
```

The package is 409720220 bytes. Extract the driver with `bsdtar`, `7z` and `unar`:

```
bsdtar -xf BootCampESD.pkg
bsdtar -xf Payload
7z x -odmg "Library/Application Support/BootCamp/WindowsSupport.dmg"
unar -o cam dmg/BootCamp/Drivers/Apple/AppleCamera64.exe
cd cam/AppleCamera64
```

`AppleCamera.sys` should be 2006512 bytes. Then:

```
dd bs=1 skip=1887504 count=20076 if=AppleCamera.sys of=1222_01XX.dat
dd bs=1 skip=1937824 count=18652 if=AppleCamera.sys of=1571_01XX.dat
dd bs=1 skip=1956480 count=18652 if=AppleCamera.sys of=1575_01XX.dat
dd bs=1 skip=1836384 count=18044 if=AppleCamera.sys of=1671_01XX.dat
dd bs=1 skip=1800288 count=18044 if=AppleCamera.sys of=1674_01XX.dat
dd bs=1 skip=1818336 count=18044 if=AppleCamera.sys of=1675_01XX.dat
dd bs=1 skip=1781248 count=19040 if=AppleCamera.sys of=1771_01XX.dat
dd bs=1 skip=1743168 count=19040 if=AppleCamera.sys of=1871_01XX.dat
dd bs=1 skip=1762208 count=19040 if=AppleCamera.sys of=1874_01XX.dat
dd bs=1 skip=1907584 count=30240 if=AppleCamera.sys of=8221_01XX.dat
dd bs=1 skip=1854432 count=33060 if=AppleCamera.sys of=9112_01XX.dat
```

```
39592ed4a6d7928d9d37cf88a702eae8  1222_01XX.dat
083cf784ca19bf7d5698096eec636879  1571_01XX.dat
52879badc1c6f7a400e2117d81e971c0  1575_01XX.dat
d23b682fbae24b4358cbd39523c089fe  1671_01XX.dat
6c6ec90f9f44f6641d99535c393253f0  1674_01XX.dat
83b854f939205d583d4df7fc225366e5  1675_01XX.dat
a1831db76ebd83e45a016f8c94039406  1771_01XX.dat
017996a51c95c6e11bc62683ad1f356b  1871_01XX.dat
3c3cdc590e628fe3d472472ca4d74357  1874_01XX.dat
96b439d90e7e9db3db5958018f522ec7  8221_01XX.dat
479ae9b2b7ab018d63843d777a3886d1  9112_01XX.dat
```

1771, 1871, 1874 and 9112 come out identical to the ones from the older package above, which is a check on the method: same files, different offsets. Each file starts with its own number (`15 71 ...` for 1571). Copy the ones you need into `/lib/firmware/facetimehd/` as in step 5 above.

The MacBookPro14,1 reports sensor `0005 0248` and uses `1571_01XX.dat`.