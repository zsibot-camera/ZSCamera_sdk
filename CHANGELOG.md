# Changelog

本文件遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 格式，
版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [1.0.6] - 2026-12-28

### Added

- **Orin NX 三档深度模型**：`depth.model_tier = light | balanced | performance`
  与 `depth.model.<tier>` 配置（统一 768×512 输入、输出像素视差，共用 `las2_trt`
  后端）；`light` 为 LAS2-M d128 stage2（6.84M），`balanced` 为
  WAFT-Pico-DA3-1iter-vitn（8.84M，默认），`performance` 为 WAFT-Tiny-DA3 1it
  （19.33M）。`depth.model_tier` 优先于 `depth.model`，`--model` 优先级最高并禁用
  热切换；UVDP v2 `depth.model.get` / `depth.model.set` 支持加载校验成功后热切换并
  写回当前配置，失败保留旧 engine。
- **Orin NX 1.0.6 生产包**：首次发布 `orin-nx-hw` 构建的 dev/runtime/tools 包
  （VPI3 + NVBUF + NVJPEG + TensorRT 10.x）；runtime 同时提供工具流
  `orin_nx_vpi.conf` 与 ROS `orin_nx_ros.conf`，两份配置分离。
- **ROS 2 DDS 标定与档位接口**：`zscamera_ros` 1.0.6 新增 latched `/calibration`
  （reliable + transient_local），发布统一标定 JSON
  （`valid/source/format/sequence/crc32/baseline_m/data`）；新增
  `GetDepthTier`/`SetDepthTier` 服务（默认 `get_depth_tier`/`set_depth_tier`）；
  `/status` 补充 `calibration_source`、`calibration_sequence`、`calibration_crc32`
  与 `depth_model`。`source:=local` 进程内热切换并写回 `orin_nx_ros.conf`；
  `source:=uvdp` 转发设备端并持久化工具流配置；配置无写权限时应用成功并报告
  `persisted=false`。ROS deb `postinst` 将 `/opt/zscamera/config` 设为 sticky
  组写并让服务账号拥有 `*_ros.conf`。
- **Orin NX Flash 标定配套**：模组 UVC1 A/B slot（`/dev/i2c-2`、ISP `0x20`）
  读写经 ZSViewer 2.1.6 标定页/CLI 与 `zscamera_calib` 联合验证；写入切槽、
  sequence/CRC 递增、写后回读，失败保留旧 slot；支持原子同步 SDK JSON 并生成
  备份。
- **S600 平台源码适配**（本版不发布公开包）：新增 `PlatformKind::S600` / `s600`
  profile、`config/s600.conf`、`config/s600_linktest.conf`（无标定模组链路验证，
  stub 640×352 占位深度）、`s600` CMake preset 与打包目标；`s600_bpu` 为
  `S100DepthEngine` 在 S600 上的注册别名（共享 Horizon hbDNN/hbUCP 与 JPU 路径）；
  `StubDepthEngine` 支持按配置 `depth.input_width/input_height` 输出深度尺寸。
- **文档**：新增 `docs/depth-model-tiers.md`；同步 `README.md`、
  `docs/protocol-v2.md`、`docs/tool-integration.md`、`docs/porting.md`、
  `docs/architecture.md`、`docs/calibration.md`、`docs/deb-packaging.md`、
  `docs/release-checklist.md`、`docs/platform-s600.md` 与 ROS 操作手册；交付包
  文档列表加入 `depth-model-tiers.md`、`platform-s600.md`；`--models-dir` 过滤
  `*_src`/`*.py`/`*.pyc` 并为模型文件生成 `SHA256SUMS`。

### Compatibility

- SDK 1.0.6，UVDP proto 2（与 1.0.x 相同，头布局/帧格式/控制方法语义不变）；
  最低 ZSViewer 版本 **2.1.6**（Orin 三档 CLI/Flash 标定/S600 识别与 ROS 配套）。
  S100 继续使用 SDK 1.0.5 + ZSViewer 2.1.5；AGX Thor 继续使用 1.0.4；RV1126B
  未公开发布。
- Orin NX：JetPack 6.2 / L4T 36.x，VPI3/VIC，TensorRT 10.x；三档 engine 必须在
  Orin NX 上生成并与 TensorRT/GPU 匹配，禁止用于 AGX Thor；公开包不随附 engine。
