# 用 ESP32-S3 做桌面陪伴机器人

这是一套面向软件工程师的嵌入式入门笔记。用 Arduino IDE 2 和 Arduino-ESP32 3.x，按每天约 60–90 分钟推进。读完一章就用当天的器件动手，看到验收结果后，记下实物接线和一个值得保留的发现。

两周的目标是做出一个 USB 供电的离线原型。开机显示待机表情，按下交互键后进入聆听状态，再播放一句本地回应并回到待机。另两颗按键用于切换表情和静音。第 12–13 天可以在离线版完成后尝试联网语音。

## 开始前

套件包括 ESP32-S3 N16R8 开发板、0.91 英寸四针 OLED、INMP441 麦克风、MAX98357 功放、扬声器、三颗微动开关、两块面包板、跳线、USB 数据线和收纳盒。随章节增加接线，根据实物丝印和板卡引脚图记录 `模块引脚 → ESP32 GPIO`。

改线前断开 USB，连接模块时共地，GPIO 使用 3.3 V 逻辑。分配 GPIO 时避开启动绑定位和 Flash/PSRAM 占用引脚，使用原生 USB 时保留 GPIO19/20。 [ESP32-S3 GPIO 说明](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/api-reference/peripherals/gpio.html)

## 参考 GPIO 表

以下是本书示例统一使用的候选引脚。照片只标出了套件类型，接线前要对照手上开发板的丝印或原理图，确认引脚已引出且空闲。若有冲突，同时改接线和示例里的 GPIO 常量。USB 转串口桥占用的 UART、板载 LED 等也要按实物核对。 [乐鑫官方开发板指南](https://docs.espressif.com/projects/esp-dev-kits/zh_CN/latest/esp32s3/esp32-s3-devkitc-1/index.html) · [ESP32-S3 GPIO 中文说明](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32s3/api-reference/peripherals/gpio.html)

| 设备 | 设备端信号 | ESP32-S3 示例引脚 | 方向 |
| --- | --- | --- | --- |
| 按键 | 交互、切表情、静音 | GPIO4、5、6 | 输入，低电平有效 |
| OLED | SDA、SCL | GPIO8、9 | I²C |
| 功放与麦克风 | BCLK/SCK、LRCLK/WS | GPIO12、13 | ESP32-S3 输出两路共享时钟 |
| 功放 | DIN | GPIO14 | ESP32-S3 数据输出 |
| 麦克风 | SD | GPIO15 | ESP32-S3 数据输入 |

USB 原生接口占用 GPIO19/20。GPIO0、3、45、46 涉及上电采样，初学阶段避开。GPIO26–32 一般用于存储器，带八线 PSRAM/Flash 的模组还可能使用 GPIO33–37，以模组资料为准。

## 阅读和练习方式

- 带有 `setup()` 和 `loop()` 的完整示例可以分别放进 Arduino IDE 的新 sketch。标成“片段”的代码在上一章程序上合并。先保存跑通的版本，再做下一章的改动。
- Arduino 端统一使用 3.x 板卡包。读到旧教程的 `i2s_driver_install()` 时，可以借用接口原理，代码实现跟随本书的 `ESP_I2S.h` 和实际安装版本。乐鑫中文 ESP-IDF 文档用于理解 ESP32-S3 的硬件原理，Arduino API 用 Arduino 文档核对。 [Arduino-ESP32 2.x 到 3.0 迁移指南](https://docs.espressif.com/projects/arduino-esp32/en/latest/migration_guides/2.x_to_3.0.html)


## 章节目录

### 第一周 · 点亮表情，跑通声音

- [第 1 天 · 把第一个程序烧进开发板](day01/README.md)
- [第 2 天 · 读懂第一个按键](day02/README.md)
- [第 3 天 · 用 I²C 点亮 OLED](day03/README.md)
- [第 4 天 · 让表情和按键同时工作](day04/README.md)
- [第 5 天 · 让扬声器播放提示音](day05/README.md)
- [第 6 天 · 让麦克风听见声音](day06/README.md)
- [第 7 天 · 拼出第一版交互](day07/README.md)

### 第二周 · 做成完整交互

- [第 8 天 · 录下一句话并回放](day08/README.md)
- [第 9 天 · 用状态机串起一次交互](day09/README.md)
- [第 10 天 · 给机器人加上本地回应](day10/README.md)
- [第 11 天 · 联调整机与恢复上电](day11/README.md)
- [第 12 天 · 用 Wi-Fi 访问本地服务](day12/README.md)（选做）
- [第 13 天 · 用一段录音试通联网回应](day13/README.md)（选做）
- [第 14 天 · 完成演示并整理学习笔记](day14/README.md)

## 目录大纲

```text
zhizhi-esp32-s3/
├── README.md        全书目录
├── day01/README.md  把第一个程序烧进开发板
├── day02/README.md  读懂第一个按键
├── day03/README.md  用 I²C 点亮 OLED
├── day04/README.md  让表情和按键同时工作
├── day05/README.md  让扬声器播放提示音
├── day06/README.md  让麦克风听见声音
├── day07/README.md  拼出第一版交互
├── day08/README.md  录下一句话并回放
├── day09/README.md  用状态机串起一次交互
├── day10/README.md  给机器人加上本地回应
├── day11/README.md  联调整机与恢复上电
├── day12/README.md  用 Wi-Fi 访问本地服务
├── day13/README.md  用一段录音试通联网回应
└── day14/README.md  完成演示并整理学习笔记
```
