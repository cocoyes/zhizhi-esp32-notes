# 第 05 天 · 让扬声器播放提示音

## 学习目标

让 ESP32-S3 按固定采样率发出一串 PCM 样本，MAX98357A 跟着 I²S 时钟接收样本并驱动扬声器。`BCLK` 每次推进一位，`WS` 区分左右声道，`DIN` 站在功放一侧表示输入，所以它接 ESP32-S3 的数据输出。 [乐鑫 I²S 中文指南](https://docs.espressif.com/projects/esp-idf/zh_CN/v5.4.3/esp32s3/api-reference/peripherals/i2s.html)

## 动手步骤

1. 拔下 USB。核对实物芯片型号。MAX98357A 用标准 Philips I²S，MAX98357B 用左对齐格式。本章示例针对 A 型。 [Analog Devices MAX98357A/B 数据手册](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX98357A-MAX98357B.pdf)
2. 把功放 `BCLK` 接 GPIO12，`LRC/LRCLK` 接 GPIO13，`DIN` 接 GPIO14。先按模组丝印确认 VIN 范围及供电来源能带动模块，再接 VIN 和共地。扬声器额定阻抗和功率也按实物核对，两线分别接功放 `SPK+` 和 `SPK−`，两个输出端均与 GND 隔开。
3. 保留功放模块的出厂增益和声道配置。若模块有 `SD` 或 `GAIN` 脚，它们的含义是功放关断/模式或增益，按模块说明处理。此处给左右声道送相同的样本，方便适配单扬声器的声道选择。
4. 上传下方 sketch，在串口监视器发送字母 `t`。使用 32 位时隙和双声道，让今天的时钟格式能沿用到麦克风章节。 [乐鑫 ESP_I2S 接口源码](https://github.com/espressif/arduino-esp32/blob/3.3.7/libraries/ESP_I2S/src/ESP_I2S.h)

## 播放 150 毫秒提示音

```cpp
#include <Arduino.h>
#include <ESP_I2S.h>
#include <math.h>

constexpr uint32_t SAMPLE_RATE = 16000;
constexpr size_t TONE_FRAMES = SAMPLE_RATE * 150 / 1000;
constexpr size_t BLOCK_FRAMES = 128;
I2SClass audio;
bool audioReady = false;

bool playTone() {
  int32_t block[BLOCK_FRAMES][2];

  for (size_t offset = 0; offset < TONE_FRAMES;) {
    const size_t remaining = TONE_FRAMES - offset;
    const size_t count = remaining < BLOCK_FRAMES ? remaining : BLOCK_FRAMES;
    for (size_t index = 0; index < count; ++index) {
      const float phase = 6.2831853f * 440.0f * (offset + index) / SAMPLE_RATE;
      const int32_t sample = static_cast<int32_t>(33554432.0f * sinf(phase));
      block[index][0] = block[index][1] = sample;
    }
    const size_t bytes = count * sizeof(block[0]);
    if (audio.write(reinterpret_cast<const uint8_t *>(block), bytes) != bytes) {
      return false;
    }
    offset += count;
  }
  return true;
}

void setup() {
  Serial.begin(115200);
  audio.setPins(12, 13, 14);
  audioReady = audio.begin(I2S_MODE_STD, SAMPLE_RATE,
                           I2S_DATA_BIT_WIDTH_32BIT, I2S_SLOT_MODE_STEREO);
  if (!audioReady) {
    Serial.println("I2S init failed");
  }
}

void loop() {
  if (audioReady && Serial.read() == 't' && !playTone()) {
    Serial.println("I2S write failed");
  }
}
```

16 kHz 表示每秒 16,000 个双声道帧。每帧两个 32 位时隙，位时钟约为 `16,000 × 2 × 32 = 1.024 MHz`。这里的音量由样本振幅控制，示例从远低于满幅的电平起步。

## 卡住时

有时钟但无声时，先核对 `DIN` 方向、功放供电、模式脚和扬声器端子。有声时板子却重启，优先查供电和接触，保存重启时的完整日志再改动音频代码。

## 今日验收

发送一次 `t`，扬声器播出一声短提示音。记录功放芯片型号、VIN 来源、扬声器规格和三个信号 GPIO。

---

[上一章 · 让表情和按键同时工作](../day04/README.md) · [全书目录](../README.md) · [下一章 · 让麦克风听见声音](../day06/README.md)
