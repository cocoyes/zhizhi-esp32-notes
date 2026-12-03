# 第 01 天 · 把第一个程序烧进开发板

## 学习目标

认识芯片、模组和开发板的区别。ESP32-S3 是芯片，带金属屏蔽罩的模组集成了芯片、存储器和射频部分，开发板再加入 USB、稳压器、按键和排针。商品页的 `N16R8` 可以作为线索，工具菜单要用模组丝印和开发板资料来选。 [乐鑫 ESP32-S3 开发板中文指南](https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32s3/esp32-s3-devkitc-1/index.html)

## 动手步骤

1. 只接开发板和 USB 数据线。若有两个 USB 口，拍下接口旁的丝印；第一轮优先用可识别的 USB 转 UART 口。打开 Windows 设备管理器，对比插拔时出现的 COM 口。商品图写了 FT232，只有设备确实识别为对应桥接芯片时才考虑其驱动。
2. 安装 Arduino IDE 2，按乐鑫官方安装页把稳定版索引加入“额外开发板管理器网址”。在开发板管理器安装 Espressif Systems 的 `esp32` 3.x 板卡包，记录实际版本。国内下载缓慢时可使用安装页给出的中国镜像。 [乐鑫 Arduino-ESP32 安装指南](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)
3. 在“工具 → 开发板”选择对应型号，找不到时选 `ESP32S3 Dev Module`。如果丝印确认是 `ESP32-S3-WROOM-1-N16R8`，选 16 MB Flash 和 OPI PSRAM，并按模组对应的 Quad Flash 模式选项配置 Flash。它们是三项不同的设置，OPI PSRAM 不代表 Flash 也是 OPI。 [乐鑫 Flash 与 PSRAM 对照表](https://docs.espressif.com/projects/arduino-esp32/en/latest/troubleshooting.html)
4. 选当前 COM 口，上传下方程序。USB 转 UART 路径以 UART 串口为日志输出；使用原生 USB 时按官方教程为 ESP32-S3 开启 `USB CDC On Boot`，并留意首次烧录后 COM 口可能变化。 [乐鑫 USB 串行/JTAG 中文指南](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32s3/api-guides/usb-serial-jtag-console.html) · [Arduino USB CDC 烧录菜单](https://docs.espressif.com/projects/arduino-esp32/en/latest/tutorials/cdc_dfu_flash.html)

## 第一个 sketch

```cpp
#include <Arduino.h>

void setup() {
  Serial.begin(115200);
  Serial.println("Boot OK");
  Serial.printf("Flash: %lu MiB, PSRAM: %lu MiB\n",
                static_cast<unsigned long>(ESP.getFlashChipSize() / 1048576),
                static_cast<unsigned long>(ESP.getPsramSize() / 1048576));
}

void loop() {
  static uint32_t lastLog = 0;
  const uint32_t now = millis();

  if (now - lastLog >= 1000) {
    lastLog = now;
    Serial.printf("Uptime: %lu s\n", static_cast<unsigned long>(now / 1000));
  }
}
```

`setup()` 每次启动执行一次，`loop()` 反复执行。串口监视器设为 115200，看到持续的 `Uptime` 就能区分“程序在跑”和“刚好没接到启动日志”。

## 卡住时

| 现象 | 先检查 |
| --- | --- |
| 插拔没有出现新设备 | 换一根能传数据的线，换电脑 USB 口，核对开发板使用的接口。 |
| 有 COM 口，上传一直停在 Connecting | 确认 IDE 选中该口。必要时按住 BOOT，按下并松开 RESET/EN，再松开 BOOT 后重试。 |
| 上传成功，监视器无字 | 核对监视器端口与 USB 路径，按一次 RESET，再看每秒日志。 |
| PSRAM 显示 0 | 先确认实物型号和 IDE 的 PSRAM 设置。串口练习仍可继续，后面录音先使用静态缓冲区。 |

## 今日验收

串口监视器持续显示递增的运行秒数。笔记里记录模组丝印、开发板选项、Arduino-ESP32 版本、USB 口和 COM 口。

---

[全书目录](../README.md) · [下一章 · 读懂第一个按键](../day02/README.md)
