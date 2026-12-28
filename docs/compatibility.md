# 版本兼容矩阵

每个 Release 必须更新本文件，并在 Release 说明中引用。表中的版本是**最低要求**；
高于表中版本能否工作，以实机验证为准。

## 1. 当前发布矩阵

> 当前发布：**SDK 1.0.6（2026-12-28）**。本版发布 host / orin-nx（首次提供
> Orin NX 1.0.6 生产包，含三档深度、工具流/ROS 配置分离与 Flash 标定配套）；
> S100 继续使用 1.0.5，AGX Thor 继续使用 1.0.4；S600 完成源码适配与板端链路验证，
> 但缺少 S600 原生 `.hbm`/正式标定且 RTC PPS 未持久化，本版不发布公开包；RV1126B
> 目标源码已支持，P3 板端验收前不发布公开包。

| SDK | UVDP | 目标 | 系统 | 内核 | VPI | TensorRT | CUDA | RKNN / MPP | 模型 | ZSViewer |
|---|---|---|---|---|---|---|---|---|---|---|
| 1.0.6 | 2 | host | Ubuntu 22.04+ | — | — | — | — | — | 桩/回放 | 2.1.6 |
| 1.0.6 | 2 | orin-nx | JetPack 6.2 / L4T 36.x | 5.15 | 3.x | 10.x | 12.x | — | 三档 engine 不随公开包（目标板生成） | 2.1.6 |
| 1.0.6（源码） | 2 | s600 | RDK S600 MCB V0p2 / Ubuntu 24.04.3 | 6.1.158-rt | — | — | — | hbDNN/hbUCP / BPU / JPU | 不随公开包（S600 原生 `.hbm`） | 2.1.6 |
| 1.0.5 | 2 | s100 | RDK S100P V1P0 / Ubuntu 22.04.5 | 6.1.158-rt | — | — | — | hbDNN 3.13.6 / BPU 2.2.15 / JPU | 不随公开包（`.hbm` 需单独获取） | 2.1.5 |
| 1.0.4 | 2 | agx-thor | JetPack 7.x / L4T 39.x | 6.8 | 4.x | 10.x | 13.x | — | 不随公开包 | 2.1.4 |
| 1.0.x | 2 | host | Ubuntu 22.04+ | — | — | — | — | — | 桩/回放 | 2.1.4 |
| 1.0.x | 2 | rv1126b | Buildroot Linux | 5.10 | — | — | — | RKNN 2.x / MPP 1.x | 待交付（内部验证） | 2.1.4 |

说明：

- `host` 包只用于协议、客户端、回放和单元测试，不包含相机/深度硬件后端。
- Orin NX 1.0.6 runtime 使用 `orin-nx-hw` 生产构建（VPI3 + NVBUF + NVJPEG），
  `build.vpi=true`；CPU-only 的 `orin-nx` preset 只用于回归，不用于生产包。
  runtime 同时携带工具流 `orin_nx_vpi.conf` 与 ROS `orin_nx_ros.conf`，两份配置独立；
  `depth.model_tier` 优先于 `depth.model`，`--model` 优先级最高并禁用热切换。
  三档（`light`=LAS2-M d128、`balanced`=WAFT-Pico、`performance`=WAFT-Tiny-DA3）
  engine 必须在 Orin NX 上用匹配的 TensorRT/GPU 环境生成；公开包不随附。ROS
  `zscamera_ros` 1.0.6 在 `source:=local`/`source:=uvdp` 下提供 latched
  `/calibration` 与 `get_depth_tier`/`set_depth_tier` 服务，默认 30 s 切换超时。
- S100 使用 Horizon BPU（单核 `nash-e`，hbDNN 3.13.6 / BPU lib 2.2.15）做深度、
  JPU（`/dev/jpu`）做 NV12 硬件 JPEG；当前校正为 CPU NV12 remap（GDC remap 无 UCP
  后端、VDSP 不可用，属 LEVEL 3 降级）。S100 需当前模组正式标定 JSON；Flash 标定、
  OTA、深度档位热切换未启用。
- S600 使用 Horizon BPU/hbDNN + JPU 路径，当前校正同为 CPU NV12 remap（LEVEL 3），
  需 S600 原生生成/验证的 `.hbm` 与正式标定；`s600_linktest.conf` 仅用于无标定模组
  的链路验证（stub 640×352 占位深度，不验收深度精度）。S600 FSYNC 当前依赖 MCU
  RTC PPS 运行时置位，重启丢失；量产前需匹配固件/内核持久化。S600 无公开包。
