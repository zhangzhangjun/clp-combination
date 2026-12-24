# One-command native deployment

> **钱包升级提醒**　旧容器可能将余额数据库保存在容器可写层。重建前请先按[钱包迁移、备份恢复与支付运营手册](docs/wallet-operations_CN.md)导出并核对原库。新版 Compose 默认挂载独立钱包目录，正式收款默认关闭。

On a CentOS/RHEL Linux server with systemd, install the prebuilt Go binary and
integrated management frontend with:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/zhangzhangjun/clp-combination/main/install.sh)
```

The installer finds the latest GitHub Release, downloads the matching
`linux/amd64` or `linux/arm64` package, verifies its SHA256 checksum, installs a
systemd service, and starts it.
Docker, Python, uv, Playwright, Chromium and Xvfb are not required. CLIProxyAPI
serves the OpenAI and Anthropic compatible endpoints on port `8317`, for example:

```text
POST http://server:8317/anthropic/claude/v1/messages
```

On a fresh install, the installer generates a client API key and management key
and prints them once. Save both.

管理面板自更新时，原生升级工作器会检查新进程，并探测配置监听地址上的
`/healthz`；确认就绪后才删除回滚备份。探针以 `cliproxyapi` 账号运行，
HTTPS 使用 `tls.cert` 中的证书验证监听服务。连续五次探测失败后，工作器
恢复旧二进制、前端文件和版本文件。可通过以下命令查看原因：

```bash
journalctl -u cliproxyapi-health-check.service -u cliproxyapi-restart.service
```

已有安装需要在**包含 `-health-check` 的配套版本发布后**，重新执行一次更新后的
安装脚本，以更新 root 持有的升级工作器并安装探针单元。仅通过管理面板升级
不会替换这些系统文件。

To build the downloadable CentOS-compatible release on Windows, run
`buliu\build-release.bat` (defaults to amd64; pass `arm64` for ARM servers).
The stable archives and checksums are written to `dist/`, while versioned
archives are attached to GitHub Releases. The Windows BAT also attempts to
publish the same release and installer files to Gitee after GitHub succeeds;
Gitee mirror failures are reported without blocking the GitHub release.
When an archive exceeds the Gitee attachment threshold, the mirror uploads
90 MiB parts (`.tar.gz.part001`, `.part002`, and so on), the original `.sha256`,
and a `.tar.gz.download.sh` helper. Download that helper from the same Gitee
release and run it with `bash`: it downloads the parts through their actual
attachment URLs, merges them in order, and verifies the original archive's
SHA256 before saving it in the current directory. All parts must download and
the merged archive must pass verification before replacing an existing archive. Small Gitee
packages and GitHub packages remain single archives. The one-command installer
above continues to use GitHub.
The Windows builder checks disk space before building and places its temporary
files and Go/npm caches on a local drive with at least 5 GiB free. If the
repository drive cannot hold both final archives, it saves them in
`<build-drive>:\CLIProxyAPI-build\dist` instead and prints the actual output paths.
Existing release files remain in place; failed build workspaces are preserved
at the path shown in the error for inspection or recovery.
Configure write access for both hosts before publishing, and verify that the
raw GitHub `install.sh` URL returns HTTP 200 before deployment.

The ai-chat H3 30-second workflow uses `ffmpeg.wasm` in the requesting user's browser
to extract the continuity frame and join the two clips; this mode does not need
server-side `ffmpeg` or `ffprobe`. The user must keep the page open until processing
and upload finish. The browser downloads an approximately 32 MiB WebAssembly core
on first use and uses the user's memory, CPU, and network bandwidth. The final MP4
is uploaded to the server for playback and retention.

The direct server-processing H3 workflow still requires `ffmpeg` and `ffprobe`
(the 6/10/15-second H3 routes do not). Place both executables in the application's
sibling `tools/` directory, beside the server binary, or on `PATH`, with MP4 and
JPEG support. The browser bundle currently uses `@ffmpeg/core` (GPL-2.0-or-later);
review redistribution and license compatibility before publishing the frontend.

Virash 的 15 秒额度拼接流程也需要服务器提供 `ffmpeg`（支持 H.264/AAC）与
`ffprobe`。Windows 打包脚本现已按 `amd64` / `arm64` 自动下载、校验并随包提供
FFmpeg 7.0.2 静态工具，放在 `cli-proxy-api` 同目录；无需在云服务器另行安装。
`buliu\build-release.bat` 将压缩包按版本和架构保存在构建盘的
`CLIProxyAPI-build\cache\media`，后续打包先校验 SHA256，校验通过就不再下载。
仓库盘不足 5 GiB 时，优先选用空间足够的固态盘；无法识别介质时按剩余空间选择。
归档为两个工具保留 `755` 执行权限，`install.sh` 与 `start.sh` 也会恢复该权限。
原始许可证、构建说明和对应源码地址保存在 `licenses/ffmpeg/`，下载来源及 SHA256
同时记录在 `build-metadata.json`。若自行部署源码，也可将两个程序加入 `PATH`，
或将 `FFMPEG_PATH` 指向与 `ffprobe` 同目录的 FFmpeg 可执行文件。
服务在消耗视频额度前检查工具，再按 5 秒额度、10 秒积分
顺序生成并拼接；工具未就绪时明确报错。没有可用视频额度时沿用原来的积分生成。

The server uses the embedded model catalog by default. The SQLite request-log
index keeps at most 100 detailed rows by default; older rows remain represented
in aggregate usage tables. Change `request-log-max-records` in `config.yaml` to
configure this limit; use `0` to disable it.
