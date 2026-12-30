# Redmi K70（`xiaomi-vermeer` / SM8550）PABL-FB 适配说明

[返回 README](../../README.md) | [小米（Xiaomi）设备适配速查](xiaomi.md) | [新设备适配完整指南](new-device-guide.md)

本文档记录 Redmi K70（`vermeer` / 型号 `23113RKC6C`）的 PABL-FB 初始适配、验证状态与设备所有者提供的实机照片。通用移植流程与验收标准见[新设备适配完整指南](new-device-guide.md)。

## 设备与固件基线

| 项目 | 参数 |
| --- | --- |
| 设备档案 | `config/devices/sm8550/xiaomi-vermeer.json` |
| 机型 / 代号 / 型号 | Redmi K70 / `vermeer` / `23113RKC6C` |
| SoC / 平台包 | SM8550 / `KailuaPkg` |
| 原厂固件基线 | HyperOS `OS3.0.308.0.WNKCNXM`（Android 16） |
| 显示 | `1440x3200`；`PcdPablEarlyVerboseScreenLog = FALSE`（不把早期串口日志叠加到 Redmi logo） |
| 启动镜像 | BootImg v4，pagesize 4096；输出 `uefi_vermeer_nosb_v4.img` |
| OEM 配置 | `OemPlatformLibXiaomi`，`fastboot_hotkey: vol_up_down`（`SCAN_ESC`），`supports_no_avb: true` |
| 覆盖层 | `src_overlay/Platforms/KailuaPkg/` 公共 SM8550 源码 + `Device/xiaomi-vermeer/` 设备覆盖层 |

原厂固件基线哈希（写入 `firmware_extract`，统一由 `scripts/extract_dxe.py` 强校验）：

| 文件 | SHA-256 |
| --- | --- |
| `uefi.elf` | `f806ec86d6ed77c0f0dcfb4a0586742df1c10584d50eb00007263466270b3ad8` |
| `vendor_boot.img` | `88875325ae0d146c90a799261fb6ac84e6d203902504be06054bf260ce3c37d8` |
| Android DTB（根型号 `Qualcomm Technologies, Inc. Kalama v2 SoC`） | `9a069ce411e3ceb51a386a43411719d40048af0f3361bb7b42bb51bd400fb707` |

OS3.0.308 的 `vendor_boot.img` 内含 8 个 Kalama FDT；`extract_dxe.py` 按根型号选择目标 DTB（本次为 FDT #2，`Kalama v2 SoC`），其它 Kalama/KalamaP 变体不参与校验。

## 实现范围

- `config/devices/sm8550/xiaomi-vermeer.json`：声明式设备档案、单一固件基线、DXE 补丁与构建后校验断言。
- `src_overlay/Platforms/KailuaPkg/`：新增 SM8550 `KailuaPkg` 公共源码与 `Device/xiaomi-vermeer` 覆盖层，仅提交纯源码与开源占位资产。
- 7 个 Post-ABL DXE 补丁：`ClockDxe`、`PmicDxe`、`SPMIDxe`、`UFSDxe`、`UsbConfigDxe`、`QcomChargerDxeLA`、`QcomWDogDxe`（偏移、期望字节与补丁后 SHA-256 锁定在设备档案中）。
- 36 字节开源 `ACPI/DSDT.aml` 头部桩与 72 字节空 Linux FDT 占位桩 `DeviceTreeBlob/Linux/linux-vermeer.dtb`。
- **不提交** OEM `Binaries/`、`.efi`、`.depex`、Android DTB、分区表或日志；本地提取结果保留在被忽略的 `extracted/sm8550/xiaomi-vermeer/`。

## 构建、提取与校验

在仓库根目录执行（`<vermeer_firmware_dir>` 为 `OS3.0.308.0.WNKCNXM` 的解压目录或原厂 `.tgz`）：

