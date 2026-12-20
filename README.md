# NcmDump

> 把网易云音乐 `.ncm` 加密文件转换为可播放音频的 Android 工具  
> An Android tool that decrypts NetEase Cloud Music `.ncm` files into playable audio

[中文](#中文) · [English](#english)

**版本 / Version:** 1.0.0 (1)  
**包名 / Package:** `com.ncmdump.app`  
**系统 / Android:** 8.0+ (minSdk 26 / targetSdk 34)  
**大小 / Size:** ~4.8 MB  
**下载 / Download:** [NcmDump_1.0.0.apk](./NcmDump_1.0.0.apk)  
**SHA-256:** `cf742c9416e7b90e3b0230ed0950c2d7f2a77963d7561df519d68034620c8046`

---

## 中文

### 简介

NcmDump 是一个运行在 Android 上的 NCM 解密工具。它读取 NCM 文件的文件头、密钥和元数据，还原出其中的原始音频（FLAC / MP3 等），再把结果写到用户选择的输出目录。应用完全在本地完成转换，没有网络权限，也不会上传文件。

针对 Android 11 以后无法直接访问 `Android/data` 的限制，NcmDump 提供两种文件来源：系统文件选择器（SAF）适合公共目录，Shizuku 模式用于读取音乐应用在 `Android/data` 下的缓存目录。

### 功能

- **NCM 解析与解密**：校验文件头，读取密钥与元信息，解密音频数据并输出为可播放格式。
- **格式识别**：根据 NCM 内部数据识别原始编码，常见输出为 FLAC 或 MP3。
- **FLAC 标签写回**：转换 FLAC 时写入/保留歌曲元数据，尽量避免转换后丢失标题、歌手等信息。
- **批量扫描**：选择目录后自动统计其中的 `.ncm` 文件并逐个转换，结束时显示成功和失败数量。
- **两种文件来源**：
  - SAF 公共目录：直接通过系统文件选择器访问下载、音乐等公共目录；
  - Shizuku 模式：扫描 `Android/data` 下受限目录中的 NCM 文件。
- **错误提示**：对文件头错误、密钥异常、文件损坏、输出目录不可写等情况给出明确提示。
- **离线处理**：无网络权限，不上传、不收集文件。

### 来源模式对比

| 模式 | 适用位置 | 是否需要 Shizuku | 说明 |
|---|---|---|---|
| 公共目录（SAF） | 下载、音乐等公共目录 | 否 | 通过系统文件选择器授权，适合手动把文件放在公共目录 |
| Shizuku 模式 | `Android/data` 等受限目录 | 是 | 需要先安装并运行 Shizuku，再给 NcmDump 授权 |

### 使用方法

1. 安装 APK，并允许应用读取、写入存储。
2. 选择文件来源：
   - 选择「公共目录」：用系统文件选择器找到放有 `.ncm` 文件的文件夹；
   - 选择「Shizuku」：启动 Shizuku 并授权后，选择或填写 NCM 所在目录。
3. 选择输出文件夹。
4. 点击开始转换，等待扫描和批量转换完成。
5. 到输出文件夹查看转换后的音频文件；建议确认结果后再决定是否删除原始 NCM。

### 常见问题

**Q：为什么扫描不到 `Android/data` 里的文件？**  
A：Android 11 以后该目录受系统限制。请使用 Shizuku 模式，并确认 Shizuku 服务正在运行、已给 NcmDump 授权。

**Q：必须安装 Shizuku 吗？**  
A：不需要。文件放在下载、音乐等公共目录时，直接用公共目录模式即可；只有访问 `Android/data` 才需要 Shizuku。

**Q：转换失败提示「不是有效的 NCM 文件」怎么办？**  
A：先确认文件扩展名和文件头确实是 `.ncm`，再检查文件是否完整；损坏或不完整的文件无法还原。

**Q：转换后没有声音或文件很小？**  
A：确认输出目录可用、剩余空间足够；如果源文件本身不完整，解密后可能无法得到完整音频。

### 权限说明

| 权限 | 用途 |
|---|---|
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | 读取 NCM 文件、写入转换结果 |
| `moe.shizuku.manager.permission.API_V23` | 通过 Shizuku 访问 `Android/data` 等受限目录 |

### 版本信息

- 版本：1.0.0（versionCode 1）
- 包名：`com.ncmdump.app`
- APK：`NcmDump_1.0.0.apk`
- APK 大小：4,760,702 字节（约 4.8 MB）
- SHA-256：`cf742c9416e7b90e3b0230ed0950c2d7f2a77963d7561df519d68034620c8046`

### 使用提示

- 仅用于处理你有权访问和处理的本地文件；请遵守所在地区法律及平台使用条款。
- 转换前建议保留原始 `.ncm`，避免输出目录选择错误导致丢失。
- 本仓库提供编译好的 APK 与说明，不包含源代码。

---

## English

### Overview

NcmDump is an Android utility for decrypting NCM files. It reads the NCM header, key, and metadata, extracts the original audio (FLAC / MP3 and similar formats), and writes the result to a user-selected output folder. All processing happens locally; the app requests no network permission and uploads nothing.

Because Android 11+ restricts direct access to `Android/data`, NcmDump offers two sources: the system file picker (SAF) for public folders, and a Shizuku mode for reading NCM caches under `Android/data`.

### Features

- **NCM parsing and decryption**: validates the header, reads the key and metadata, decrypts the audio payload, and writes a playable file.
- **Format detection**: identifies the original encoding stored inside the NCM container; typical output is FLAC or MP3.
- **FLAC tag handling**: writes/preserves metadata when producing FLAC, keeping title, artist, and similar fields where possible.
- **Batch scanning**: scans a selected folder for `.ncm` files, converts them one by one, and reports success/failure counts.
- **Two file sources**:
  - SAF public folders: use the system file picker for Downloads, Music, etc.;
  - Shizuku mode: scan restricted folders such as `Android/data`.
- **Clear error messages**: reports bad headers, invalid keys, truncated files, and unwritable output folders.
- **Offline by design**: no network permission, no uploads, no file collection.

### Source modes

| Mode | Best for | Needs Shizuku? | Notes |
|---|---|---|---|
| Public folder (SAF) | Downloads, Music, other public folders | No | Use the system file picker to grant access |
| Shizuku mode | `Android/data` and other restricted folders | Yes | Requires Shizuku running and permission granted to NcmDump |

### Getting started

1. Install the APK and allow storage access.
2. Choose a source:
   - **Public folder**: pick the folder containing `.ncm` files with the system picker;
   - **Shizuku**: start Shizuku, grant access, then select or enter the NCM folder.
3. Choose an output folder.
4. Start conversion and wait for scanning and batch conversion to finish.
5. Check the output folder before deciding whether to remove the original NCM files.

### FAQ

**Q: Why can't Shizuku-free mode see files in `Android/data`?**  
A: Android 11+ restricts that directory. Use Shizuku mode and make sure the service is running and permission has been granted to NcmDump.

**Q: Is Shizuku required?**  
A: No. Use the public-folder mode for Downloads/Music and other public folders. Shizuku is needed only for `Android/data`.

**Q: Conversion fails with "not a valid NCM file".**  
A: Confirm the file is a real `.ncm` file and check that it is complete. Truncated or corrupted files cannot be recovered.

**Q: The output is silent or very small.**  
A: Verify the output folder is writable and has free space; an incomplete source file may not produce complete audio.

### Permissions

| Permission | Purpose |
|---|---|
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Read NCM files and write converted audio |
| `moe.shizuku.manager.permission.API_V23` | Access `Android/data` and other restricted paths through Shizuku |

### Build information

- Version: 1.0.0 (versionCode 1)
- Package: `com.ncmdump.app`
- APK: `NcmDump_1.0.0.apk`
- APK size: 4,760,702 bytes (~4.8 MB)
- SHA-256: `cf742c9416e7b90e3b0230ed0950c2d7f2a77963d7561df519d68034620c8046`

### Usage notes

- Only process files you have the right to access. Follow local laws and platform terms.
- Keep the original `.ncm` files until you have verified the output.
- This repository provides the compiled APK and documentation only; source code is not included.

---

> 功能说明基于 APK 解包信息整理，未修改应用二进制。 / Feature descriptions are based on APK inspection; the app binary is unmodified.
