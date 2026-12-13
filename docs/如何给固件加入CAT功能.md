# 如何给 UV-K10 Pro 固件加入 CAT 功能

"CAT"在这里指**用 ESP32 通过串口控制电台**（按键、设频、抓屏等），源自 nicsure/QuanshengDock 的 **DOCK** 协议。UV-K10 Pro 的 TonTo / F4HWN Fusion v7 固件**原生缺少**经典 DOCK 的 `0x0801`（模拟按键）和 `0x0803`（抓屏）命令，所以本项目对 TonTo v1.0.2 源码做最小侵入式注入补上这两条命令。

> 📘 想要代码级细节见 **`CAT代码逐行解析.md`**（逐行对照注入模块与协议字节）；K10 的具体改动、刷机与风险见 `radio_firmware/UV-K10-Pro-TonTo/说明.md`。

---

## 前提

- **UV-K10 Pro 原厂 / TonTo 原版固件都没有经典 CAT/DOCK 命令**，ESP32 无法控制，必须先刷带 CAT 注入的固件。
- 本仓库已提供编译好的 `radio_firmware/UV-K10-Pro-TonTo/TonTo-v1.0.2-CAT注入.bin`（已编译 + 静态验证，**未实机验证**），可直接烧录，无需自己编译。
- 底座为 TonTo（通透）v1.0.2（基于 F4HWN Fusion v7.0.0 + f0c K10 板级移植，PY32F071，Apache-2.0）。
- 刷机前**务必先备份 EEPROM / 校准数据**，每台机器独有，刷错可恢复。

---

## 方式一：直接用现成固件（推荐）

1. 备份 EEPROM。
2. 按住 PTT 开机进 DFU，把 `TonTo-v1.0.2-CAT注入.bin` 写到应用区 `0x08002000`。
3. 按 TonTo 流程装中文字库，开机用本 WebUI 验证：屏幕镜像有画面、按键与 PTT 有响应即 CAT 可用。
4. 首次测试用假负载 / 低功率，确认 PTT 能正常释放。

详见 `radio_firmware/UV-K10-Pro-TonTo/说明.md` 与 `docs/烧录指南.md`。

---

## 方式二：自己编译注入版

需要 Python 3 + arm-none-eabi-gcc 工具链：

```bash
cd radio_firmware/UV-K10-Pro-TonTo/一键编译
python build_cat_k10.py              # 自动克隆 TonTo v1.0.2 → 幂等打补丁 → 编译 → 静态校验
python build_cat_k10.py --check      # 只校验现有成品
python build_cat_k10.py --src D:\path # 指定已有的 TonTo v1.0.2 源码
```

脚本幂等，可反复运行：定位源码 → 打补丁 → 探测工具链 → CMake `K10-ZH` preset 编译 → 反汇编 / 混淆表 / 键值校验 → 归档。**只编译，不烧录**。

---

## 注入了什么

对 TonTo v1.0.2 源码做 8 处最小改动，核心是新增自包含模块 `uvk5_dock.c/.h`（在 `一键编译/补丁源/`）：

1. **`0x0801` 模拟按键**：
   - PTT（键值 16）按下后持续保持，直到收到 KEY_INVALID（19）释放；带 **5 秒看门狗**，ESP32 断联时强制松开，防长发。
   - 普通按键单次注入，重复若干轮询周期以通过 10ms 按键消抖。
   - 独立通道 `gUVK5_InjectKey`，不依赖固件原生 `gKeyFromSerial`（该函数明确屏蔽 PTT）。
2. **`0x0803` 屏幕转储**：按 PvtTony 增量格式 `[Diff][byte][col][line]` 回传 8 行 × 128 列显存，只发变化列。

自构建回复帧，通过公开 `UART_Send()` 发出，不依赖 `uart.c` 的静态 `SendReply()`。

---

## v7 与经典注入的差异（踩坑点）

| 项 | 经典 / K1 v5.3.1 | **K10 / Fusion v7** |
|---|---|---|
| `UART_Send()` | 带 Port 参数 | **无 Port 参数**（`const void*, uint32_t`） |
| 串口物理口 | — | `UART_PORT_UART == 0`，只走物理口 |
| 显存布局 | — | `gFrameBuffer[7][128]` + `gStatusLine[128]` = 8×128 |
| 原生按键注入 | — | 有 `gKeyFromSerial`（K5Viewer 用，屏蔽 PTT），本补丁另起通道 |
| 混淆表 | 经典表 | `166C14E6…E980`，与 ESP32 侧一致 |
| 键值 | PTT=16 / INVALID=19 | 同左，另有 A/B=20、V/M=21、BAND=22 |

---

## 静态验证（已通过）

- arm-none-eabi-gcc 14.2.1 编译通过，bin 121,216 B。
- 反汇编确认 `0x0801`/`0x0803` 进入命令分发表；`nm` 确认相关符号已链接。
- 混淆表三方一致、键值与 ESP32 对齐。
- Flash 121,216 / 122,880 B（余 1,664 B）。
- ⚠️ **未实机验证**。
