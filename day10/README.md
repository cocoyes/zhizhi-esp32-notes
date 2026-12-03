# 第 10 天 · 给机器人加上本地回应

## 学习目标

给机器人加入预录的本地回应。将`静音`作为独立设置处理，让显示和交互状态在静音时也能正常工作。

## 准备一句本地短语

用电脑录制“我在呢”或你喜欢的短句。通过音频编辑器导出为 `16,000 Hz、单声道、有符号 16 位 PCM WAV`，先剪掉长空白，保留约一秒。WAV 文件内含格式和数据块，程序应抽取 PCM 样本交给 I²S。 [Python 中文文档 · wave](https://docs.python.org/zh-cn/3.12/library/wave.html)

把下面脚本保存成 `make_reply.py`，和 `reply.wav` 放在同一目录后运行 `python make_reply.py`。它会检查格式，然后生成可供 Arduino sketch 引用的 `reply_pcm.h`。

```python
import struct
import wave
from pathlib import Path

with wave.open("reply.wav", "rb") as source:
    audio_format = (
        source.getframerate(),
        source.getnchannels(),
        source.getsampwidth(),
    )
    if audio_format != (16000, 1, 2):
        raise SystemExit("Export as 16 kHz, mono, signed 16-bit PCM WAV")
    raw_samples = source.readframes(source.getnframes())

samples = [value for (value,) in struct.iter_unpack("<h", raw_samples)]
if not samples:
    raise SystemExit("The WAV file contains no samples")

rows = [
    "  " + ", ".join(map(str, samples[start:start + 12]))
    for start in range(0, len(samples), 12)
]
header = "#pragma once\n#include <stdint.h>\n"
header += "static const int16_t kReplyPcm[] = {\n" + ",\n".join(rows) + "\n};\n"
Path("reply_pcm.h").write_text(header, encoding="utf-8")
```

## 动手步骤

1. 把生成的 `reply_pcm.h` 放到整机 sketch 目录，使用 `#include "reply_pcm.h"`。在播放逻辑中传入待播样本指针和样本数量。回放模式传入 `clip`，陪伴模式传入 `kReplyPcm`，其样本数用 `sizeof(kReplyPcm) / sizeof(kReplyPcm[0])` 得出。
2. 音频素材长度通常无法被 128 整除。填充 I²S 块时按 `min(128, 剩余样本数)` 取样，并用有效帧数计算写入字节数。沿用第 8 天的低音量转换。
3. 静音键切换 `muted`。在进入回应状态前读取它，静音时依旧绘制回应表情，维持短暂时间后回到待机，跳过 TX 初始化。若希望播放中也能静音，可在第 9 天的逐块推进里尽快关闭 TX 或发送剩余的静音样本。切表情键仍只影响待机时的脸。

## 卡住时

播放出的音高不对时核对 WAV 导出采样率和 TX 采样率。提示音正常却播不清短句时，核对头文件里是有符号 PCM 数值，并检查最后一块的帧数和尾部等待。

## 今日验收

关闭静音时触发交互能听到本地短句，开启静音后触发同一交互仍有屏幕反馈。把它当一轮验收。记下语音素材格式及从哪处切换回放与预录回应。

---

[上一章 · 用状态机串起一次交互](../day09/README.md) · [全书目录](../README.md) · [下一章 · 联调整机与恢复上电](../day11/README.md)
