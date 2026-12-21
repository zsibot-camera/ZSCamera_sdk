# ZSCamera SDK v1.0.5

发布日期：2026-12-21
协议版本：UVDP 2
最低工具版本：ZSViewer **2.1.5**（S100 必需；其他目标仍可用 2.1.4+）

本版新增 **D-Robotics RDK S100P** 平台适配与 `s100` 目标交付包，并同步重建
`host` 包。`agx-thor` 继续使用 v1.0.4，`orin-nx` 继续使用 v1.0.1（本版未在对应
板端重建）；RV1126B 仍在内部验证，暂不发布公开包。

## 下载

| 目标 | SDK 开发包 | 运行时包 | 工具包 |
|---|---|---|---|
| host | `zscamera-sdk-1.0.5-linux-x86_64-host-dev.tar.gz` | — | `zscamera-tools-1.0.5-linux-x86_64-host.tar.gz` |
| s100 | `zscamera-sdk-1.0.5-linux-aarch64-s100-dev.tar.gz` | `zscamera-runtime-1.0.5-linux-aarch64-s100.tar.gz` | `zscamera-tools-1.0.5-linux-aarch64-s100.tar.gz` |

校验：下载 `SHA256SUMS` 后执行 `sha256sum -c SHA256SUMS`；资产清单见
`v1.0.5.json`（与仓库 `manifests/v1.0.5.json` 一致）。

## 兼容性

| 目标 | 系统 | 加速/运行时 | 模型 | 工具 |
|---|---|---|---|---|
| host | Ubuntu 22.04+ (x86_64) | 无硬件后端（桩/回放） | — | ZSViewer 2.1.5 |
| s100 | RDK S100P V1P0 / Ubuntu 22.04.5 / kernel 6.1.158-rt | Horizon BPU 2.2.15（hbDNN 3.13.6，单核 `nash-e`）+ JPU | `dstereo_s100_320_640_352_v2.4.hbm`（不随公开包） | ZSViewer 2.1.5 |

## 新增

- **S100 平台 profile / 配置**：`PlatformKind::S100`、`s100`（别名 `s100p`、
  `rdk_s100`、`drobot_s100`）、`config/s100.conf` 与 `s100` CMake preset。
- **Horizon BPU 双目深度引擎**：`S100DepthEngine`（后端 `s100_bpu`）使用
  hbDNN/hbUCP 加载 `.hbm`，输入 4 个 NV12 U8 tensor（640×352），校验 stride/shape，
  输出 `u16_mm_zlib` 深度；独立推理约 10.3–11.2 ms/帧，流深度 15 fps。
- **Horizon JPU 硬件 JPEG**：`JpuJpegEncoder` 直接从 NV12 编码（1920×1280 q85
  约 2.16 ms/帧、262,680 B）；连续失败 3 次回退 OpenCV 并打印日志。
- **NV12 校正输入**：`RectifiedStereoSource` 支持 NV12 Y/UV 半分辨率 remap；
  `V4L2Source` 支持 `source.capture_format=nv12`。S100 当前使用 CPU NV12 remap
  （640×352，双线程实测 3.48–3.60 ms/对，277–289 fps）。
- **构建与出包**：`ZSCAMERA_WITH_BPU` / `ZSCAMERA_WITH_JPU` 选项；
  `scripts/package.sh --preset s100`；runtime 仅携带 `s100.conf`，公开包新增
  `docs/platform-s100.md`；`device.status` 与工具输出包含 `bpu`/`jpu`。
- 回归记录：`docs/ai_regression.xlsx`（功能清单、回归验证记录、遗留与风险）。

## 已知问题与限制

- **S100 正式标定缺失**：当前 S100 双目模组未做正式标定；验证曾临时借用另一对
  OG02D10 模组的 KL4/KB4 标定，校正图存在几何错位，深度/点云数值不可作为精度
  验收。正式使用前必须重新标定当前模组并替换 `--calib` / `calib.file`。
- **S100 硬件校正路径不可用**：平台有 VPF GDC/VDSP 单元，但当前 BSP/用户态 SDK
  中 `HB_UCP_ENABLE_GDC_BACKEND_CORE_NUM` 上限为 0、remap 提交返回 `-100001`，
  `/dev/vdsp0` 不可用，因此当前为 LEVEL 3 CPU NV12 remap 降级；后续厂商开放
  GDC/VDSP 后应迁移回硬件路径。
- **S100 Flash 标定与 OTA 未启用**：`calib.flash.enabled=false`、
  `ota.enabled=false`；仅支持 JSON 标定与固定模型，不支持深度档位热切换。
- **不确定度掩码未启用**：`disp/spx` 后处理暂未使用 `initdisp/initspx`
  （`uncertainty_th`）掩码，低置信度区域可能保留噪声。
- **模型不随公开包分发**：S100 `.hbm` 与 Orin/Thor TensorRT engine、RV1126B
  RKNN 不可混用；升级 S100 系统后需重新确认 hbDNN/BPU 版本并复测。

## 验证

- 主机：`ctest` 33/33 通过。
- S100 板端（原生构建，BPU+JPU）：`ctest` 33/33 通过；双 OG02D10 1920×1280 NV12
  30 fps，GMSL2 FSYNC skew 实测约 18 µs；实时流彩色 30 fps（`jpeg=jpu`）、深度
  15 fps、`dropped=0`；ZSViewer 2.1.5 自动识别 `s100`，快照/录制链路通过。
- 交付包检查：`tar -tzf` 无 `src/`、`tests/`、`scripts/`、`CMakeCache.txt`、
  `.debug`；包内文档无内部路径；host dev 包 `find_package(zscamera)` 最小程序
  编译运行输出 `zscamera 1.0.5`，s100 dev 包在 RDK S100P 上编译运行输出
  `zscamera 1.0.5 platform=s100`；`SHA256SUMS` 自检通过。

## 升级说明

- UVDP 协议仍为 v2，与 SDK 1.0.x 客户端/工具兼容；S100 识别与界面需 ZSViewer
  2.1.5（2.1.4 及更早版本会把 S100 当 Orin 处理，不应交付客户用于 S100）。
- Orin NX / AGX Thor / RV1126B 的既有配置与模型无需变更；`agx-thor` 当前仍用
  v1.0.4、`orin-nx` 仍用 v1.0.1。模型/engine 未重新生成。
- S100 部署需准备当前模组标定 JSON 与对应 `.hbm` 模型，按 `docs/platform-s100.md`
  启动并在完成正式标定后验收。
