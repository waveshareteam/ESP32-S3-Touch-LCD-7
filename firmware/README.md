# ESP32-S3 7-inch LCD factory firmware

[中文](README_ZH.md)

| File | Firmware version | Supported hardware | Flash offset |
| --- | --- | --- | --- |
| [ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin](ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin) | 20260625 | ESP32-S3-Touch-LCD-7 (with touch) | `0x0` |
| [ESP32-S3-LCD-7_FactoryOnly_20250208.bin](ESP32-S3-LCD-7/ESP32-S3-LCD-7_FactoryOnly_20250208.bin) | 20250208 | ESP32-S3-LCD-7 (without touch) | `0x0` |

The non-touch firmware version uses the build date embedded in the image.

Check the model on your board and run the matching command from this directory.

### ESP32-S3-Touch-LCD-7 (with touch)

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin

### ESP32-S3-LCD-7 (without touch)

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-LCD-7/ESP32-S3-LCD-7_FactoryOnly_20250208.bin

See [example projects](../examples/) and [legacy LVGL example binaries](../examples/lvgl_Porting/).