- ROS 2 Humble：`zscamera_ros` 1.0.6；`source:=local`/`source:=uvdp` 均提供
  `/calibration` 与 `get_depth_tier`/`set_depth_tier`；`source:=local` 写回
  `orin_nx_ros.conf`，`source:=uvdp` 写回 `orin_nx_vpi.conf`，两者分离。
- S600：RDK S600 MCB V0p2 / Ubuntu 24.04.3 / kernel 6.1.158-rt，Horizon BPU/hbDNN
  + JPU，当前校正为 CPU NV12 remap（LEVEL 3）；本版无公开包，需 S600 原生 `.hbm`
  与正式标定，RTC PPS 当前运行时置位且重启丢失。

### Known Issues

- **公开包不随附模型/engine/`.hbm`/标定**：Orin NX 三档 engine 需在目标板生成；
  S100/S600 需分别提供原生 `.hbm` 与当前模组正式标定，S600 不可复用 S100 模型。
- **S600 RTC PPS 未持久化**：当前板卡 MCU 固件上电未置位
  `RTC_CTRL.PPSTRIGER_EN`（`0x23207000` bit16），需运行时写入后 FSYNC 才能锁相；
  重启丢失。无 PPS 时双目自由漂移超过 1 ms 门限，表现为持续 capture timeout；
  量产前需匹配 MCU 固件或内核持久化。禁止重载 `nv_max9295d`/`nv_max96712` 或
  sysfs unbind/rebind。
- **S600 无正式标定/无公开包**：`s600_linktest.conf` 使用 stub 占位深度，不用于
  深度精度验收；当前模组未正式标定。
- **S100 继续使用 1.0.5 包**：S100 正式标定缺失、GDC/VDSP 不可用、Flash/OTA/
  深度档位热切换未启用等限制不变。
- **工具流与 ROS 配置独立**：`orin_nx_vpi.conf` 与 `orin_nx_ros.conf` 的档位
  切换分别持久化，不会自动同步；需要一致时分别切换或修改配置后重启服务。
- Flash 标定只适用于 UVC1 Flash 模组；S100/S600 使用服务端 JSON 标定。

### Verified

- 主机：`ctest` 33/33；ROS 2 Humble `test_ros_interfaces` 4/4 通过（CTest 1/1）。
- Orin NX 板端（JetPack 6.2 / L4T R36.4.3）：原生构建（VPI3 + NVBUF + NVJPEG）
  `ctest` 33/33；runtime `--print-profile` 为 `platform.kind=orin_nx`、
  `build.vpi/nvbuf/tensorrt/nvjpeg=true`；dev `find_package(zscamera)` 输出 `1.0.6`。
- Orin NX ROS DDS 真实相机：`source:=local` `/calibration` 收到 `valid=true,
  source=flash, sequence=3, crc32=521958554, baseline_m=0.059078821552731794`
  的 29 字段 KB4 标定，三档热切换 `balanced→light 518.9 ms`、
  `light→performance 1288.7 ms`、`performance→balanced 1339.4 ms`，`persisted=true`
  写回 `orin_nx_ros.conf`；`source:=uvdp` `/calibration` `source=flash, sequence=3,
  crc32=0x1F1C749A`，`set balanced 1151.4 ms`、`performance 2105.9 ms`、
  `light 495.1 ms` 全部 `persisted=true, restart_required=false`，彩色/深度持续
  发布，V4L2 约 30 fps。
- Orin NX Flash 标定（ZSViewer 2.1.6 界面/CLI）：读取槽 A seq3 CRC `0x1F1C749A`；
  写入槽 B seq4 CRC `0x7EDB2186`、再写槽 A seq5 CRC `0x2D513C99`，回读 29 字段
  一致（KB4、baseline 59.0763 mm、image 1920×1280、rectified 768×512）；SDK JSON
  原子同步并生成 `.bak-20261228_171943`；空 sudo 密码明确报错。
- S600 源码适配验证（不发布公开包）：原生构建 `ctest` 33/33；`--print-profile`
  为 `platform.kind=s600`、`platform.depth=s600_bpu`、`build.bpu/jpu=true`；
  RTC PPS 置位后 FSYNC skew avg 0.081 ms / max 0.121 ms（n=7900、
  `skew_drops=0`、30.00 fps）；UVDP v2 抓包左/右/深度 30.10/30.00/30.00 fps；
  ZSViewer 录制 151/151 三元组完整配对、深度有效 100%。
- 交付包检查：5 个资产无 `src/`、`tests/`、`scripts/`、`CMakeCache`、`.debug`、
  内部路径；host/Orin dev `find_package(zscamera)` 编译运行输出 `1.0.6`；
  `SHA256SUMS` 自检通过。

