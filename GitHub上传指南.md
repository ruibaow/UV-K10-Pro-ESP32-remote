# GitHub 网页版上传指南（不用装任何软件，全程浏览器）

这份教程**全程在网页完成**：不装 Git、不用命令行、不用 GitHub Desktop。只要一个浏览器。
要上传的内容就是 `GitHub上传包` 文件夹里的东西（**61 个文件 / 约 5MB**），已按隐私和体积精简过，GitHub 网页一批就能传完。

---

## 先记住两条网页上传的规矩

1. **一次最多 100 个文件**——本包 61 个，一批搞定，不用分批。
2. **拖文件夹会保留目录结构**——直接把 `firmware/`、`docs/` 这些文件夹拖进上传框，GitHub 会自动建成同名目录。但**别把最外层的 `GitHub上传包` 整个拖进去**，否则仓库里会多套一层；要拖的是**它里面**的内容。

---

## 第 1 步：注册 / 登录 GitHub

打开 https://github.com ，有账号点右上角 **Sign in**；没有点 **Sign up** 用邮箱注册并完成验证。

## 第 2 步：创建一个空仓库

> 如果你已经建好了仓库（比如论坛帖子里那个 `UV-K10-Pro-ESP32-remote`），**跳过本步，直接从第 3 步开始**。

1. 点右上角 **+** → **New repository**。
2. 按下面填：
   - **Repository name**：`UV-K10-Pro-ESP32-remote`（与论坛帖子里的地址保持一致；大小写不影响访问，但建议统一）
   - **Description**（可选，直接复制）：`UV-K10 Pro remote control via ESP32-S3 + ES8388 WebUI (CAT firmware required)`
   - 选 **Public**（公开）。
3. **三个勾都不要勾**："Add a README file"、"Add .gitignore"、"Choose a license"——传本地已有的，空仓库最省事。
4. 点 **Create repository**，然后点页面上的 **"uploading an existing file"**（或绿色 **Add file** → **Upload files**）。

## 第 3 步：上传文件（核心）

在文件管理器里打开 `GitHub上传包` 文件夹，全选里面的内容（`Ctrl+A`），整体拖到网页虚线上传框；或点 **"choose your files"** 全选。

- 拖进去后确认是 **61 个文件**，清单里能看到 `firmware/xxx.bin`、`docs/xxx` 这种带目录前缀的路径，以及根目录的 `硬件接线图文指南.html`。
- **`.gitignore` 是隐藏文件**：按 `Ctrl+A` 可能没选到（Windows 默认不显示隐藏文件），去"查看 → 显示 → 隐藏的项目"打开再选，或上传后按 3.4 补建。

等上传进度全部完成，**别中途关页面**。拉到最下方写提交说明：

- 标题：`UV-K10 Pro ESP32 remote controller v1.67-K10WEB（含音频隔离器接线指南）`
- 选 **Commit directly to the main branch**，点绿色 **Commit changes**。

如漏传：仓库主页 **Add file** → **Upload files** 补传；只改文字：进文件点铅笔图标编辑后 Commit。

## 第 4 步：验证上传成功

刷新仓库主页确认：

1. README 区域自动渲染出首页——能看到 **Designed by BI4IXO**、UV-K10 Pro 机型说明、功能列表。
2. 文件列表有这些目录：`assets`、`docs`、`firmware`、`firmware_source`、`radio_firmware`、`third_party_licenses`。
3. 点 **LICENSE** 显示 MIT 全文；`NOTICE.md` 能看到版权声明。
4. 点进 `firmware/` 能看到 `ESP32-ES8388-RADIO-v1.67-K10WEB.bin`；点进 `radio_firmware/UV-K10-Pro-TonTo/` 能看到 K10 的 CAT 注入固件。
5. 仓库地址是 `https://github.com/<你的用户名>/UV-K10-Pro-ESP32-remote`。

---

## 常见问题

| 现象 | 原因 / 解决 |
|---|---|
| 仓库里多了个 `GitHub上传包/` 文件夹 | 把最外层文件夹整个拖进去了。进该文件夹全选内容剪切回仓库根，或在网页逐个删后重传里面的内容。 |
| 文件数不对 / 明显少文件 | 隐藏文件没选全，或一次拖太多。用 Add file → Upload files 补传。 |
| 提示超过 100MB | 本包最大 1.5MB，不该遇到；真遇到说明选错文件夹了。 |
| README 没显示成首页 | 确认根目录有 `README.md`（不是套了一层子目录）。 |
| 想改私有 / 改名 | 仓库 **Settings** → General 最下方 Danger Zone。 |

## 关于精简掉的文件（心里有数即可）

- **K5 实拍素材**（demo.mp4 / 实物照 / WebUI 截图）：这些是 UV-K5 机型的照片，K10 专属包不放，避免误导；`assets/` 改为键位示意说明。
- **第三方库源码副本**：`firmware_source/` 不含 `lib/` 本地副本，编译时由 `lib_deps` 联网自动拉取，README 已说明。
- **TonTo 上游完整源码**：不随包分发，`build_cat_k10.py` 编译时会从上游 GitHub 克隆（或 `--src` 指定本地）。
- **EEPROM / 校准备份**：隐私数据，不公开。

## 最后确认：许可证

本项目代码 **MIT**（`LICENSE`）；第三方库（LGPL/MIT）与电台固件（Apache-2.0）各按原许可证，原文在 `third_party_licenses/`，来源与致谢在 `NOTICE.md`。**保留别人的版权声明和许可证文件，是遵守开源协议的最低要求**。