- S100 `.hbm`、S600 `.hbm`、Orin/Thor TensorRT engine、RV1126B RKNN 模型不能交叉使用。
- Orin NX 与 AGX Thor 的 VPI 主版本、TensorRT engine、CUDA 架构不同，资产不可互换。
  Orin NX Flash 标定位于模组 UVC1 A/B slot（`/dev/i2c-2`、ISP `0x20`）；S100/S600
  使用服务端 JSON 标定，不支持该 Flash 标定入口。
- AGX Thor VPI 路径使用 VPI 自有图像，禁止导入 NVBUFFER（否则约 6 分钟后 VPI
  会累积失败）；所有目标相机停帧时禁止重载 `nv_max9295d`/`nv_max96712`。
- 公开包不随附模型/engine（再分发许可确认前）；engine 必须在目标板生成，详见
  `docs/packages.md`。
- RV1126B 的 RKNN 模型与 RKNPU 驱动版本绑定；升级系统后需重新确认模型。

## 2. 协议兼容

| SDK | UVDP 协议 | 客户端要求 |
|---|---|---|
| 1.0.x | 2 | 必须支持 `HELLO proto_min/proto_max`、64 字节头、CRC32C |
| 更早的 UVDP v1 | 1 | 不兼容；服务端返回明确版本错误 |

规则：

- 同一 major 内不改变头部布局、消息语义和帧格式。
- 新增消息类型/控制方法必须向后兼容：旧客户端忽略未知消息，服务端对未知方法返回
  `Unsupported`，不崩溃。
- 删除/重命名字段、改变像素格式编号、改变 CRC 算法 → 升 major。
- 协议版本与 SDK 版本独立；SDK minor 可以仍为 proto 2。

## 3. 模型与 engine

| 目标 | 模型 | 输入 | 精度 | 生成环境 | 分发 |
|---|---|---|---|---|---|
| orin-nx | `light`=LAS2-M d128 stage2；`balanced`=WAFT-Pico-DA3-1iter-vitn；`performance`=WAFT-Tiny-DA3 1it | 768×512 | FP16 | JetPack 6.2 / TRT 10.x | 公开包不随附；目标板生成 |
| orin-nx | LAS2-M（单模型回退 / `depth.model`） | 640×544（以配置为准） | FP16 | JetPack 6.2 / TRT 10.x | 公开包不随附；目标板生成 |
| agx-thor | LAS2-M | 640×544（以配置为准） | FP16 | JetPack 7.x / TRT 10.x | 公开包不随附；Thor 上生成 |
| s100 | Horizon BPU `dstereo_s100_320_640_352_v2.4.hbm` | 640×352 NV12（Y/UV） | S32 disp + S16 spx → mm | HBDK 4.2.11 / HMCT 2.4.1 | 公开包不随附；需交付人员提供 |
| s600 | S600 原生双目 `.hbm`（待生成/交付） | 640×352 NV12 | 以模型为准 | S600 hbDNN/hbUCP | 本版无公开包；不可复用 S100 模型 |
| rv1126b | RKNN 双目模型 | 以配置为准 | — | RKNN Toolkit 2.x | 待交付人员提供 |

规则：

- engine 绑定 GPU 架构、TensorRT 版本和构建时的插件/工作区设置；换板或升级 JetPack
  必须重新生成，不能复制。
- 模型升级单独发 `models` 包或在 release notes 中标注；不得静默替换 runtime 包内模型。
- 单独发布 models 包时，`MODEL_INFO` 至少包含：模型名、版本、输入尺寸、输出单位
  （视差/深度）、精度、生成命令、生成环境、sha256。
- 视差与深度单位必须明确：`F32_DISPARITY` 是像素视差，`F32_METERS`/`U16_MILLIMETERS`
  是物理距离；旧 SDK 中“米”字段实际存视差的问题不得在新包中重现。

## 4. ABI 与构建

- 公开头文件不因平台宏改变类布局；平台状态全部 pimpl。
- dev 包提供静态库 `libzscamera.a`；客户程序静态链接，升级 SDK 后需重新编译。
- dev 包内头文件、库、CMake config 必须来自同一次构建，禁止混用不同版本。
- 客户交叉编译时使用与板端 runtime 相同目标（`s100` / `s600` / `orin-nx` / `agx-thor` / `rv1126b`）的 dev 包；S100/S600 在对应 RDK 板端原生构建/链接，Orin NX 在 JetPack 6.2 原生构建/链接。
- 系统库（VPI/TensorRT/CUDA/RKNN/MPP/RGA）由客户环境提供，版本见上表。
- 交付包为 Release 构建，并对源码根做 `-ffile-prefix-map`，不携带构建机路径。

## 5. 工具兼容

