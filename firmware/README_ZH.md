# ESP32-S3 7 英寸 LCD 出厂固件

[English](README.md)

| 文件 | 固件版本 | 适用硬件 | 烧录偏移 |
| --- | --- | --- | --- |
| [ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin](ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin) | 20260625 | ESP32-S3-Touch-LCD-7（触屏版） | `0x0` |
| [ESP32-S3-LCD-7_FactoryOnly_20250208.bin](ESP32-S3-LCD-7/ESP32-S3-LCD-7_FactoryOnly_20250208.bin) | 20250208 | ESP32-S3-LCD-7（非触屏版） | `0x0` |

非触屏版固件的版本日期来自镜像内记录的编译日期。

请核对板卡型号，再在此目录运行对应型号的烧录命令。

### ESP32-S3-Touch-LCD-7（触屏版）

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-Touch-LCD-7_FactoryOnly_20260625.bin

### ESP32-S3-LCD-7（非触屏版）

    esptool --chip esp32s3 write-flash 0x0 ESP32-S3-LCD-7/ESP32-S3-LCD-7_FactoryOnly_20250208.bin

[示例工程](../examples/)和[旧版 LVGL 示例镜像](../examples/lvgl_Porting/)仍可下载。
