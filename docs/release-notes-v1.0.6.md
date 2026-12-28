# ZSCamera SDK v1.0.6

发布日期：2026-12-28
协议版本：UVDP 2
最低工具版本：ZSViewer **2.1.6**（Orin 三档 CLI/Flash 标定/S600 识别与 ROS 配套）；
S100 继续使用 2.1.5，AGX Thor / RV1126B 基础连接可用 2.1.4。

本版发布 `host`、`orin-nx` 的 dev/runtime/tools 包，并首次提供 Orin NX 1.0.6 生产
运行包（VPI3 + NVBUF + NVJPEG）。`s100` 继续使用 v1.0.5，`agx-thor` 继续使用
v1.0.4；S600 完成源码适配与板端链路验证，但缺少 S600 原生 `.hbm` 模型与正式标定
且 RTC PPS 未持久化，本版不发布公开包；RV1126B 仍在内部验证。

## 下载

| 目标 | SDK 开发包 | 运行时包 | 工具包 |
|---|---|---|---|
| host | `zscamera-sdk-1.0.6-linux-x86_64-host-dev.tar.gz` | — | `zscamera-tools-1.0.6-linux-x86_64-host.tar.gz` |
| orin-nx | `zscamera-sdk-1.0.6-linux-aarch64-orin-nx-dev.tar.gz` | `zscamera-runtime-1.0.6-linux-aarch64-orin-nx.tar.gz` | `zscamera-tools-1.0.6-linux-aarch64-orin-nx.tar.gz` |

校验：下载 `SHA256SUMS` 后执行 `sha256sum -c SHA256SUMS`；资产清单见
`v1.0.6.json`（与仓库 `manifests/v1.0.6.json` 一致）。

## 兼容性

| 目标 | 系统 | 加速/运行时 | 模型 | 工具 |
|---|---|---|---|---|
| host | Ubuntu 22.04+ (x86_64) | 无硬件后端（桩/回放） | — | ZSViewer 2.1.6 |
| orin-nx | JetPack 6.2 / L4T 36.x | VPI3/VIC + NVBUF + NVJPEG + TensorRT 10.x | `light`/`balanced`/`performance` 三档 engine 不随公开包，需目标板生成 | ZSViewer 2.1.6 |
| s100 | RDK S100P V1P0 / Ubuntu 22.04.5 / kernel 6.1.158-rt | Horizon BPU 2.2.15（hbDNN 3.13.6）+ JPU | `dstereo_s100_320_640_352_v2.4.hbm`（不随公开包） | ZSViewer 2.1.5（继续使用 SDK 1.0.5 包） |
| agx-thor | JetPack 7.x / L4T 39.x | VPI4 + TensorRT 10.x | 不随公开包 | ZSViewer 2.1.4（继续使用 SDK 1.0.4 包） |
| s600（源码） | RDK S600 MCB V0p2 / Ubuntu 24.04.3 / kernel 6.1.158-rt | CPU NV12 remap（LEVEL 3）+ Horizon BPU/hbDNN + JPU | S600 原生 `.hbm`（不随包，待生成/验证） | ZSViewer 2.1.6（本版无公开包） |

## 新增与变更

- **Orin NX 三档深度模型**：`depth.model_tier = light | balanced | performance`，
  统一 768×512 输入、输出像素视差，共用 `las2_trt` 后端：
  - `light`：LAS2-M d128 stage2（6.84M）
  - `balanced`：WAFT-Pico-DA3-1iter-vitn（8.84M，默认）
  - `performance`：WAFT-Tiny-DA3 1it（19.33M）
  `depth.model_tier` 优先于 `depth.model`；命令行 `--model` 优先级最高并禁用热切换。
  UVDP v2 `depth.model.get` / `depth.model.set` 同步热切换（先加载校验新 engine，
  失败保留旧 engine，客户端超时建议 30 s），成功后写回当前配置文件。
- **Orin NX 生产 runtime 包**：首次发布 1.0.6 `orin-nx-hw` 构建（VPI3 + NVBUF +
  NVJPEG），随包提供相互独立的工具流配置 `orin_nx_vpi.conf` 与 ROS 配置
  `orin_nx_ros.conf`；公开包不随附三个 engine，需在 Orin NX 上用匹配的 TensorRT/GPU
  环境生成后放入 `/opt/zscamera/models/`。