- ZSViewer 通过 UVDP v2 连接；连接后以 `HELLO_ACK`/`META` 的能力声明为准，不按板型写死。
- 本版最低 ZSViewer 版本：SDK 1.0.6（host / orin-nx / S600 识别）需 **2.1.6**；
  S100 需 **2.1.5**；AGX Thor 与 RV1126B 基础连接 **2.1.4**。Orin 三档 CLI/Flash
  标定界面与同步、S600 自动识别均需 2.1.6（S600 与 S100 capabilities 相同，2.1.6
  按 `device.model` 中的 `S600` 优先判定）。
- 控制方法新增时，旧工具应忽略未知能力；删除/改变语义时升 SDK major。

## 6. 兼容性验证记录

| 日期 | SDK | 目标 | 系统 | 工具 | 结果 | 备注 |
|---|---|---|---|---|---|---|
| 2026-12-28 | 1.0.6 | host | Ubuntu 22.04 x86_64 | ZSViewer 2.1.6（协议兼容） | ctest 33/33；5 包内容/路径/校验检查 + find_package 编译运行输出 1.0.6 | 无硬件依赖 |
| 2026-12-28 | 1.0.6 | orin-nx | JetPack 6.2 / L4T R36.4.3 | ZSViewer 2.1.6 | 板端原生构建（VPI3 + NVBUF + NVJPEG）ctest 33/33；runtime `--print-profile` 为 `platform.kind=orin_nx`、`build.vpi/nvbuf/tensorrt/nvjpeg=true`；find_package 输出 1.0.6；ROS DDS local/uvdp `/calibration`（Flash seq3 CRC `0x1F1C749A`）与三档热切换通过（local 518.9/1288.7/1339.4 ms，uvdp 1151.4/2105.9/495.1 ms，`persisted=true`）；Flash A/B 写入 seq3→seq4→seq5 CRC `0x1F1C749A`→`0x7EDB2186`→`0x2D513C99` 回读一致；彩色/深度约 30 fps/5 fps | 三档 engine 需目标板生成，不随公开包；工具流/ROS 配置分离 |
| 2026-12-28 | 1.0.6（源码） | s600 | RDK S600 MCB V0p2 / Ubuntu 24.04.3 / kernel 6.1.158-rt | ZSViewer 2.1.6 | 原生构建 ctest 33/33；`platform.kind=s600`、`platform.depth=s600_bpu`、`build.bpu/jpu=true`；RTC PPS 置位后 FSYNC skew avg 0.081 ms/max 0.121 ms（n=7900、`skew_drops=0`、30.00 fps）；UVDP v2 抓包左/右/深度 30.10/30.00/30.00 fps；ZSViewer 录制 151/151 完整配对 | 无标定模组，`s600_linktest.conf` 深度为 stub 占位；本版无公开包；RTC PPS 重启丢失 |
| 2026-12-21 | 1.0.5 | host | Ubuntu 22.04 x86_64 | ZSViewer 2.1.5（协议兼容） | ctest 33/33；5 包内容/路径/校验检查 + find_package 编译通过 | S100 主机桩返回 BackendNotAvailable |
| 2026-12-21 | 1.0.5 | s100 | RDK S100P / Ubuntu 22.04.5 / kernel 6.1.158-rt | ZSViewer 2.1.5 | 原生构建 ctest 33/33；双 OG02D10 1920×1280 NV12 30 fps，彩色 JPU 30 fps，深度 640×352 `u16_mm_zlib` 15 fps、`dropped=0`，有效像素约 100% | FSYNC skew≈18 µs；临时标定，仅证明链路/格式；GDC/VDSP 校准路径不可用→CPU NV12 remap（LEVEL 3） |
| 2026-12-08 | 1.0.4 | host | Ubuntu 22.04 x86_64 | — | ctest 32/32 | 无硬件依赖 |
| 2026-12-08 | 1.0.4 | agx-thor | JetPack 7.x / L4T 39.x | ZSViewer 2.1.4 | 板端原生构建 + ctest 32/32；Flash 标定出流、未标定 `calibration.valid=false` 降级出流 | 标定只认模组 Flash；未标定时校正关闭、深度无效 |
| 2026-11-23 | 1.0.1 | host | Ubuntu 22.04 x86_64 | — | ctest 32/32 | 无硬件依赖 |
| 2026-11-23 | 1.0.1 | orin-nx | JetPack 6.2 / L4T 36.x | — | 构建 + ctest 32/32；`build.vpi=true` | 本版未做相机 smoke |
| 2026-11-23 | 1.0.1 | agx-thor | JetPack 7.x / L4T 39.x | ZSViewer 2.1.4 | 双目 30 fps、深度 10 fps、`u16_mm_zlib`，probe 15 帧无丢帧 | SOF 30.000 fps；新模组双路固定差 3.39 ms（AE 曝光差，待模组侧同步） |
| — | 1.0.1 | rv1126b | Buildroot | — | 未发布 | P3 板端验收后再发布 |
