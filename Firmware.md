The ISP firmware is driven by commands sent over the IO ring buffer channel (see [[Ringbuffer Channels]]). `fthd_isp.h` declares the command set; this page maps it against what the driver actually sends, and records values read back from the firmware.

Generated from driver `master` at `c5c7fac` and a `firmware.bin` extracted with [facetimehd-firmware](https://github.com/patjak/facetimehd-firmware) (md5 `4e1d11e205e5c55d128efa0029b268fe`).

# Command set

* `enum fthd_isp_cmds` — **411** commands, all with explicit values. Every one of them also appears by name as a string in `firmware.bin`, and the blob contains no `CISP_CMD_` name that the header lacks.
* `enum isp_debug_cmds` — **28** debug commands in a separate numbering, sent with `fthd_isp_debug_cmd()`. 19 are used from `fthd_debugfs.c`. Their names are not strings in the blob.
* The driver references **43** of the 411 regular commands, all in `fthd_isp.c`.

# By group

Group is the first word of the name once `CISP_CMD_`, an optional `APPLE_` and an optional `CH_` are removed.

| group | declared | used by the driver |
|---|---:|---:|
| `AE` | 77 | 6 |
| `AWB` | 46 | 2 |
| `AF` | 29 | — |
| `COLOR` | 22 | — |
| `TONE` | 17 | 1 |
| `CAMERA` | 15 | 3 |
| `SENSOR` | 15 | — |
| `FACE` | 14 | 4 |
| `DPC` | 13 | — |
| `ALS` | 10 | — |
| `TNR` | 10 | — |
| `FOCUS` | 9 | — |
| `TEMPORAL` | 8 | 4 |
| `DRC` | 7 | 1 |
| `SCALER` | 7 | 4 |
| `BE` | 6 | — |
| `LED` | 6 | — |
| `BUFFER` | 5 | 3 |
| `SNF` | 5 | — |
| 46 smaller groups | 90 | 15 |

The driver sends nothing from the auto focus, colour, sensor, defect pixel correction or ambient light groups, and only start/stop from white balance.

# Commands the driver sends

| value | command |
|---:|---|
| `0x0` | `CISP_CMD_START` |
| `0x1` | `CISP_CMD_STOP` |
| `0x3` | `CISP_CMD_CONFIG_GET` |
| `0x4` | `CISP_CMD_PRINT_ENABLE` |
| `0xa` | `CISP_CMD_POWER_DOWN` |
| `0x100` | `CISP_CMD_CH_START` |
| `0x101` | `CISP_CMD_CH_STOP` |
| `0x104` | `CISP_CMD_CH_BUFFER_RETURN` |
| `0x106` | `CISP_CMD_CH_CAMERA_CONFIG_GET` |
| `0x107` | `CISP_CMD_CH_CAMERA_CONFIG_SELECT` |
| `0x10d` | `CISP_CMD_CH_INFO_GET` |
| `0x10e` | `CISP_CMD_CH_BUFFER_RECYCLE_MODE_SET` |
| `0x10f` | `CISP_CMD_CH_BUFFER_RECYCLE_START` |
| `0x111` | `CISP_CMD_CH_SET_FILE_LOAD` |
| `0x115` | `CISP_CMD_CH_SIF_PIXEL_FORMAT_SET` |
| `0x124` | `CISP_CMD_CH_CAMERA_ERR_HANDLE_CONFIG` |
| `0x208` | `CISP_CMD_CH_AE_FRAME_RATE_MAX_SET` |
| `0x20a` | `CISP_CMD_CH_AE_FRAME_RATE_MIN_SET` |
| `0x218` | `CISP_CMD_CH_AE_SPEED_SET` |
| `0x21a` | `CISP_CMD_CH_AE_STABILITY_SET` |
| `0x229` | `CISP_CMD_CH_AE_STABILITY_TO_STABLE_SET` |
| `0x300` | `CISP_CMD_CH_AWB_START` |
| `0x301` | `CISP_CMD_CH_AWB_STOP` |
| `0x801` | `CISP_CMD_CH_CROP_SET` |
| `0xb01` | `CISP_CMD_CH_OUTPUT_CONFIG_SET` |
| `0xb02` | `CISP_CMD_CH_SCALER_BRIGHTNESS_SET` |
| `0xb03` | `CISP_CMD_CH_SCALER_CONTRAST_SET` |
| `0xb04` | `CISP_CMD_CH_SCALER_SATURATION_SET` |
| `0xb05` | `CISP_CMD_CH_SCALER_HUE_SET` |
| `0xc00` | `CISP_CMD_CH_DRC_START` |
| `0xd00` | `CISP_CMD_CH_FACE_DETECTION_START` |
| `0xd01` | `CISP_CMD_CH_FACE_DETECTION_STOP` |
| `0xd04` | `CISP_CMD_CH_FACE_DETECTION_DISABLE` |
| `0xd05` | `CISP_CMD_CH_FACE_DETECTION_ENABLE` |
| `0x8106` | `CISP_CMD_APPLE_CH_STREAMING_MODE_SET` |
| `0x8206` | `CISP_CMD_APPLE_CH_AE_METERING_MODE_SET` |
| `0xc100` | `CISP_CMD_APPLE_CH_TEMPORAL_FILTER_START` |
| `0xc101` | `CISP_CMD_APPLE_CH_TEMPORAL_FILTER_STOP` |
| `0xc102` | `CISP_CMD_APPLE_CH_MOTION_HISTORY_START` |
| `0xc103` | `CISP_CMD_APPLE_CH_MOTION_HISTORY_STOP` |
| `0xc113` | `CISP_CMD_APPLE_CH_TEMPORAL_FILTER_ENABLE` |
| `0xc114` | `CISP_CMD_APPLE_CH_TEMPORAL_FILTER_DISABLE` |
| `0xc300` | `CISP_CMD_APPLE_CH_TONE_CURVE_ADAPTATION_START` |

# Values read from the firmware

MacBookPro14,1, September 2026, channel 0, read in `fthd_start_channel()` just before `CISP_CMD_CH_START`. The first two rows are the control: the driver sets them to 60 and 75, so if they do not read back as 60 and 75, do not trust the rest.

| command | read | notes |
|---|---:|---|
| `CISP_CMD_CH_AE_SPEED_GET` | 60 | control — set by the driver |
| `CISP_CMD_CH_AE_STABILITY_GET` | 75 | control — set by the driver |
| `CISP_CMD_CH_AE_GAIN_CAP_GET` | 4096 | default. `CISP_CMD_CH_AE_GAIN_CAP_SET` with 8192 … 65536 reads back as set |
| `CISP_CMD_CH_AE_GAIN_CAP_MIN_GET` | 256 |  |
| `CISP_CMD_CH_AE_GAIN_CAP_MAX_WITH_EXP_GET` | 0 |  |
| `CISP_CMD_CH_AE_GAIN_CAP_OFF_GET` | 0 |  |
| `CISP_CMD_APPLE_CH_AE_MAX_FRAMERATE_GAIN_LIMIT_GET` | 1920 | moves the delivered frame rate between the minimum and the maximum (see below) |
| `CISP_CMD_CH_AE_MODE_GET` | 0 |  |
| `CISP_CMD_CH_AE_TARGET_GET` | 200 |  |
| `CISP_CMD_CH_AE_FRAME_RATE_MIN_GET` | 7672 | frames per second × 256, i.e. 29.97 |
| `CISP_CMD_CH_AE_FRAME_RATE_MAX_GET` | 7672 | same unit |
| `CISP_CMD_CH_AE_INTEGRATION_TIME_MAX_GET` | 33 | follows the **minimum** frame rate, about 256000 / `FRAME_RATE_MIN` (see below) |
| `CISP_CMD_CH_AE_SENSOR_INTEGRATION_TIME_MIN_GET` | 39 |  |
| `CISP_CMD_CH_AE_SENSOR_INTEGRATION_TIME_MAX_GET` | 1000000 |  |
| `CISP_CMD_CH_NOISE_REDUCTION_GET` | — | fails with `-EIO` when read into one `u32` |
| `CISP_CMD_CH_AE_NOISE_REDUCTION_CONTROL_PARAM_GET` | — | fails with `-EIO` when read into one `u32` |

`CISP_CMD_CH_AE_INTEGRATION_TIME_MAX_GET` tracks the minimum frame rate; changing only the maximum does not move it:

| `FRAME_RATE_MIN` | 7672 | 6404 | 5120 | 3840 | 2560 | 1920 | 1280 | 1024 | 768 | 640 | 512 | 256 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `INTEGRATION_TIME_MAX` | 33 | 40 | 50 | 66 | 100 | 133 | 199 | 249 | 332 | 399 | 499 | 997 |

`CISP_CMD_APPLE_CH_AE_MAX_FRAMERATE_GAIN_LIMIT_SET` sets how readily the auto exposure lowers the frame rate: low values let it fall to the minimum, high values keep it at the maximum. Measured with the minimum frame rate at 15 fps, the maximum at 30 and the gain cap at 32768, in daylight, each value read back as set:

| `MAX_FRAMERATE_GAIN_LIMIT` | delivered fps |
|---:|---:|
| 256 | 15.04 |
| 960 | 15.04 |
| 1920 (default) | 22.42, 19.62 (two runs) |
| 3840 | 30.08 |
| 7680 | 30.08 |
| 16384 | 30.08 |

It has no effect with the driver as it is: `fthd_start_channel()` sends the same value as the minimum and the maximum frame rate, so there is no room below the maximum to fall into.

# Reading a command

The `_GET` commands that returned a value above take the channel and return one `u32` in the same buffer:

    struct isp_cmd_ch_u32 {
        u32 channel;
        u32 val;
    } __attribute__((packed));

    static int fthd_get_u32(struct fthd_private *dev_priv, int opcode, u32 *out)
    {
        struct isp_cmd_ch_u32 cmd;
        int len = sizeof(cmd);
        int ret;

        memset(&cmd, 0, sizeof(cmd));
        ret = fthd_isp_cmd(dev_priv, opcode, &cmd, sizeof(cmd), &len);
        if (ret)
            return ret;
        *out = cmd.val;
        return 0;
    }

`fthd_isp_cmd()` is static in `fthd_isp.c`, so the helper goes there. Always read the two control values with it. To try several values, change them between stream starts (for example through a module parameter read in `fthd_start_channel()`) rather than reloading the module for each one.
