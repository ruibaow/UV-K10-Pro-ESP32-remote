# UV-K10 Pro ESP32 Remote Controller

> Designed by **BI4IXO**

用一块 **ESP32-S3** 开发板 + 一块 **ES8388 音频 CODEC**，把 **泉盛 UV-K10 Pro**（PY32F071 主控，中文 TonTo 固件）改造成可通过手机 / 浏览器远程操作的网络电台：远程调频、PTT 发射、实时双向语音、电台屏幕镜像。ESP32 独立运行，不需要电脑常开。

> [!IMPORTANT]
> **两台设备、两套固件，缺一不可**：
> 1. **电台侧**：UV-K10 Pro 必须先刷入本项目提供的 **TonTo v1.0.2 CAT 注入固件**（原厂固件没有 CAT，ESP32 无法控制）。
> 2. **ESP32 侧**：烧入本项目的 `firmware/ESP32-ES8388-RADIO-v1.67-K10WEB.bin`（内含 K10 专用 WebUI 键位，v1.67 根治接收顿挫）。
>
> 电台侧固件**已编译 + 静态验证通过，但未在 K10 Pro 真机上验证**（作者无实机）。首次测试请接假负载 / 低功率，确认 PTT 能正常释放后再接天线 / 功放。

本项目仅面向 **UV-K10 Pro**。合法使用请遵守当地无线电法规，使用合法呼号与频段。

---

## 功能

- 网页远程控制 K10 按键：数字键、A/B、V/M、BAND、菜单、上下、退出、扫描等，含 PTT 发射
- 电台屏幕实时镜像到网页
- 8 kHz 双向语音：浏览器麦克风 → ESP32 → 电台 MIC；电台音频 → ESP32 → 浏览器
- HTTPS 访问 + 访问口令（默认 `uvk5admin`，首次配置可改）
- Web Audio 播放，RX 固定增益 8× / 噪声门 / 软限幅（v1.67 起 AGC 默认关、抗顿挫），WebUI 内增益滑块 1~20 可调；接收噪声明显可在 RX 一路加音频隔离变压器（见接线指南）
- 一键配网（AP 热点 `UVK5-XXXXXX`），WiFi 配置保存在 NVS
- 掉线重连、两级 PTT 模式（点动 / 自锁）、5 秒 PTT 看门狗保护

**K10 专属键位**：在经典 18 键码基础上新增 A/B(20)、V/M(21)、BAND(22) 三键，数字键副标签按 K10 实际功能重排（1=Sql、2=Msg、3=Mod、4=FC、5=Ser、6=WX、7=H/L、8=Spec、9=Call、0=FM、#=Dial/锁），上下键改为 K10 的左右键（◀左/减、▶右/加）。

## 系统结构

```
[手机/浏览器] --HTTPS+WSS--> [ESP32-S3 + ES8388] --CAT串口(UART)--> [UV-K10 Pro 电台]
                                    |                                    |
                                  I2S/LINE IN/OUT                  射频发射/接收
                                    |                                    |
                              麦克风 / 喇叭                           天线
```

- ESP32 通过 CAT 串口发送 `0x0801`（模拟按键）/`0x0803`（抓屏）等命令控制电台。
- 电台必须刷入支持这些 CAT 命令的固件（见 `radio_firmware/`），原厂固件不支持。
- 音频：电台 SPK → ES8388 LINE IN → I2S → ESP32 → WSS → 浏览器；反向为浏览器 → ESP32 → ES8388 DAC → 电台 MIC。

---

## 目录结构

```
.
├── LICENSE                        MIT 许可证（本项目自身代码）
├── NOTICE.md                      版权与第三方组件声明（务必先读）
├── README.md                      本文件
├── .gitignore
├── 硬件接线图文指南.html             ★ 新手接线必看（4 张 SVG 图，浏览器打开）
├── 接线指南.md                      接线文字版 + 排错表
├── GitHub上传指南.md / 上传前检查清单.md
├── assets/                        展示素材说明（键位示意）
├── firmware/
│   ├── ESP32-ES8388-RADIO-v1.67-K10WEB.bin   ★ 当前推荐：内联 K10 WebUI + 根治接收顿挫
│   └── ESP32-ES8388-RADIO-v1.66-K10WEB.bin   历史版本
├── firmware_source/               ESP32 完整 PlatformIO 工程（可直接编译）
│   ├── platformio.ini
│   ├── src/  data/web/  scripts/
│   └── data/web/ 已内联 K10 专用键位与题头
├── radio_firmware/
│   └── UV-K10-Pro-TonTo/
│       ├── TonTo-v1.0.2-CAT注入.bin/.elf/.hex   ★ 电台侧固件（未实机验证）
│       ├── WebUI适配/               K10 专用网页 5 文件
│       ├── 一键编译/                CAT 注入脚本 + 补丁源（可自行重编）
│       └── 说明.md                  K10 适配技术细节 / 刷机步骤 / 风险
├── docs/                          接线 / 物料 / 烧录 / CAT 解析等通用教程
└── third_party_licenses/          第三方许可证原文
```

