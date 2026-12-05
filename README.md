# FlopNetwork Releases

本仓库用于分发 **FlopNetwork** 的加密自动更新版本（Windows / macOS 双端通用纯 Python 免 `.exe` 引导，零杀毒误报；无共享授权码无法解密源码）。

## 📥 一键下载（首次安装，约 20 KB）

- **免 EXE 引导包永久直链**：👉 [**点击下载 FlopNetwork-Starter-Win.zip**](https://github.com/runway6/flop-testnet-releases/releases/latest/download/FlopNetwork-Starter-Win.zip)
- **查看最新发行说明**：https://github.com/runway6/flop-testnet-releases/releases/latest

## 🚀 3 步快速启动（Windows / macOS 通用）

1. 下载上方 `FlopNetwork-Starter-Win.zip` 并**完整解压**到本地纯英文路径文件夹；
2. 确保电脑已安装 Python 3.10+ 且网络可访问 GitHub（如使用 Clash 等系统代理会自动兼容）；
3. 按系统启动，首次输入群主提供的**共享授权码**，即可自动验签解密全部源码与部署说明文档：
   - **Windows**：双击 `启动_Win.bat`
   - **macOS**：终端执行 `bash 启动_Mac.command`
   - **拉取源码直接发给 AI 使用**：执行 `python .autofactory/updater/main.py sync`（解密后目录内含 `DEPLOY_GUIDE.md`、`OPERATIONS_GUIDE.md` 与 `AI_PROMPT_GUIDE.md`）

## 🔄 自动更新与数据保护

- 更新器源码位于 `.autofactory/updater/`，完全透明、不含任何 `.exe` 可执行文件；
- 后续发布新版本后，直接再次运行启动脚本或 `sync` 即可自动完成增量热更新；
- 你的个人配置（`config/`、`data/`、`projects.yaml`、`mac_connection.json`、`hub/data/`）永不被更新覆盖；
- 如需回退到上一版本，在项目目录运行 `python .autofactory/updater/main.py rollback`。
