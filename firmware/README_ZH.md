# ESP32-S3-Touch-LCD-7 固件

[English](README.md)

| 文件 | 用途 | 烧录偏移 |
| --- | --- | --- |
| [ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin](ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin) | 触屏版出厂测试固件 | 0x0 |

进入此目录后，使用 esptool 烧录出厂固件。

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin

示例工程及预编译镜像位于 [examples](../examples/) 目录。触屏版和非触屏版的旧版 LVGL 镜像位于 [examples/lvgl_Porting](../examples/lvgl_Porting/)，请按硬件型号选择。
