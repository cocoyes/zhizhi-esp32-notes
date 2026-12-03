# 第 04 天 · 让表情和按键同时工作

## 学习目标

让输入、动画和绘制共享一个 `loop()`。每次循环更新各自的状态，按键响应就不会被一段长时间的眨眼等待拖住。

## 动手步骤

1. 断电接入另外两颗按键。参照接线表，将 GPIO4、5、6 依次用作交互、切表情、静音。将第 2 天的三项消抖状态分别保存在每颗按键自己的变量或结构体里。
2. 保留第 3 天的 OLED 初始化。把绘图放到 `renderFace()`，接受表情、睁闭眼和静音标志。眨眼时把两个实心圆改成两段短横线。
3. 每次 `loop()` 先扫描按键，再推进眨眼，最后检查画面是否需要刷新。切换表情和静音也设置同一个 `screenDirty` 标志。只刷新脏画面，可以减少 I²C 传输对按键扫描频率的影响。

## 眨眼计时片段

这段代码可以放进第 3 天的 sketch。创建 `renderFace()` 后，在 `loop()` 里调用眨眼更新，并在 `screenDirty` 时重画、清除标志。初始眨眼间隔为 2500 毫秒，闭眼维持 120 毫秒。

```cpp
bool eyesClosed = false;
bool screenDirty = true;
uint32_t lastEyeChange = 0;

void updateBlink(uint32_t now) {
  const uint32_t interval = eyesClosed ? 120 : 2500;
  if (now - lastEyeChange >= interval) {
    eyesClosed = !eyesClosed;
    lastEyeChange = now;
    screenDirty = true;
  }
}
```

128×32 单色画面的像素缓冲区有 512 字节。在 100 kHz I²C 下，整屏传输约需几十毫秒，所以调度颗粒度还受到绘制和总线耗时影响。每次只对具体的状态变化刷新，就容易看懂输入到画面的延迟来自哪里。

## 卡住时

如果闭眼时按键按了没反应，先检查是否还在用 `delay()` 保持闭眼，以及是否每次循环都在传整屏。用第 2 天的 `pressed` 日志确认事件确实送到了动画代码。

## 今日验收

自动眨眼期间，按一下切表情键，屏幕能及时切换。笔记里记录三颗按键的 GPIO 和自己的循环顺序。

---

[上一章 · 用 I²C 点亮 OLED](../day03/README.md) · [全书目录](../README.md) · [下一章 · 让扬声器播放提示音](../day05/README.md)