## [1.0.5] - 2026-12-21

### Added

- **RDK S100P 平台适配**：SDK 新增 `PlatformKind::S100` / `s100` profile、
  `config/s100.conf` 与 `s100` 构建 preset；新增 Horizon BPU 深度引擎
  `S100DepthEngine`（后端 `s100_bpu`，hbDNN/hbUCP，输入/输出 NV12/深度与
  模型 stride 校验）、Horizon JPU 硬件 JPEG 编码 `JpuJpegEncoder`（NV12 直编，
  失败 3 次回退 OpenCV）、NV12 校正输入支持与 `source.capture_format=nv12`。
  `ZSCAMERA_WITH_BPU` / `ZSCAMERA_WITH_JPU` 编译选项；能力声明含 `bpu`、
  `hb_dnn`、`jpu`。
- 交付新增 `s100` 目标的 dev/runtime/tools 包，runtime 仅携带 `s100.conf`；
  `host` 目标同步重建。`scripts/package.sh` 支持 `--preset s100`，公开文档增加
  `docs/platform-s100.md`。
- 设备状态/探测输出扩展 `bpu`、`jpu` 构建与能力字段。

### Compatibility

- SDK 1.0.5，UVDP proto 2（与 1.0.x 相同）；S100 最低工具版本 ZSViewer 2.1.5，
  其他目标最低 ZSViewer 2.1.4。
- S100：RDK S100P V1P0 / Ubuntu 22.04.5 / 内核 6.1.158-rt，Horizon BPU 单核
  `nash-e`（hbDNN 3.13.6 / BPU lib 2.2.15）、JPU（`/dev/jpu`）。
- S100 深度模型 `dstereo_s100_320_640_352_v2.4.hbm`（HBDK 4.2.11 / HMCT 2.4.1）
  与独立 Horizon `.hbm` 模型不随公开包分发；需向交付人员获取或按
  `docs/build.md` 在目标板生成。
- S100 当前校正为 CPU NV12 remap（640×352，Y/UV 双线程）：板端 `HB_UCP_ENABLE_GDC_BACKEND_CORE_NUM`
  上限为 0、remap 提交返回 `-100001`，`/dev/vdsp0` 不可用，属于硬件路径不可用后的
  LEVEL 3 降级；实测 3.48–3.60 ms/对（277–289 fps）。
- `agx-thor` 继续使用 v1.0.4，`orin-nx` 继续使用 v1.0.1；本版未在对应板端重建。

### Known Issues

- **S100 当前模组没有正式标定**：验证使用临时借用标定，校正图存在几何错位，
  深度/点云数值不可作为精度验收；正式交付前必须重新标定当前模组并替换
  `--calib` / `calib.file`。公开包不包含标定文件。
- S100 Flash 标定（A/B slot + sequence/CRC）与 OTA 尚未启用
  （`calib.flash.enabled=false`、`ota.enabled=false`）。
- S100 模型 `disp/spx` 的 `initdisp/initspx` 不确定度掩码尚未启用；低置信度区域
  可能保留噪声，需后续对齐 `uncertainty_th` 后开启。
- 公开包不随附模型/engine/标定文件；S100 `.hbm` 与 BPU 固件/驱动版本绑定，
  升级 S100 系统后需重新确认并复测。

### Verified

- 主机 `ctest` 33/33；S100 板端原生构建（BPU+JPU）`ctest` 33/33。
- S100 双 OG02D10 1920×1280 NV12 @ 30 fps，GMSL2 FSYNC skew 实测约 18 µs；
  彩色流 JPEG（JPU）30 fps，深度 640×352 `u16_mm_zlib` 15 fps、`dropped=0`；
  独立推理约 10.3–11.2 ms，深度有效像素约 100%（临时标定）。
- 包检查：5 个资产无 `src/`、`tests/`、`scripts/`、`CMakeCache.txt`、`.debug`、
  内部路径；host dev 包 `find_package(zscamera)` 编译运行输出
  `zscamera 1.0.5 platform=s100`。

## [1.0.4] - 2026-12-08

1.0.2 / 1.0.3 为内部迭代版本，未单独公开发布；本版汇总 1.0.1 以来的改动并加入
标定修复。本版发布 `host`、`agx-thor` 的 dev/runtime/tools 包；Orin NX 生产包
需在 Orin NX 板端重新构建验收后补发，当前继续使用 v1.0.1。

### Added

