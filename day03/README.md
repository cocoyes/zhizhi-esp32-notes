# 第 03 天 · 用 I²C 点亮 OLED

## 学习目标

学会从“总线有设备”排到“驱动能画图”。I²C 的 SDA 传数据，SCL 提供时钟，同一总线上的从设备靠地址区分。上拉负责把释放后的总线拉回高电平。 [乐鑫 ESP32-S3 I²C 中文说明](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32s3/api-reference/peripherals/i2c.html)

## 动手步骤

1. 断开 USB 后看 OLED 的实物丝印。确认模块支持 3.3 V 时，本章用 3.3 V 给模块供电；依次接 GND、SDA → GPIO8、SCL → GPIO9。四针模块的引脚顺序可能不同，顺着丝印逐根确认。若模块规格要求不同供电，先确认 SDA/SCL 的上拉电压适配 ESP32-S3。
2. 上传扫码程序。打开串口后按一次 RESET。找到地址再安装 Adafruit SSD1306 和 Adafruit GFX 两个库，前提是实物确认使用 SSD1306；分辨率同样按实物配置。 [Arduino-ESP32 Wire 接口](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/i2c.html) · [Adafruit SSD1306 官方库](https://github.com/adafruit/Adafruit_SSD1306)
3. 用显示程序画两个圆。`clearDisplay()` 和画图函数改变内存里的显示缓冲区，`display()` 才把缓冲区发送给 OLED。

## 第一步 · 扫描 I²C 地址

```cpp
#include <Arduino.h>
#include <Wire.h>

void setup() {
  Serial.begin(115200);
  if (!Wire.begin(8, 9, 100000)) {
    Serial.println("I2C init failed");
    return;
  }

  for (uint8_t address = 0x08; address <= 0x77; ++address) {
    Wire.beginTransmission(address);
    if (Wire.endTransmission() == 0) {
      Serial.printf("I2C device at 0x%02X\n", static_cast<unsigned>(address));
    }
  }
}

void loop() {}
```

## 第二步 · 绘制两只眼睛

下面的尺寸和地址对应一块扫到 `0x3C` 的 SSD1306 128×32 四针屏。地址用你扫到的值，尺寸用你查到的值。构造时的 `-1` 表示没有单独接复位脚，初始化最后一个 `false` 表示沿用已初始化的 `Wire`。

```cpp
#include <Arduino.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

Adafruit_SSD1306 oled(128, 32, &Wire, -1);

void setup() {
  Serial.begin(115200);
  if (!Wire.begin(8, 9, 100000) ||
      !oled.begin(SSD1306_SWITCHCAPVCC, 0x3C, true, false)) {
    Serial.println("OLED init failed");
    return;
  }

  oled.clearDisplay();
  oled.fillCircle(43, 15, 7, SSD1306_WHITE);
  oled.fillCircle(84, 15, 7, SSD1306_WHITE);
  oled.display();
}

void loop() {}
```

## 卡住时

扫描无结果先查供电、共地、SDA/SCL 和上拉；能扫描到却黑屏，优先核对控制器、地址、分辨率和有没有调用 `display()`。扫描只证明有设备应答，地址本身无法识别屏幕控制器。

## 今日验收

OLED 上显示自己绘制的两只眼睛。笔记里保留地址、尺寸、控制器、供电电压和 SDA/SCL 引脚。

---

[上一章 · 读懂第一个按键](../day02/README.md) · [全书目录](../README.md) · [下一章 · 让表情和按键同时工作](../day04/README.md)
