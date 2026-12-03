# 第 08 天 · 录下一句话并回放

## 学习目标

理解 PCM 是连续的有符号样本。以 16 kHz、16 位单声道保存 1 秒，占用 `16000 × 2 = 32000` 字节。麦克风和功放可以共享 32 位 I²S 时隙，应用内部仍可保存更紧凑的 16 位音频。

## 动手步骤

1. 断电后同时接功放和麦克风。将 ESP32-S3 GPIO12 分到功放 `BCLK` 和麦克风 `SCK`，GPIO13 分到功放 `LRC` 和麦克风 `WS`。功放 `DIN` 与麦克风 `SD` 分别接 GPIO14 和 GPIO15，两条数据线各走各的 GPIO。
2. 本练习一次只开接收或发送。录音先初始化 RX，采完调用 `end()`，再初始化 TX。重复同一轮可以拿到新的录音缓冲。录音初期丢弃约 320 毫秒的样本，让麦克风先接到稳定的时钟。 [INMP441 启动与采样时序](https://invensense.tdk.com/wp-content/uploads/2015/02/INMP441.pdf#page=11)
3. 把左时隙缩成有符号 16 位。播放时把一份样本填入左右两个 32 位时隙并降低音量。保存录音数组为全局或静态，避免把约 32 KB 的数组放进函数栈。

## 录音回放 sketch

上传后打开串口监视器，发送 `r`。看到 `Speak now` 再说短语，程序会采约一秒后自动回放。

```cpp
#include <Arduino.h>
#include <ESP_I2S.h>

constexpr uint32_t SAMPLE_RATE = 16000;
constexpr size_t BLOCK_FRAMES = 128;
I2SClass audio;
int16_t clip[SAMPLE_RATE];
int32_t block[BLOCK_FRAMES][2];

bool beginAudio(bool receive) {
  audio.setPins(12, 13, receive ? -1 : 14, receive ? 15 : -1);
  return audio.begin(I2S_MODE_STD, SAMPLE_RATE,
                     I2S_DATA_BIT_WIDTH_32BIT, I2S_SLOT_MODE_STEREO);
}

bool readMicBlock() {
  return audio.readBytes(reinterpret_cast<char *>(block),
                         sizeof(block)) == sizeof(block);
}

bool recordClip() {
  if (!beginAudio(true)) {
    return false;
  }

  for (size_t warmup = 0; warmup < 40; ++warmup) {
    if (!readMicBlock()) {
      audio.end();
      return false;
    }
  }
  Serial.println("Speak now");

  for (size_t offset = 0; offset < SAMPLE_RATE; offset += BLOCK_FRAMES) {
    if (!readMicBlock()) {
      audio.end();
      return false;
    }
    for (size_t index = 0; index < BLOCK_FRAMES; ++index) {
      clip[offset + index] = static_cast<int16_t>(block[index][0] / 65536);
    }
  }
  audio.end();
  return true;
}

bool playClip() {
  if (!beginAudio(false)) {
    return false;
  }

  for (size_t offset = 0; offset < SAMPLE_RATE; offset += BLOCK_FRAMES) {
    for (size_t index = 0; index < BLOCK_FRAMES; ++index) {
      const int32_t sample = static_cast<int32_t>(clip[offset + index]) * 16384;
      block[index][0] = block[index][1] = sample;
    }
    if (audio.write(reinterpret_cast<const uint8_t *>(block),
                    sizeof(block)) != sizeof(block)) {
      audio.end();
      return false;
    }
  }
  // 在独立练习中留一点时间给发送队列播完尾部。
  delay(150);
  audio.end();
  return true;
}

void setup() {
  Serial.begin(115200);
}

void loop() {
  if (Serial.read() == 'r' && (!recordClip() || !playClip())) {
    Serial.println("Audio round trip failed");
  }
}
```

这个配置里 `16000 / 128 = 125`，每次读写完整一块。如果你调整时长或块大小，最后一个块可能不足 128 帧，需要按剩余帧数处理。独立练习里的 `delay(150)` 用于留出播放尾部时间，第 9 天用计时状态替换它。

## 卡住时

只听见噪声时检查第 6 天的音量曲线是否仍正常，再查左右时隙和 PCM 符号。语速不对，先核对收发是不是都用 16 kHz。最后一个音节被截断时，确认没有在写入最后一块后立即关闭 I²S。

## 今日验收

发送一次 `r`，能从扬声器听出刚录下的短语。记录收发格式、数据引脚和缓冲区大小。

---

[上一章 · 拼出第一版交互](../day07/README.md) · [全书目录](../README.md) · [下一章 · 用状态机串起一次交互](../day09/README.md)
