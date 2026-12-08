# ZSCamera SDK v1.0.4

发布日期：2026-12-08。本版汇总 1.0.1 以来的改动，重点是**标定只认模组 UVC1
Flash、未标定降级出流**，以及**深度模型档位运行时热切换**。发布 `host` /
`agx-thor` 的 dev/runtime/tools 包；`orin-nx` 生产包需在 Orin NX 板端重新构建
验收后补发，当前继续使用 v1.0.1。

## 资产

### host（x86_64）

- `zscamera-sdk-1.0.4-linux-x86_64-host-dev.tar.gz`
- `zscamera-tools-1.0.4-linux-x86_64-host.tar.gz`

### AGX Thor（aarch64，VPI4 + TensorRT + NVJPG）

- `zscamera-sdk-1.0.4-linux-aarch64-agx-thor-dev.tar.gz`
- `zscamera-runtime-1.0.4-linux-aarch64-agx-thor.tar.gz`
- `zscamera-tools-1.0.4-linux-aarch64-agx-thor.tar.gz`

校验和：`SHA256SUMS`；资产清单：`v1.0.4.json`。

## 亮点

- **标定只认模组 Flash**：AGX Thor 默认配置移除 `rectify.calibration_file`
  JSON 回退。换模组后读取的是该模组 UVC1 Flash 中的标定，不会借用别的模组
  文件。
- **未标定降级出流**：Flash 读失败或记录损坏时不再启动失败；跳过校正继续
  出流，META 标记 `calibration.valid=false`。未标定时 `fx`/`baseline` 不再
  回退到示例常量，米制深度保持无效（0），不输出错误尺度。
- **模型档位热切换**：`depth.model.get` 查询档位与当前模型；`depth.model.set`
  先加载并校验新 engine，成功后落盘并热切换。采集、彩色流与校正不中断，失败
  保持旧引擎。
- **ROS 服务账号修复**：板端无 `nvidia` 账号时优先使用 `robot`，服务 drop-in
  自动生成；Fast DDS 共享内存同账号运行。
- **模型三档 / Orin 限速**：`light` / `balanced` / `performance` 三档；Orin NX
  深度默认 5 FPS，双目配对门限 33 ms。

## 验证

- 主机：`ctest` 32/32 通过。
- AGX Thor：板端原生构建，`ctest` 32/32 通过；Flash 标定正常出流（META
  `calibration.valid=true`，`source=flash`）；模拟 Flash 读失败时以
  `calibration.valid=false` 降级出流，校正关闭、深度无效。
- 包内容检查：无 `src/`、`tests/`、`scripts/`、`CMakeCache.txt`、`.debug`，
  资产 `sha256` 全部校验通过。

## 安装

```bash
# 板端 runtime
sudo mkdir -p /opt/zscamera
sudo tar -xzf zscamera-runtime-1.0.4-linux-aarch64-agx-thor.tar.gz \
    -C /opt/zscamera --strip-components=1
sudo /opt/zscamera/bin/zscamera_stream --config /opt/zscamera/config/agx_thor.conf

# 诊断工具
tar -xzf zscamera-tools-1.0.4-linux-aarch64-agx-thor.tar.gz
./tools/bin/zscamera_probe <board-ip>:9600
```

标定只从模组 Flash 读取；未标定模组可正常出流，但彩色未校正、深度无效。
标定写入方法见包内 `docs/calibration.md`。

## 已知限制

- `orin-nx` 1.0.4 未在 Orin NX 板端构建验收，本版不发布；请继续使用 v1.0.1。
- 公开包不随附模型/engine；engine 与目标板 GPU/TensorRT 版本绑定，换板必须
  重新生成。
- RV1126B 目标源码已支持，P3 板端验收完成前不发布公开包。
