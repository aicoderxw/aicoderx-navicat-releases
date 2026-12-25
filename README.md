# ACNavicat Releases

ACNavicat（Windows MySQL 客户端）的**公开更新发布仓库**。源码仓库 `aicoderxw/acnavicat` 为私有，本仓库仅用于存放安装包、Release 与更新清单 `update.json`。

## 客户端检查更新

应用内「检查更新」（侧边栏 ☁ 按钮 / 设置 → 关于与更新）默认读取本仓库的**最新 Release**（GitHub Releases API）：

```
https://api.github.com/repos/aicoderxw/aicoderx-navicat-releases/releases/latest
```

也可以在「设置 → 更新检查地址」中填写自定义更新清单 `update.json`：

```
https://raw.githubusercontent.com/aicoderxw/aicoderx-navicat-releases/main/update.json
https://cdn.jsdelivr.net/gh/aicoderxw/aicoderx-navicat-releases@main/update.json   （部分网络 raw 不可达时可用）
```

## update.json 字段

| 字段 | 说明 |
|---|---|
| `version` | 最新版本号（语义化版本，如 `0.2.0`） |
| `notes` | 更新说明（字符串数组或字符串） |
| `publishedAt` | 发布时间（ISO 8601） |
| `downloadUrl` | 推荐下载地址（客户端「前往下载」使用） |
| `releaseUrl` | 发布页面地址 |
| `size` | 安装包字节数 |
| `sha256` | 安装包 SHA-256 校验值 |
| `assets` | 可选：文件列表 `[{ "name", "url", "size" }]` |

## 发布新版本步骤

1. 更新源码仓库中的版本号（`package.json`、`src-tauri/Cargo.toml`、`src-tauri/tauri.conf.json`、界面显示版本）。
2. 构建独立可执行文件：`cargo build --release -p acnavicat --features custom-protocol`（或 `npm run tauri build` 生成安装包）。
3. 在本仓库创建 Release，tag 为 `vX.Y.Z`，上传文件 `ACNavicat_X.Y.Z_x64.exe`（或 NSIS 安装包）；Release 说明写更新内容。
4. 修改 `main` 分支的 `update.json`：更新 `version`、`notes`、`publishedAt`、`downloadUrl`、`releaseUrl`、`size`、`sha256`、`assets` 并提交。
5. 已安装的客户端点击「检查更新」即可发现新版本并跳转下载。

## 安全

- 请仅从本仓库 Releases 下载；下载后可用 `certutil -hashfile ACNavicat_X.Y.Z_x64.exe SHA256` 与 `update.json` 中的 `sha256` 比对。
- 源码仓库保持私有，本仓库不包含源码。