- 深度模型档位运行时热切换：`depth.model.get` 查询实际/配置档位、可用档位与
  当前模型；`depth.model.set` 先加载并校验新 engine，成功后落盘并热切换。
  采集、彩色流与校正不中断，换引擎失败时保持旧引擎。
- 深度模型三档（`light` / `balanced` / `performance`）及 `depth.model.<tier>`
  配置；`zscamera_stream` 与 ROS `source:=local` 共用同一套解析逻辑。
- 板端无 `nvidia` 账号时的 ROS 服务启动修复：优先使用 `robot`，写
  `zscamera-ros.service.d/20-account.conf`，Fast DDS 共享内存同账号运行。

### Fixed

- 标定只认模组 UVC1 Flash：AGX Thor 默认配置移除 `rectify.calibration_file`
  JSON 回退，不再借用别的模组标定。
- Flash 读失败或记录损坏不再导致启动失败：跳过校正继续出流，META 标记
  `calibration.valid=false`；未标定时不启用校正，`fx`/`baseline` 不再回退到
  示例常量，米制深度保持无效（0），不输出错误尺度。
- 显式配置的 `rectify.calibration_file` 仍要求可读，读不到时启动失败并给出路径。
- Orin NX 深度默认限速 5 FPS，双目配对门限调整到 33 ms（小于 33.33 ms 帧周期）。

### Compatibility

- SDK 1.0.4，UVDP proto 2（与 1.0.1 相同）；最低工具版本 ZSViewer 2.1.4。
- AGX Thor：JetPack 7.x / L4T 39.x，VPI 4.x，TensorRT 10.x。
- Orin NX：本版未出包，继续使用 v1.0.1（JetPack 6.2 / L4T 36.x，VPI 3.x）。
- 详细矩阵见 `docs/compatibility.md`。

## [1.0.1] - 2026-11-23

首个统一 ZSCamera SDK 公开发布。SDK 覆盖 RV1126B / Orin NX / AGX Thor，
本版发布 `host`、`orin-nx`、`agx-thor` 的 dev/runtime/tools 包。

### Added

- 统一 C++17 SDK：公开头文件、静态库 `libzscamera.a`、`find_package(zscamera)`
  CMake 配置，以及 `zscamera_stream`、`zscamera_probe`、`zscamera_calib`、
  `zscamera_ota`、`zscamera_demo` 工具。
- UVDP v2：64 字节小端头、CRC32C、TCP 9600，支持 left/right/depth/cloud/meta
  与 CONTROL/PING；保留 v1 兼容输出。
- Orin NX 生产包使用 `orin-nx-hw` 构建（VPI3 + NVBUF + NVJPEG；
  VPI 自有图像，不导入 NVBUFFER）；AGX Thor 包使用 VPI4 + TensorRT。
- 标定加载、A/B Flash 记录、`calib.get/set`、OTA 分片上传与状态查询。
- 三平台出包脚本统一：包名按 `<target>` 命名，`orin-nx-hw` 产物发布为
  `orin-nx`；runtime 只携带目标对应的配置。

### Changed

- 交付包改为 Release 构建，并对源码根做 `-ffile-prefix-map`；包内不再包含
  构建机路径、内部 README、发布检查单或 deb 打包文档。
- 公开包不随附模型/engine（再分发许可确认前）；`models/README.md` 说明
  获取方式和 engine 与目标板的绑定关系。
- 交付文档按实际包内容修正：dev 包为静态库，runtime 无自研 `.so`，
  不承诺内置 `examples/` 或启动脚本。

### Known Issues

- RV1126B 目标源码已支持，但 P3 板端验收完成前不发布公开 dev/runtime 包。
- TensorRT engine 必须在目标板生成；Orin 与 Thor 的 engine 不可互换。
- 双目相位取决于模组 FSYNC 与两路 AE：若两路曝光不同，SOF 会出现与曝光差
  对应的固定相位差（2026-11-23 新模组实测 3.39 ms，帧率仍锁定 30.000 fps）。
  需要紧同步时，先在模组侧做 AE 同步或固定相同曝光/增益后复测。

### Compatibility

- SDK 1.0.1，UVDP proto 2；最低工具版本 ZSViewer 2.1.4。
- Orin NX：JetPack 6.2 / L4T 36.x，VPI 3.x，TensorRT 10.x。
- AGX Thor：JetPack 7.x / L4T 39.x，VPI 4.x，TensorRT 10.x。
- 详细矩阵见 `docs/compatibility.md`。
