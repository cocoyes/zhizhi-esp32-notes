# 第 02 天 · 读懂第一个按键

## 学习目标

分清引脚电平、稳定状态和按下事件。微动开关刚闭合时会在高低电平之间短暂来回变化，程序要对稳定后的变化产生一次事件。

## 动手步骤

1. 从[全书参考 GPIO 表](../README.md#参考-gpio-表)核对候选的 GPIO4，确认实物可用后再接。拔下 USB，把按键两组触点分别接 GPIO4 和 GND。四脚开关中同一组的脚通常已经互通。按键跨过面包板中槽只是方便布线，仍要按实物触点方向选两组不同的脚。
2. 使用 `INPUT_PULLUP` 时，松开由内部上拉保持 `HIGH`，按下通过开关接地变为 `LOW`。可以先临时打印 `digitalRead()` 观察电平，再使用下方程序。
3. 把原始电平变化的时间存起来，连续稳定约 25 毫秒后才更新状态。只对 `HIGH → LOW` 的变化打印一次事件，按住期间无需反复触发。 [乐鑫 ESP32-S3 GPIO 中文说明](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32s3/api-reference/peripherals/gpio.html)

## 按键事件 sketch

```cpp
#include <Arduino.h>

constexpr int BUTTON_PIN = 4;
constexpr uint32_t DEBOUNCE_MS = 25;

int lastRaw;
int stableState;
uint32_t lastChangeAt;

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP);
  stableState = lastRaw = digitalRead(BUTTON_PIN);
  lastChangeAt = millis();
}

void loop() {
  const uint32_t now = millis();
  const int raw = digitalRead(BUTTON_PIN);

  if (raw != lastRaw) {
    lastRaw = raw;
    lastChangeAt = now;
  }
  if (raw != stableState && now - lastChangeAt >= DEBOUNCE_MS) {
    stableState = raw;
    if (stableState == LOW) {
      Serial.println("pressed");
    }
  }
}
```

每次循环只读一次输入。将计时写成 `now - lastChangeAt` 并使用无符号类型，即使 `millis()` 计数回绕，短时间间隔的比较也能正常工作。

## 卡住时

一直读到 `LOW` 时，拔掉按键的 GPIO 跳线。如果恢复为 `HIGH`，检查两根线是不是接到了同一组触点。一直接受不到按下时，先核对实际 GPIO、面包板孔排和共地。

## 今日验收

短按一次，串口输出一条 `pressed`。笔记里记下实际 GPIO、松开与按下的电平，以及用到的消抖时间。

---

[上一章 · 把第一个程序烧进开发板](../day01/README.md) · [全书目录](../README.md) · [下一章 · 用 I²C 点亮 OLED](../day03/README.md)
