# FramePulse 帧脉

轻量、纯文字、无背景的 Windows 性能监控悬浮窗，类似游戏加加 / 微星小飞机。

![悬浮窗预览](docs/overlay_preview.png)

![设置界面](docs/settings.png)

## 下载

[FramePulse-1.0.zip](FramePulse-1.0.zip)（约 21 MB，含 Python/Tk/Pillow/PresentMon，无需安装 Python）

SHA256：`BD8F23A66C599D097C8B4FE9F2FA2A82063557C093942893B7A6DE663CB555B0`


## 1.0 笔记本修复

- NVML 数据丢失后每 5 秒自动重新初始化，游戏崩溃/TDR 后无需重启软件。
- CPU 温度：PDH 不可用时后台尝试 ACPI WMI，再尝试 LHM/OHM WMI。
## 功能

- CPU / GPU 使用率、频率、温度、功耗、内存、显存、磁盘、网络
- FPS 与 1% Low（Intel PresentMon，需要管理员权限）
- 纯文字、无背景；标签近白色、数值琥珀色
- 固定左右边界，数值位数变化不移动窗口
- 演示模式、托盘、全局热键、鼠标穿透锁定
- 默认 1 秒采样；悬浮窗隐藏时停止采样和渲染

## 使用

1. 解压 `FramePulse-1.0.zip`
2. 双击 `启动 FramePulse.cmd` 或 `FramePulse\FramePulse.exe`
3. 启动时选择管理员权限（FPS / CPU 温度需要）
4. 任务管理器“进程”页名称显示 **FramePulse**

### Smart App Control

自定义 `FramePulse.exe` 未签名，需要关闭 Smart App Control 才能运行。
关闭 SAC 后无法直接重新开启（需重置 Windows）。

### CPU 温度说明

CPU 温度通过 Windows PDH 的 ACPI 热区读取，带 `~` 表示近似值；台式机主板可能只暴露环境温度。没有可靠传感器时显示“不支持”，不会伪造数据。GPU 温度通过 NVML，CPU 功耗通过 Windows Energy Meter / Intel RAPL。

## 兼容性

- Windows 10 / 11 64 位
- NVIDIA RTX 3060 Laptop / RTX 4070 SUPER 等 NVIDIA 显卡
- Intel CPU（占用、频率、RAPL 功耗）

## 许可

FramePulse 源代码与文档：MIT，见 `LICENSE`。
第三方组件：见 `THIRD_PARTY_NOTICES.md` 与 `docs/` 中的许可证文件。



