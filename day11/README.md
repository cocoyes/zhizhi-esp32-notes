# 第 11 天 · 联调整机与恢复上电

## 学习目标

能在整机出问题时用证据缩小范围，再做一次从上电开始的验收。今天优先修复一个会打断演示的故障。

## 动手步骤

1. 用已知可工作的 USB 数据线和电源，从断电重新上电。记录启动后第一行日志、待机表情是否出现以及触发问题的那一步。
2. 在 `setup()` 中加入下面的日志片段。启动后打印一次即可。若看到重启，保留复位原因和重启前日志。ESP-IDF 的复位原因可以辅助区分上电、欠压、看门狗和其他重启。 [乐鑫杂项系统 API 中文文档](https://docs.espressif.com/projects/esp-idf/zh_CN/stable/esp32s3/api-reference/system/misc_system_api.html)
3. 先按下表选一条诊断路径。回到对应的单模块 sketch，确认能重现或排除，再回整机改动一次。保留第 7 天的原型和第 8 天的录放音演示作为参照。

```cpp
// 放在整机 sketch 顶部
#include <esp_system.h>

// 放在 setup() 中，Serial.begin() 之后
Serial.printf("reset=%d, heap=%lu, psram=%lu\n",
              static_cast<int>(esp_reset_reason()),
              static_cast<unsigned long>(ESP.getFreeHeap()),
              static_cast<unsigned long>(ESP.getPsramSize()));
```

| 现象 | 先做的定位 |
| --- | --- |
| 一播放就重启 | 降低音量观察，核对 USB 电源、功放 VIN、共地和跳线；查看是否出现欠压复位。 |
| OLED 与音频分开正常，合起来黑屏 | 对照 GPIO 表找重复分配；确认共地与 OLED 总线没有被其他初始化重新配置。 |
| 录到了旧声音或有开头爆音 | 对照第 8 天的 RX 重新初始化和预热丢弃；确认提示音结束后才采集。 |
| 进入聆听后界面卡住 | 查 I²S 初始化结果、每块字节数与超时处理，检查是否把整段录音写成阻塞循环。 |
| 音频断断续续 | 减少逐样本日志和录音期间的整屏刷新；若仅在忙碌时断续，关注 I²S 分块与 OLED 更新的耗时。 |

## 今日验收

断电再上电，从待机完成一轮离线交互，最后回到待机。记录一个已定位并修复的问题及其证据；若本次没有遇到故障，可以只记录启动和状态流转日志。

---

[上一章 · 给机器人加上本地回应](../day10/README.md) · [全书目录](../README.md) · [下一章 · 用 Wi-Fi 访问本地服务](../day12/README.md)