- **ROS 2 DDS 标定与档位接口**：`zscamera_ros` 1.0.6 新增 latched `/calibration`
  （reliable + transient_local），发布 Flash/JSON 完整统一标定 JSON
  （`valid/source/format/sequence/crc32/baseline_m/data`，`data` 含内外参、畸变、
  `R/T/R1/R2/P1/P2/Q` 与元数据）；新增 `GetDepthTier`/`SetDepthTier` 服务
  （默认 `get_depth_tier`/`set_depth_tier`，板端绝对名 `/depth_stream_node/...`）；
  `/status` 补充 `calibration_source`、`calibration_sequence`、`calibration_crc32`
  与 `depth_model`。`source:=local` 在进程内热切换并写回 `orin_nx_ros.conf`；
  `source:=uvdp` 转发设备端并持久化工具流配置；两套配置分离。
- **Flash 标定读写配套**：Orin NX 模组 UVC1 A/B slot（`/dev/i2c-2`、ISP `0x20`）
  通过 ZSViewer 2.1.6 标定页/CLI 与 `zscamera_calib` 读写，写入自动切槽、递增
  sequence、重算 CRC、写后回读，失败保留旧 slot；支持原子同步 SDK JSON 并生成
  备份。空 sudo 密码返回明确错误。
- **S600 平台源码适配**（本版不发布公开包）：新增 `PlatformKind::S600` / `s600`
  profile、`config/s600.conf`、`config/s600_linktest.conf`（无标定模组链路验证：
  不校正 + `depth.backend=stub` 640×352 占位深度，不用于深度精度验收）、`s600`
  CMake preset/打包目标；`s600_bpu` 为 `S100DepthEngine` 在 S600 上的注册别名，
  共享 Horizon hbDNN/hbUCP 与 JPU 路径。`StubDepthEngine` 支持按配置的
  `depth.input_width/input_height` 输出深度尺寸。
- **文档**：新增 `docs/depth-model-tiers.md`（三档性能/精度/部署/热切换/ROS DDS/
  故障排查与板端证据），同步 `README.md`、`docs/protocol-v2.md`、
  `docs/tool-integration.md`、`docs/porting.md`、`docs/architecture.md`、
  `docs/calibration.md`、`docs/release-checklist.md`、`docs/platform-s600.md` 与
  ROS 操作手册；交付包文档列表包含 `depth-model-tiers.md`、`platform-s600.md`。
- **基线修正**：`package_deb --models-dir` 过滤 `*_src`/`*.py`/`*.pyc` 并为模型文件
  生成 `SHA256SUMS`；ROS deb `postinst` 将 `/opt/zscamera/config` 设为 sticky 组写
  并让服务账号拥有 `*_ros.conf`，支持服务内档位持久化。

## 已知问题与限制

- **三档 engine 不随公开包**：Orin NX 的三个 engine 必须在本机/目标板用匹配的
  TensorRT 10.x 与 GPU 架构生成，禁止与 AGX Thor 混用；换板或升级 JetPack 后需
  重新生成。模型文件 sha256 与性能数据见包内 `docs/depth-model-tiers.md`。
- **工具流与 ROS 配置独立**：`orin_nx_vpi.conf` 与 `orin_nx_ros.conf` 的档位切换
  分别持久化，不会自动同步；需要两侧一致时分别切换或修改配置后重启服务。
- **S600 本版不发布公开包**：当前无 S600 原生 `.hbm`、模组未正式标定、GDC/VDSP
  remap 未开放（当前为允许的 LEVEL 3 CPU NV12 remap），且 FSYNC 所需 MCU RTC PPS
  （`RTC_CTRL.PPSTRIGER_EN`，`0x23207000` bit16）需运行时置位、重启丢失；量产前需
  匹配 MCU 固件或内核持久化。`s600_linktest.conf` 的 stub 深度仅用于链路验证。
- **S600 无 PPS 会持续 capture timeout**：双目自由漂移最终超过 1 ms 同步门限，
  进程存活但无帧；先置位 PPS，禁止通过重载 `nv_max9295d`/`nv_max96712` 或 sysfs
  unbind/rebind 排查（会导致板子卡死/重启）。
- **S100 继续使用 1.0.5 包**：S100 正式标定缺失、GDC/VDSP 不可用、Flash/OTA/档位
  热切换未启用等限制不变；S600 不可复用 S100 `.hbm`。
- **AGX Thor 继续使用 1.0.4 包**；RV1126B 未公开发布。
- Flash 标定只适用于支持 UVC1 Flash 的模组；S100/S600 使用服务端 JSON 标定，
  ZSViewer 对 S100/S600 的 `--calib-read/--calib-write` 明确拒绝（rc=2）。