---

## 快速开始

### 1. 硬件

- ESP32-S3 开发板（16MB Flash / 8MB PSRAM，环境名 `esp32s3_n16r8`）
- ES8388 音频 CODEC 模块
- 泉盛 UV-K10 Pro 对讲机
- 连接线、1µF 隔直电容等，详见 `docs/硬件物料清单.md`

> 📐 **详细接线指南（新手必看，就在本仓库根目录）**：**`硬件接线图文指南.html`**（4 张 SVG 接线图 + 逐针图解 + 排错表，双击用浏览器打开，最直观）与 **`接线指南.md`**（文字版 + 排错表）。两份都是 UV-K10 Pro 专版，照着接即可。

**接线红线**：ESP32 所有 GPIO 只耐 3.3V，电台 BAT+（约 7.4V）绝不接 ESP32；三者必须共地；PTT 必须由 GPIO15 经 1kΩ 控制，不能直接接 GND；所有焊接在断电状态下进行。

#### 接线速查（K 头免拆机）

UV-K10 Pro 的 K 头是**两个插头**，最关键一句：**GND 只在 2.5mm 底套，3.5mm 上没有 GND。**

| 插头 | 触点 | 电台侧 | 接到哪里 |
|---|---|---|---|
| 2.5mm（小） | 尖端 Tip | AF 音频输出 | 经 1µF 隔直 → ES8388 LIN2/RIN2 |
| 2.5mm（小） | 中环 Ring | TXD | S3 **GPIO4** |
| 2.5mm（小） | 底套 Sleeve | **GND** | 公共地 |
| 3.5mm（大） | 尖端 Tip | +V 偏置 | **悬空，千万别接** |
| 3.5mm（大） | 中环 Ring | MIC 输入 | 经 1µF 隔直 ← ES8388 LOUT2/ROUT2 |
| 3.5mm（大） | 底套 Sleeve | RXD / PTT | S3 **GPIO5**（串 1kΩ）；PTT 由 **GPIO15** 经 1kΩ 接同节点 |

ES8388 ↔ S3：I2C `SDA=14 / SCL=13`；I2S `MCK=12 / BCK=11 / WS=9 / DOUT=10 / DIN=46`；功放 `PEN=GPIO3`；模块 `VCC=5V`。

> 建议接线顺序：① 先接 GND + GPIO4 + GPIO5 验串口识别 → ② 接 ES8388（I2C/I2S/电源）→ ③ 最后接 PTT 和音频。完整示意、逐针图解和故障排查见仓库根目录的 `硬件接线图文指南.html`。

### 2. 给 UV-K10 Pro 刷 CAT 固件

1. **先备份**：原厂固件正常开机，USB 连接，用 TonTo 配套工具备份校准数据（EEPROM），刷错可恢复。
2. 关机，**按住 PTT 开机**进入 K10 DFU 模式。
3. 用支持 UV-K10 Pro 原始应用镜像的上传工具，把 `radio_firmware/UV-K10-Pro-TonTo/TonTo-v1.0.2-CAT注入.bin` 写到 MCU 应用区（起始 `0x08002000`）。
4. 正常重启，按 TonTo 官方流程装中文字库（本 bin 是固件本体，不含字库）。

注入了什么、如何重编、风险提示见 `radio_firmware/UV-K10-Pro-TonTo/说明.md`。

### 3. 给 ESP32 烧录

