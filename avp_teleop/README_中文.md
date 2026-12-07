# Apple Vision Pro 遥操作——NX 选配参考

[English](README.md) · [NX 使用说明](../README.md)

这些脚本通过 Vision Pro 手部追踪控制 Isaac Gym 中的 D1 模型，或回放已保存的数据。**此流程尚未在 Jetson Orin NX 验收。**请使用独立的兼容环境，准备 Isaac Gym Preview 4、D1 SDK、Pinocchio、SciPy 和 dex-retargeting；实时追踪还需要 `avp_stream` 和 Vision Pro 连接。随附 SDK wheel 仅适用于 ARM64。

从仓库根目录，使用该环境的 Python 运行：

```bash
python avp_teleop/d1_isaac_control.py --ip VISION_PRO_IP
python avp_teleop/d1_isaac_replay.py
```

将 `VISION_PRO_IP` 替换为设备地址。实时追踪时，在窗口中按 **S** 标定并开始操作；不传 `--ip` 时不接收 Vision Pro 输入。回放会自动循环，可通过 `ReplayCfg.tracking_data_path` 选择数据。
