# CAT 代码逐行解析（UV-K10 Pro / TonTo v1.0.2）

本文逐行对照 K10 注入模块的 CAT 实现与协议字节。源码见 `radio_firmware/UV-K10-Pro-TonTo/一键编译/补丁源/uvk5_dock.c/.h`，ESP32 侧对应 `firmware_source/src/uvk5_proto.cpp`。所有结论来自源码实证，非臆测。

---

## 1. 帧格式（与 ESP32 侧字节兼容）

```
AB CD | Size:u16 | obf( [opcode:u16][plen:u16][payload…] ) | obf(Size%16)^FF | obf((Size+1)%16)^FF | DC BA
```

- 帧头 `AB CD`，紧接 2 字节 `Size`（小端）= 有效载荷字节数。
- 载荷（opcode + plen + data）逐字节与 16 字节滚动 XOR 表异或，索引从载荷首字节起取 `obf[0]`，即 `obf[i] = byte[i] ^ UVK5_OBF[i%16]`。
- 尾部 2 字节填充 = `obf[(Size+i)%16] ^ 0xFF`（`i=0,1`），再跟 `DC BA` 结束。
- ESP32 解析**忽略 CRC**，取 `payload+4 .. size-4` 作为有效数据，故注入模块按固件 `uart.c` 惯例补 footer 即可。
- **物理口**：K10 v7 只走 `UART_PORT_UART == 0`，非物理口直接丢弃。

混淆表（16 字节，与 ESP32 侧、K5Viewer 原表三方一致）：

```
16 6C 14 E6 2E 91 0D 40  21 35 D5 40 13 03 E9 80
```

```c
static const uint8_t UVK5_OBF[16] = {
    0x16, 0x6C, 0x14, 0xE6, 0x2E, 0x91, 0x0D, 0x40,
    0x21, 0x35, 0xD5, 0x40, 0x13, 0x03, 0xE9, 0x80
};
```

---

## 2. 回复帧发送 `UVK5_SendReply()`

```c
static void UVK5_SendReply(uint32_t Port, const uint8_t *pPayload, uint16_t nPayload)
{
    uint8_t frame[8 + 4 + 8*128*3 + 4];
    uint16_t size = nPayload;
    if (Port != 0u) return;                       /* 只走物理口 */
    frame[0]=0xAB; frame[1]=0xCD;
    frame[2]=(uint8_t)(size & 0xFF);              /* Size 小端 */
    frame[3]=(uint8_t)(size >> 8);
    for (i=0; i<size; i++)                        /* 载荷混淆 */
        frame[4+i] = pPayload[i] ^ UVK5_OBF[i % 16];
    frame[4+size+0] = UVK5_OBF[(size+0)%16] ^ 0xFF;  /* footer */
    frame[4+size+1] = UVK5_OBF[(size+1)%16] ^ 0xFF;
    frame[4+size+2] = 0xDC;
    frame[4+size+3] = 0xBA;
    UART_Send(frame, 4 + size + 4);               /* v7: 无 Port 参数 */
}
```

自构建回复帧，通过公开 `UART_Send()` 发出，不依赖 `uart.c` 静态 `SendReply()`。

---

## 3. `0x0801` 模拟按键

参数：`pBuffer[4]=key`（低 5 位为键值，屏蔽点击/释放标志）、`[5]=pad`、`[6..9]=timestamp`。

```c
const uint8_t raw = pBuffer[4];
const uint8_t key = raw & 0x1F;
if (key == KEY_PTT) {                 /* PTT=16 */
    gUVK5_InjectKey = KEY_PTT;        /* 持续保持 */
    gUVK5_InjectHold = 1;
    gUVK5_PttTicks = 0;               /* 喂看门狗 */
} else if (key == KEY_INVALID) {      /* 19=释放 */
    gUVK5_InjectKey = KEY_INVALID;
    gUVK5_InjectHold = 0;
} else {                              /* 普通键：单次注入，重复若干轮询过消抖 */
    gUVK5_InjectKey = key;
    gUVK5_InjectCount = 6;            /* 约 60ms @10ms 扫描 */
}
```

`UVK5_DOCK_GetHoldKey()` 由 `KEYBOARD_Poll` 调用：PTT 持续返回按键，普通键倒计时后释放。**独立通道** `gUVK5_InjectKey`，不依赖固件原生 `gKeyFromSerial`（该函数明确屏蔽 PTT）。

**5 秒看门狗**（`UVK5_DOCK_Tick()`，10ms tick 计数到 500）：PTT 按下期间若 ESP32 不再刷新，强制 `KEY_INVALID` 松开，防止断联长发。

K10 键值：`KEY_PTT=16`、`KEY_INVALID=19`，另有 `A/B=20`、`V/M=21`、`BAND=22`。

---

## 4. `0x0803` 屏幕转储

参数 `pBuffer[4] = diff`（1=增量，0=全帧）。回复 payload 结构：

```
[opcode 0x0803 小端: 03 08][plen 小端: xx xx][Diff][byte][col][line] …
```

显存来源：`gStatusLine[128]`（第 0 行）+ `gFrameBuffer[7][128]`（第 1–7 行），共 8 行 × 128 列。

- 增量模式：像素值 == `gUVK5_LastFrame[line][col]` 则跳过；否则发 `[值][列][行]`。
- 全帧模式：跳过值为 0 的列（PvtTony 风格）。
- 每像素都更新 `gUVK5_LastFrame`，供下次 diff 用。
- `plen = w - 5`（不含 opcode/plen 头与 Diff 字节）。

---

## 5. v7 与经典注入的差异（踩坑点）

| 项 | 经典 / K1 v5.3.1 | **K10 / Fusion v7** |
|---|---|---|
| `UART_Send()` | 带 Port 参数 | **无 Port 参数**（`const void*, uint32_t`） |
| 串口物理口 | — | `UART_PORT_UART == 0`，只走物理口 |
| 显存布局 | — | `gFrameBuffer[7][128]` + `gStatusLine[128]` = 8×128 |
| 原生按键注入 | — | 有 `gKeyFromSerial`（K5Viewer 用，屏蔽 PTT），本补丁另起通道 |
| 键值枚举 | PTT=16 / INVALID=19 | 同左，另加 A/B=20、V/M=21、BAND=22 |
| 混淆表 | 经典表 | `166C14E6…E980`，与 ESP32 侧一致 |

其他事实：K10 原厂 `K10_StockCommand()` 不拦截 `0x0801`/`0x0803`；K10 屏幕镜像原版走私有 K5Viewer 协议、字节流不兼容，本补丁补的是经典 DOCK 增量格式。

---

## 6. 验证要点（已通过）

- arm-none-eabi-gcc 14.2.1 编译通过，bin 121,216 B。
- 反汇编确认 `0x0801`/`0x0803` 进入命令分发表。
- `nm` 确认 `UVK5_DOCK_CMD_0803`、`UVK5_OBF`、按键状态变量已链接。
- 混淆表三方一致、键值与 ESP32 对齐。
- Flash 121,216 / 122,880 B（余 1,664 B）。
- ⚠️ **未实机验证**：PTT 保持/释放、抓屏的真机表现需实测；首次用假负载/低功率。
