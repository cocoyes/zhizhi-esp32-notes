# 第 06 天 · 让麦克风听见声音

## 学习目标

读到 INMP441 的数字采样并用串口画出音量。它输出有符号 24 位数据，每帧仍需要 64 个时钟，使用左右两个 32 位时隙。单只麦克风由 `L/R` 决定在哪个时隙输出。 [TDK INMP441 数据时序](https://invensense.tdk.com/wp-content/uploads/2015/02/INMP441.pdf#page=11) · [乐鑫 I²S 中文指南](https://docs.espressif.com/projects/esp-idf/zh_CN/v5.4.3/esp32s3/api-reference/peripherals/i2s.html)

## 动手步骤

1. 用独立 sketch 练习。断电后接 INMP441 的 VDD → 3.3 V，GND → GND，SCK → GPIO12，WS → GPIO13，SD → GPIO15。`L/R` 接 GND 选择左声道。给麦克风供电后再让开发板输出时钟。
2. 打开标准 I²S，只配置接收数据脚。每次读取 128 个双声道帧，使用左时隙的有效高位。右时隙空闲，读数无需和左边相同。
3. 把音量代理量计算为一小块样本的平均绝对值。保持连续读取，只每隔约 100 毫秒打印一次，以免大量串口输出打断采样。

## 串口音量计 sketch

```cpp
#include <Arduino.h>
#include <ESP_I2S.h>

I2SClass audio;
bool audioReady = false;

void setup() {
  Serial.begin(115200);
  audio.setPins(12, 13, -1, 15);
  audioReady = audio.begin(I2S_MODE_STD, 16000,
                           I2S_DATA_BIT_WIDTH_32BIT, I2S_SLOT_MODE_STEREO);
  if (!audioReady) {
    Serial.println("I2S init failed");
  }
}

void loop() {
  if (!audioReady) {
    return;
  }

  int32_t frames[128][2];
  const size_t received = audio.readBytes(
      reinterpret_cast<char *>(frames), sizeof(frames));
  if (received != sizeof(frames)) {
    return;
  }

  uint32_t sum = 0;
  for (const auto &frame : frames) {
    const int32_t sample = frame[0] / 65536;
    sum += static_cast<uint32_t>(sample < 0 ? -sample : sample);
  }

  static uint32_t lastPrint = 0;
  const uint32_t now = millis();
  if (now - lastPrint >= 100) {
    lastPrint = now;
    Serial.println(sum / 128);
  }
}
```

`frame[0]` 是左时隙，`frame[1]` 是右时隙。这里取 32 位字的高位，把它近似缩放成 16 位以便观察。串口曲线显示的是数字采样的相对幅度，未经过声压校准。

## 卡住时

全零时先查 `L/R` 和所选声道，再确认麦克风的 `SD` 实际接 ESP32-S3 的数据输入，代码里 `setPins()` 的第三个参数是输出、第四个是输入。空闲时隙出现飘动时，核对模组是否已有数据线下拉。TDK 建议在 `SD` 上加约 100 kΩ 下拉来处理三态区间，优先核对模组电路。 [TDK INMP441 数据手册](https://invensense.tdk.com/wp-content/uploads/2015/02/INMP441.pdf#page=11)

## 今日验收

打开串口绘图器，对麦克风说话时曲线相对安静时有明显上升。记录麦克风的供电、声道和输入 GPIO。

---

[上一章 · 让扬声器播放提示音](../day05/README.md) · [全书目录](../README.md) · [下一章 · 拼出第一版交互](../day07/README.md)
