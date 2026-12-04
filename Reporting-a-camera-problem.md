Check the [known issues](https://github.com/patjak/facetimehd/wiki#known-issues) and
[existing reports](https://github.com/patjak/facetimehd/issues) first. If you find the same problem on your
setup, add your results to that report. Otherwise
[open a new issue](https://github.com/patjak/facetimehd/issues/new).

Include the steps to reproduce the problem, what you expected to happen, and the exact error or symptom. Say how
you installed the driver and the firmware: the package name and version, or the Git commit if you built it from a
checkout (`git rev-parse HEAD` in that directory prints it). If you recently updated Linux or changed the driver,
mention the last combination that worked.

Review the command output and logs before posting. Remove private details such as usernames, hostnames,
and paths inside your home directory.

The command blocks are written for Bash or Zsh. If you use fish, run `bash` in your terminal before copying the commands.

## Basic information

Open a terminal, run these commands, and paste the output into the report. If a command fails or prints nothing,
say which one.

```sh
cat /sys/class/dmi/id/product_name
grep '^PRETTY_NAME=' /etc/os-release
uname -r
lspci -Dnnk -d 14e4:1570
ls -l /lib/firmware/facetimehd/
```

The last command shows which firmware and calibration files are installed.

## The driver does not build

Give the first compiler error and the lines around it. If DKMS saved a build log, the `find` command lists
candidate files. Attach the log that matches the failed build. If you built with `make`, copy the output from that
command instead.

```sh
PATH="$PATH:/usr/sbin:/sbin"
dkms status facetimehd
cc --version | head -n 1
make --version | head -n 1
ls -ld "/lib/modules/$(uname -r)/build"
find /var/lib/dkms/facetimehd -type f -name make.log -print
```

The first line is needed on Debian, where `dkms` is not in a normal user's path. If `find` reports a permissions
error, rerun it with `sudo`. For package builds, also include the output for your distribution:

- Debian and Ubuntu: `dpkg-query -W dkms gcc make "linux-headers-$(uname -r)"`
- Fedora: `rpm -q dkms gcc make "kernel-devel-$(uname -r)"`
- Arch and derivatives: `pacman -Q dkms gcc make` and `pacman -Q | grep -E '^linux[^[:space:]]*-headers[[:space:]]'`

Some packages may have different names or may be unnecessary for your install method. Include the output as it
appears.

## The camera is missing or fails to start

Try the camera once, then run the commands below. The last command reads the kernel log for the current boot.
It includes timestamps and suspend markers so you can see when the camera error occurred. If `sudo` asks for
your password, the terminal shows no characters while you type.

```sh
PATH="$PATH:/usr/sbin:/sbin"
modinfo facetimehd | grep -E '^(filename|srcversion|vermagic|sig_id):'
lsmod | grep -E '^(facetimehd|bdc_pci) '
ls -l /dev/video*
sudo journalctl -k -b --no-pager -o short-monotonic --no-hostname |
    grep -Ei -e 'facetimehd|fthd_|bcwc_pcie|14e4:1570|CMPE|FWMSG|No wake signal|sifIrq|v4l2_device_register|failed to setup control handlers' \
        -e 'module verification|Lockdown:.*module|Required key not available|Key was rejected' \
        -e 'PM: suspend (entry|exit)'
```

If your system has no `journalctl`, use `sudo dmesg` in its place, keeping the same filter.

If `sudo` is unavailable or your account is not allowed to use it, you can open a root shell with `su -` if you have the root password. Run the same kernel log command without `sudo`, keeping the `grep` filter. Type `exit` when finished. If you cannot read the log, share the other output and mention that.

## The camera appears but an application shows no picture

Name the application and its version. If you have `v4l2-ctl`, close all camera applications and try a direct
capture. First find the FaceTime HD device; one system can have several `/dev/video*` nodes.

```sh
v4l2-ctl --list-devices
```

In the next block, replace `/dev/video1` with the node listed for the FaceTime HD camera. The test discards the
images. Share the terminal output and whether it captured all 30 frames, failed, or timed out.

```sh
video=/dev/video1
v4l2-ctl -d "$video" --all --list-formats-ext --get-parm
timeout 20s v4l2-ctl -d "$video" --verbose --stream-mmap=4 --stream-poll \
    --stream-count=30 --stream-to=/dev/null
printf 'Capture exit status: %s\n' "$?"
```

If the direct capture works and the application still fails, include the application's error and whether it is
installed as a system package, a Flatpak, or a Snap. For applications that use PipeWire or GStreamer, include the
output of these commands if they are available. `pw-cli` prints the version of the running PipeWire server.

```sh
pipewire --version
pw-cli info 0 | grep -E '^[[:space:]]*version:'
wireplumber --version
gst-inspect-1.0 pipewiresrc | grep -E '^[[:space:]]+(Filename|Version)[[:space:]]'
```

## The camera fails after suspend

Say whether it works before suspend, whether a camera application was open at the time, and what happens after
resume. Collect the kernel messages from the same boot after trying the camera again. If the failure already
forced a reboot, mention that and use `-b -1` instead of `-b` in the `journalctl` command to read the previous
boot, if it is still available.

For an idle power or resume problem, take the PCI address from the `lspci` output above and put it in place of the
example address below. Read the values once with the camera application open and again after closing it and
waiting a few seconds. Read the idle state before you reopen the camera or run `v4l2-ctl`, because opening the
video device can wake it. Report how long you waited and whether capture worked when you reopened the application.

```sh
pci=/sys/bus/pci/devices/0000:03:00.0
for field in power_state power/control power/runtime_status power/runtime_active_time power/runtime_suspended_time; do
    if [ -r "$pci/$field" ]; then
        printf '%s: %s\n' "$field" "$(cat "$pci/$field")"
    fi
done
```
