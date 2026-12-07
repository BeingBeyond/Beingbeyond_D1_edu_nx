# Apple Vision Pro Teleoperation — Optional NX Reference

[中文版](README_中文.md) · [NX guide](../README.md)

These scripts control a D1 model in Isaac Gym using Vision Pro hand tracking or replay a saved recording. **This workflow has not been validated on Jetson Orin NX.** Use a separate compatible environment with Isaac Gym Preview 4, the D1 SDK, Pinocchio, SciPy and dex-retargeting; live tracking also needs `avp_stream` and a Vision Pro connection. The bundled SDK wheels are ARM64 only.

From the repository root, using the Python interpreter for that environment:

```bash
python avp_teleop/d1_isaac_control.py --ip VISION_PRO_IP
python avp_teleop/d1_isaac_replay.py
```

Replace `VISION_PRO_IP` with the device address. In the live viewer, press **S** to calibrate and start. The replay loops automatically; `ReplayCfg.tracking_data_path` selects the recording. Without `--ip`, live control starts without Vision Pro input.