```bash
python3 scripts/extract_dxe.py --device sm8550/xiaomi-vermeer --firmware <vermeer_firmware_dir> --skip-if-cached
bash scripts/build.sh --target sm8550/xiaomi-vermeer --clean
python3 scripts/verify_rebuilt_images.py --device-spec sm8550/xiaomi-vermeer
```

本次在 `origin/main`（`65d275e`）的干净克隆上实测结果：

```text
[extract_dxe] Extracted 66 stock DXEs (7 patched strictly by config) + 54 RawFiles + verified DTB (vendor_boot) for sm8550/xiaomi-vermeer (OS3.0.308.0.WNKCNXM)
[OK] sm8550/xiaomi-vermeer (CLEAN, 111s)
ALL VERIFICATION CHECKS PASSED.
```

- 构建产物：`uefi_vermeer_nosb_v4.img`，2,740,224 字节，SHA-256 `c97eb8a4befa3012323138a66ed07adf35ec4a0c1ced9639e6c2fd3a878f9c66`。

## 实机照片（设备所有者提供）

以下照片来自设备所有者的一台 Redmi K70，记录了其当前运行的本地 PABL-FB v3.1.0 端口、Android 锁定状态与检测器结果。照片对应的镜像来自此前本地构建，**不等同于**本 PR 在最新 `main` 上按上面命令重新生成的镜像；该最终镜像仍待真机复核。第 3、4 张原为远程投屏窗口截图，已裁去窗口标题栏中的个人设备序列号。

### PABL-FB 用户许可协议页

![Redmi K70 PABL-FB 用户许可协议页](../assets/xiaomi-vermeer-pabl-license.jpg)

### PABL-FB v3.1.0 主菜单

![Redmi K70 PABL-FB v3.1.0 主菜单](../assets/xiaomi-vermeer-pabl-fb.jpg)

画面显示 `Device: Redmi K70 (K70)`、`Slot: _a`、`Ver: v3.1.0`，以及 Start / Reboot Options / RPMB Options / Device Info / PABL Settings 磁贴。PABL-FB 这里显示的 `State: unlocked` 是其实际启动交接状态；Android 侧显示的锁定状态见下一张。

### Android 设备解锁状态页

![Redmi K70 当前设备已锁定](../assets/xiaomi-vermeer-locked-status.jpg)

系统页面显示“当前设备已锁定 / 手机数据处于安全状态”，记录该机在伪回锁状态下的用户可见状态。

### 检测器与 Widevine L1（设备所有者本机后续定制）

![Redmi K70 春秋检测 Normal / 安全等级 L1 / Duck Detector](../assets/xiaomi-vermeer-detector.jpg)

春秋 Native check-Eros 显示 `Normal`，未发现高风险 Root / Hook / ROM / 密钥异常；系统信息中安全等级为 `L1`。叠加的 Duck Detector 概览显示 0 风险、22 通过、其余计数均为 0。该图内核输出为 `5.15.194-android13-8-00019-gf4321180a397`，并带 SuSFS 内核与 vendor L1 补丁——这些是设备所有者在本机部署的**后续独立定制**，不属于本 PABL-FB 设备适配 PR。

## 状态与注意事项

- **已验证**：本分支在最新 `origin/main`（`65d275e`）上通过声明式提取、干净构建和 `verify_rebuilt_images.py` 全部校验；设备所有者此前已在同一台 K70 上完成 PABL-FB v3.1.0 的 RAM/实机运行（包括伪回锁安装、USB Fastboot、尾随内核及 NO_AVB green/locked 引导）。
- **待复核**：基于本 PR 最新 `main` 的 `uefi_vermeer_nosb_v4.img` 尚未重新写入设备验证。
- 早期本地伪回锁安装使用了局部 `DeviceInfoInit` 变体（在 StockABL unlocked handoff 下允许 critical 分区写入）。本 PR 不包含该安全门控改动，详见 PR 讨论。
- 最终合入前请按[贡献指南](../../CONTRIBUTING.md)复核固件基线、DXE 补丁与实机测试清单。
