# 第 12 天 · 用 Wi-Fi 访问本地服务

## 学习目标

选做。区分“连上 Wi-Fi”“拿到 IP”和“能访问电脑服务”三个阶段。ESP32-S3 通过 2.4 GHz Wi-Fi 连接，电脑和开发板需要在可以互访的局域网内。 [乐鑫 ESP32-S3 Wi-Fi 中文概览](https://docs.espressif.com/projects/esp-idf/zh_CN/latest/esp32s3/api-guides/wifi-driver/overview.html)

## 在电脑启动一个本地服务

用 PowerShell 在专门的练习目录里创建一个只含固定短文本的文件，启动 Python 的静态 HTTP 服务。用 `ipconfig` 找到电脑当前局域网网卡的 IPv4，把下方示例地址替换成该地址。 [Python http.server 中文文档](https://docs.python.org/zh-cn/3.12/library/http.server.html)

```powershell
New-Item -ItemType Directory -Path esp32-http-demo
Set-Content -LiteralPath esp32-http-demo/reply.txt -Value 'hello from PC' -Encoding ascii
python -m http.server 8000 --bind 192.168.1.20 --directory esp32-http-demo
```

先用电脑浏览器打开 `http://192.168.1.20:8000/reply.txt`，确认服务监听在预期的局域网地址。所用端口保持与 Arduino sketch 一致。

## ESP32 请求示例

把示例地址、SSID 和密码换成练习环境的值。真实 Wi-Fi 密码留在本地 sketch 配置中，归档学习笔记时使用占位符。

```cpp
#include <Arduino.h>
#include <WiFi.h>
#include <HTTPClient.h>

void setup() {
  Serial.begin(115200);
  WiFi.mode(WIFI_STA);
  WiFi.begin("YOUR_SSID", "YOUR_PASSWORD");

  const uint32_t startedAt = millis();
  while (WiFi.status() != WL_CONNECTED && millis() - startedAt < 12000) {
    delay(100);
  }
  if (WiFi.status() != WL_CONNECTED) {
    Serial.println("Wi-Fi timed out");
    return;
  }

  Serial.print("ESP32 IP: ");
  Serial.println(WiFi.localIP());
  WiFiClient network;
  HTTPClient http;
  if (!http.begin(network, "http://192.168.1.20:8000/reply.txt")) {
    Serial.println("HTTP setup failed");
    return;
  }
  http.setConnectTimeout(3000);
  http.setTimeout(3000);
  const int status = http.GET();
  Serial.printf("HTTP status: %d\n", status);
  if (status == HTTP_CODE_OK) {
    Serial.println(http.getString());
  }
  http.end();
}

void loop() {}
```

`delay()` 服务于这个一次性联网实验。以后接入整机时，在状态机里安排联网等待和超时后的本地回应。 [乐鑫 Arduino-ESP32 Wi-Fi API](https://docs.espressif.com/projects/arduino-esp32/en/latest/api/wifi.html) · [乐鑫 HTTPClient 示例](https://github.com/espressif/arduino-esp32/tree/master/libraries/HTTPClient/examples/BasicHttpClient)

## 卡住时

拿不到 IP 先核对 SSID、密码和 2.4 GHz 网络。电脑能访问、开发板超时时，依次检查代码里是否是电脑的 IPv4、端口是否匹配、防火墙是否允许该局域网入站，以及访客网络是否隔离设备。返回 `404` 说明已连接到服务，去核对文件路径。

## 今日验收

ESP32 的串口打印 `HTTP status: 200` 和 `hello from PC`。记下地址、端口和连接失败的区分方法，练习结束后用 Ctrl+C 关闭电脑服务。

---

[上一章 · 联调整机与恢复上电](../day11/README.md) · [全书目录](../README.md) · [下一章 · 用一段录音试通联网回应](../day13/README.md)
