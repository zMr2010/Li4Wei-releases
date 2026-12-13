# 理四维 Li4Wei

在三维切片里探索四维世界。戴上头显，转动切片寻找出口，观察四维物体经过时留下的形状。

[下载 v1.2.2 APK](https://github.com/zMr2010/Li4Wei-releases/releases/download/v1.2.2/Li4Wei-v1.2.2.apk)

[查看 v1.2.2 更新说明](https://github.com/zMr2010/Li4Wei-releases/releases/tag/v1.2.2)

[下载上一版 v1.2.1 APK](https://github.com/zMr2010/Li4Wei-releases/releases/download/v1.2.1/Li4Wei-v1.2.1.apk)

安装包适用于支持 OpenXR 的 PICO 和 Meta Quest ARM64 头显。开启开发者模式与 USB 调试后，可在电脑上安装。

```sh
adb install -r Li4Wei-v1.2.2.apk
```

## v1.2.2

- 关内重绘活动区时暂停游戏。确认后，场景在你现在站的位置周围重新铺开，保留关内进度和切片角度。取消绘制可继续使用原活动区。
- 伸出任一只手握拳，往回拉就前进，向前推就后退。左右或斜向拉动时，角色沿相反方向移动。松开再抓可以开始下一次。
- 抓握、摇杆和键盘移动都保持贴地。抬头、低头不会带着角色升降，真实蹲下和起身仍会改变视野高度。取消了 Space 和 Shift 的升降操作，Shift+Tab 仍可选中上一项。

已有正式版可直接覆盖升级，保留游戏进度。
