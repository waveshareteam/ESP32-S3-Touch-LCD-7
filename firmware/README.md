# ESP32-S3-Touch-LCD-7 firmware

[中文](README_ZH.md)

| File | Purpose | Flash offset |
| --- | --- | --- |
| [ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin](ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin) | Factory test firmware for the touch model | 0x0 |

Change to this directory and flash the factory firmware with esptool:

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin

Example projects and their prebuilt binaries are under [examples](../examples/). The legacy LVGL binaries for the touch and non-touch models are in [examples/lvgl_Porting](../examples/lvgl_Porting/). Select the binary that matches your hardware.