用 [esptool](https://github.com/espressif/esptool)：

```bash
# 全新板：烧完整镜像 @0x0（含 bootloader + 分区表 + app，用源码自行生成 factory.bin）
esptool.py --port COM9 --baud 921600 write_flash 0x0 firmware.factory.bin

# 已刷过升级：只写 app @0x10000，保留 WiFi/NVS
esptool.py --port COM9 --baud 921600 write_flash 0x10000 \
  firmware/ESP32-ES8388-RADIO-v1.67-K10WEB.bin
```

Windows 用户也可用 esptool 的图形前端（如 **ESP32 Flash Download Tool**）按同样地址烧录。烧录范围：ESP32 只写 app `0x10000`，不碰 NVS / WiFi 配置。

> **v1.67 改动**（相对 v1.66）：给 WSS socket 开启 `TCP_NODELAY`，根治 RX 音频帧"成簇到达"造成的听感顿挫；RX 默认固定增益 15× → 8×、AGC 默认关闭（接线改用隔直后底噪已很低，AGC 反而降信噪比）；WebUI 增益滑块上限 50 → 20，聚焦个位数精调。需要时仍可通过运行时命令 `set_agc on:1` 开回 AGC、用 `set_rxgain` 调大增益，完全可回退。若接收仍有噪声，见接线指南的"音频隔离变压器"一节。

### 4. 配网使用

首次上电进 AP 热点 `UVK5-XXXXXX`（无密码）→ 浏览器打开 `http://192.168.4.1` → 设置 WiFi 与访问口令 → 之后用 `https://<设备IP>` 访问。浏览器会提示自签证书告警，选"高级 → 继续"即可。

---

## 从源码编译

### ESP32 侧

```bash
cd firmware_source
pio run -e esp32s3_n16r8
```

依赖：PlatformIO + pioarduino 的 espressif32_idf5 平台（Arduino 3.x / IDF 5.5）。`platformio.ini` 的 `platform` 用官方 GitHub 地址，首次编译需联网拉平台与依赖库（ESPAsyncWebServer / AsyncTCP / ArduinoJson 由 `lib_deps` 自动拉取，仓库刻意不含 `lib/` 副本）。`scripts/gen_assets.py` 在构建前把 `data/web/*` 内联为 `src/generated/web_assets.h`。产物在 `.pio/build/esp32s3_n16r8/firmware.bin`。

### 电台侧（可选，重编 CAT 注入固件）

```bash
cd radio_firmware/UV-K10-Pro-TonTo/一键编译
python build_cat_k10.py              # 自动克隆 TonTo v1.0.2 源码、打补丁、编译、校验
python build_cat_k10.py --check      # 只校验现有成品
python build_cat_k10.py --src D:\path # 指定已有的 TonTo v1.0.2 源码目录
```

脚本幂等：定位源码 → 打 `0x0801`/`0x0803` 补丁 → 探测 arm-none-eabi 工具链 → CMake `K10-ZH` preset 编译 → 反汇编 / 混淆表 / 键值校验 → 归档。**只编译，不烧录**。

---

## 安全说明（重要）

1. **HTTPS 证书是自签名的，私钥是公开的**：`firmware_source/src/tls_cert.h` 内联了一份演示用自签证书与私钥（域名 `uvk5.local`）。仅保证局域网"加密传输"，不提供身份认证，**不要用于公网或生产环境**。正式使用请自行生成替换。
2. **默认访问口令 `uvk5admin`**，配网时改成自己的口令；不要把设备暴露到公网。
3. **电台 EEPROM 备份因人而异**：不要拿别人的备份刷进自己的电台，会覆盖校准数据。
4. **K10 固件未实机验证**：PTT 保持/释放与抓屏的真机表现需实测；PTT 看门狗 5 秒（ESP32 断联时强制松开 PTT，防长发）。
5. **Flash 余量仅 1,664 B**（121,216 / 122,880 B），后续加功能需先腾空间。
6. 遵守业余无线电法规：合法呼号、频段、发射功率限制。

---

## 已知限制

- 屏幕镜像依赖电台固件按经典 DOCK 增量格式回传显存（`[Diff][byte][col][line]`）；本仓库的 TonTo CAT 注入版满足，直接用 TonTo 原版则不支持。
- 发射期间固件暂停抓屏（串口让给 PTT 保护），镜像不显示发射横条，松手后恢复——设计取舍，非故障。
- 全程 8 kHz 语音，匹配对讲机 300–3400 Hz 话音带宽。
- 局域网 WSS 单连接（新连接接管旧连接）。
- K10 的 GPS / Si4732 短波 / APRS 等功能由 TonTo 底座提供，与本项目远控无关。

---

## 致谢与开源协议

本项目站在众多开源项目肩上，详见 **`NOTICE.md`**：ESPAsyncWebServer / AsyncTCP（LGPL-3.0）、ArduinoJson（MIT）、Speex / kissFFT（BSD），以及 TonTo / F4HWN、nicsure/QuanshengDock、losehu、egzumer、esptool 等社区项目。感谢各位原作者。

本项目自身代码采用 **MIT 许可证**（见 `LICENSE`）；第三方组件按各自许可证执行，原文在 `third_party_licenses/`。

WebUI 署名：**Designed by BI4IXO**。
