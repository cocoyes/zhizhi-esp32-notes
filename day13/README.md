# 第 13 天 · 用一段录音试通联网回应

## 学习目标

选做。把一秒录音交给电脑，再把电脑返回的音频交给功放。本章用录音回传练习设备和服务之间的协议，通了以后再尝试语音识别和语音合成。

## 约定音频格式

沿用第 8 天的 `clip`。固定为 16 kHz、16 位有符号小端 PCM、单声道，1 秒固定 32,000 字节。用 `POST /audio` 上传，返回同格式的原始 PCM 数据。等链路确认后，服务侧可以给字节加 WAV 容器以交给其他工具。 [Python wave 中文文档](https://docs.python.org/zh-cn/3.12/library/wave.html)

## 在电脑启动音频回传练习

把下面程序存为 `echo_audio.py`。把局域网 IP 替换成第 12 天实际使用的电脑地址，关闭第 12 天的静态服务后运行 `python echo_audio.py`。

```python
from http.server import BaseHTTPRequestHandler, HTTPServer

CLIP_BYTES = 32000


class AudioEcho(BaseHTTPRequestHandler):
    def do_POST(self):
        if self.path != "/audio":
            self.send_error(404)
            return
        if self.headers.get("Content-Length") != str(CLIP_BYTES):
            self.send_error(400, "Expected one second of PCM")
            return

        self.connection.settimeout(5)
        try:
            audio = self.rfile.read(CLIP_BYTES)
        except TimeoutError:
            self.send_error(408, "Audio read timed out")
            return
        if len(audio) != CLIP_BYTES:
            self.send_error(400, "Incomplete PCM")
            return

        self.send_response(200)
        self.send_header("Content-Type", "application/octet-stream")
        self.send_header("Content-Length", str(len(audio)))
        self.end_headers()
        self.wfile.write(audio)


HTTPServer(("192.168.1.20", 8000), AudioEcho).serve_forever()
```

## ESP32 端接入顺序

1. 保持第 12 天的 Wi-Fi 连接，把 HTTP 地址改为 `http://电脑IP:8000/audio`。只有 RX 停止且录满 1 秒才发送。
2. 用 `http.addHeader("Content-Type", "application/octet-stream")`，再调用 `http.POST(reinterpret_cast<uint8_t *>(clip), sizeof(clip))`。沿用连接与读取超时。 [Arduino-ESP32 HTTPClient 接口](https://github.com/espressif/arduino-esp32/blob/3.3.7/libraries/HTTPClient/src/HTTPClient.h)
3. 检查状态码为 200 且 `http.getSize()` 恰好等于 `sizeof(clip)`。再从 `http.getStream()` 把响应读回 `clip`，确认实际读满才调用第 8 天的 `playClip()`。无论结果怎样都结束本次 HTTP 请求。因为 POST 已发完，响应可复用同一个数组。
4. 如果要接到第 9 天的整机，录完后先显示等待图标，网络失败就走第 10 天的本地短句。初次集成用有超时的同步请求；若联网期间也要即时响应按键，再考虑后台处理网络请求。

回传成功后，扩展路线是让电脑把 PCM 封装成 WAV 或转换到识别服务需要的格式，识别文本、生成回答，再把合成的声音转换回设备支持的 PCM。先在电脑上听到合成结果，再增加设备端的响应长度处理。

## 今日验收

发一次录音，电脑记录 `POST /audio` 返回 200，ESP32 能播出收到的声音。笔记里写下双方约定的采样格式和字节数。

---

[上一章 · 用 Wi-Fi 访问本地服务](../day12/README.md) · [全书目录](../README.md) · [下一章 · 完成演示并整理学习笔记](../day14/README.md)