## 验证

- 主机：`ctest` 33/33 通过；ROS 2 Humble 主机 `test_ros_interfaces` 4/4 通过
  （`PYTEST_DISABLE_PLUGIN_AUTOLOAD=1`，CTest 1/1）。
- Orin NX 板端（JetPack 6.2 / L4T R36.4.3，原生 VPI3 + NVBUF + NVJPEG）：
  `ctest` 33/33 通过；交付 runtime `--print-profile` 为 `platform.kind=orin_nx`、
  `build.vpi=true build.nvbuf=true build.tensorrt=true build.nvjpeg=true`；
  dev 包 `find_package(zscamera)` 最小程序输出 `1.0.6`。
- Orin NX ROS DDS 真实相机验证：
  - `source:=local`：晚订阅 `/calibration` 收到 `valid=true, source=flash,
    sequence=3, crc32=521958554, baseline_m=0.059078821552731794` 的 29 字段 KB4
    标定（1920×1280 → 768×512）；`get_depth_tier` 返回 `balanced` 且三档可切；
    热切换 `balanced→light 518.9 ms`、`light→performance 1288.7 ms`、
    `performance→balanced 1339.4 ms`，切换后恢复，V4L2 采集约 30 fps；
    可写配置切换 `light` 返回 `persisted=true` 并写回 `depth.model_tier=light`。
  - `source:=uvdp`：`/calibration` 为 `source=flash, sequence=3,
    crc32=0x1F1C749A`；`set balanced 1151.4 ms`、`performance 2105.9 ms`、
    `light 495.1 ms` 全部 `persisted=true, restart_required=false`；彩色 816×544
    `rgb8` 与深度 768×512 `32FC1` 持续发布，V4L2 约 30 fps。
- Orin NX Flash 标定（与 ZSViewer 2.1.6 界面/CLI 联合）：读取槽 A seq3 CRC
  `0x1F1C749A`；写入槽 B seq4 CRC `0x7EDB2186`、再写槽 A seq5 CRC `0x2D513C99`，
  回读 29 字段一致（KB4、baseline 59.0763 mm、image 1920×1280、rectified 768×512）；
  SDK JSON 原子同步并生成 `.bak-20261228_171943`；空 sudo 密码明确报错不落盘。
- S600 源码适配验证（RDK S600 MCB V0p2 / Ubuntu 24.04.3 / kernel 6.1.158-rt，
  本版不发布公开包）：原生构建 `ctest` 33/33；`--print-profile` 为
  `platform.kind=s600`、`platform.depth=s600_bpu`、`build.bpu=true build.jpu=true`；
  RTC PPS 置位后 FSYNC skew avg 0.081 ms / max 0.121 ms（连续 >4 分钟、n=7900、
  `skew_drops=0`、30.00 fps）；UVDP v2 抓包左/右/深度 30.10/30.00/30.00 fps；
  ZSViewer 录制 151/151 三元组完整配对、深度有效 100%。
- 交付包检查：5 个资产 `tar -tzf` 无 `src/`、`tests/`、`scripts/`、`CMakeCache`、
  `.debug`、内部路径；host/Orin dev `find_package(zscamera)` 编译运行输出 `1.0.6`；
  `SHA256SUMS` 自检通过。

## 升级说明

- UVDP 协议仍为 v2（64 字节头、CRC32C、帧格式与控制方法语义不变），与 1.0.x
  客户端/工具兼容；新增能力以 `HELLO_ACK.capabilities` 与 META 字段表达，旧客户端
  忽略未知能力即可。
- Orin NX 升级到 1.0.6 需使用 ZSViewer **2.1.6**（三档 CLI、Flash 标定界面/同步、
  S600 识别；2.1.5 仅支持 GUI 三档且不含 S600）。S100 继续使用 SDK 1.0.5 +
  ZSViewer 2.1.5；AGX Thor 继续使用 SDK 1.0.4。
- Orin NX 部署需准备三个目标板生成的 engine 并放到配置指定路径；工具流与 ROS
  服务互斥占用相机设备，切换模式请使用 SDK deb 提供的 `zscamera-mode` /
  `--auto-start/--auto-stop`，不要同时启动两条采集链路。
- 升级后先按 `docs/depth-model-tiers.md` 验证 `depth.model.get` 与 `/calibration`
  （Flash 读取），再按需写入标定；写入前建议备份板端 SDK JSON，失败时保留旧 slot。
