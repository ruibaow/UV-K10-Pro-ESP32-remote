# 版权与第三方组件声明（NOTICE）

本项目（UV-K10 Pro ESP32 Remote Controller，Designed by BI4IXO）自身代码采用 **MIT 许可证**。
项目中包含 / 参考了下列第三方开源组件与项目，其版权归各自作者所有，并按各自许可证执行。
请在使用、修改、再分发本项目时同时遵守这些条款。

---

## 1. 编译期依赖的第三方库（ESP32 侧）

| 组件 | 版本 | 许可证 | 版权 / 来源 | 许可证原文 |
|---|---|---|---|---|
| ESPAsyncWebServer | ^3.7（实际 3.12.1） | **LGPL-3.0** | esp32async/ESPAsyncWebServer | `third_party_licenses/ESPAsyncWebServer-LICENSE` |
| AsyncTCP | ^3.3（实际 3.6.1） | **LGPL-3.0** | esp32async/AsyncTCP | `third_party_licenses/AsyncTCP-LICENSE` |
| ArduinoJson | ^6.21（实际 6.21.6） | **MIT** | © 2014-2026 Benoit BLANCHON | `third_party_licenses/ArduinoJson-LICENSE.txt` |

> 以上库通过 `firmware_source/platformio.ini` 的 `lib_deps` 由 PlatformIO 编译时**联网自动拉取**，源码不随本仓库分发；首次编译需联网。LGPL 组件按其原始许可证执行。

## 2. 曾参考但已移除的第三方代码

> 早期实验过 SpeexDSP 降噪 / kissFFT，但实测 Speex NS 会把语音压到 63% 且带来瞬态尖峰，**已从音频链移除**，源码不再分发。此处保留致谢与许可证以尊重原作者。

| 组件 | 曾用于 | 许可证 | 版权 / 来源 |
|---|---|---|---|
| SpeexDSP 预处理器 | 早期 RX 降噪实验，已移除 | **BSD-3-Clause** | © 2003-2006 Epic Games / Jean-Marc Valin（Speex 项目） |
| kissFFT | 早期音频 FFT 实验，已移除 | **BSD-3-Clause** | © 2003-2004 Mark Borgerding；© 2005-2007 Jean-Marc Valin |

> 许可证原文：`third_party_licenses/Speex-kissFFT-BSD-3-Clause.txt`

## 3. 构建与工具链

| 组件 | 用途 | 许可证 | 来源 |
|---|---|---|---|
| PlatformIO Core / espressif32 平台 | 编译框架 | Apache-2.0 / 各部分按其许可 | https://platformio.org / https://github.com/pioarduino/platform-espressif32 |
| Arduino-ESP32（3.x, IDF 5.5） | 嵌入式框架 | LGPL-2.1 / 各组件按其许可 | https://github.com/espressif/arduino-esp32 |
| ESP-IDF | 底层 SDK | Apache-2.0 | https://github.com/espressif/esp-idf |
| esptool | 固件烧录工具 | GPL-3.0 | https://github.com/espressif/esptool |
| arm-none-eabi-gcc | K10 电台固件编译 | GPL（工具链按其许可） | https://developer.arm.com/Tools%20and%20Software/GNU%20Toolchain |

## 4. 电台侧 CAT 固件（radio_firmware/）

电台固件与 ESP32 固件是**两台设备、两套代码**，版权归上游原作者，本项目仅提供注入脚本与编译产物：

| 固件 | 适用机型 | 来源项目 | 许可证 | 链接 |
|---|---|---|---|---|
| TonTo v1.0.2 CAT 注入版 | **UV-K10 Pro**（PY32F071） | iittu/TonTo-uvk10pro（基于 F4HWN Fusion v7.0.0 + f0c K10 移植） | **Apache-2.0**（上游仓库 LICENSE） | https://github.com/iittu/TonTo-uvk10pro |

> `一键编译/build_cat_k10.py` 与 `补丁源/uvk5_dock.c/.h` 是对上游源码的编译 / 注入辅助脚本，请一并按上游 Apache-2.0 许可证使用。
> 若再分发这些二进制固件，请确保满足其上游许可证要求。

## 5. 本项目参考 / 致谢的社区项目

| 项目 | 参考内容 | 链接 | 许可证（以原仓库为准） |
|---|---|---|---|
| 小智 AI（xiaozhi-esp32） | ESP32-S3 + ES8388 的 I2S / I2C 驱动思路、引脚配置与验证栈 | https://github.com/78/xiaozhi-esp32 | MIT |
| nicsure/QuanshengDock 及其固件 | CAT / DOCK 命令协议（0x0801 按键、0x0803 抓屏）参考 | https://github.com/nicsure/QuanshengDock 、 https://github.com/nicsure/quansheng-dock-fw | 以原仓库为准 |
| iittu/TonTo-uvk10pro | UV-K10 Pro 中文固件底座（基于 F4HWN Fusion v7），CAT 注入基础 | https://github.com/iittu/TonTo-uvk10pro | Apache-2.0 |
| F4HWN 固件系列 | Fusion v7 机型 DOCK 兼容性参考 | https://github.com/armel/uv-k5-firmware-custom-f4 | GPL-3.0 |
| egzumer/uv-k5-firmware | UV-K5 固件与 CAT / DOCK 行为参考 | https://github.com/egzumer/uv-k5-firmware | GPL-3.0 |
| losehu/uv-k5-firmware-custom | DOCK 固件、中文字库、CAT 命令行为参考 | https://github.com/losehu/uv-k5-firmware-custom | GPL-3.0 |
| K5Web（silenty4ng/k5web） | 电台刷机 / 备份流程参考（https://k5.vicicode.com/） | https://github.com/silenty4ng/k5web | 以原仓库为准 |
| esptool | 固件烧录与校验工具 | https://github.com/espressif/esptool | GPL-3.0 |
| Speex / kissFFT | 早期音频降噪与 FFT 实验，已移除（见第 2 节） | https://github.com/xiph/speex 、 https://github.com/eeeeeee/kissfft | BSD-3-Clause |

> 上表"许可证"一栏为撰写时的常见许可，仅为提示；**实际以各项目仓库 LICENSE 文件为准**。如发现标注不准确，欢迎提 Issue / PR 指正。

## 6. 自签证书说明

`firmware_source/src/tls_cert.h` 内含一份演示用自签名证书与私钥（域名 `uvk5.local`）。
该私钥随源码公开，**仅用于局域网加密演示，不具备身份认证能力**。请勿用于公网或任何需要真实安全的场景，正式部署请自行生成替换。

---

如对许可证有任何疑问或发现遗漏，请通过 GitHub Issue 反馈。
