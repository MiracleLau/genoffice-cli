# genoffice-cli

koda 用的 genoffice 文档引擎发布包。**不是 genoffice 的官方仓库**——上游是 [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)（Apache-2.0），这里只放按需下载的构建产物。

## 装

一个平台一个包，包内自带运行时，不需要系统 node。先看 `SHA256SUMS` 取对应哈希再下——不要相信只跑 `curl | sh` 的写法。

```bash
set -e
V=$(curl -fsSIL --http1.1 --retry 5 --retry-all-errors -o /dev/null -w '%{url_effective}' \
	https://github.com/MiracleLau/genoffice-cli/releases/latest | sed -n 's#.*/tag/v##p')
[ -n "$V" ] || { echo "取不到最新版本号"; exit 1; }
case "$(uname -s)/$(uname -m)" in
  Darwin/arm64)              plat=darwin-arm64;;
  Darwin/x86_64)             plat=darwin-x64;;
  Linux/x86_64)              plat=linux-x64;;
  Linux/aarch64|Linux/arm64) plat=linux-arm64;;
  *) echo "不支持的平台：Windows 见下文 PowerShell 段，其他平台从源码构建"; exit 1;;
esac
base="https://github.com/MiracleLau/genoffice-cli/releases/download/v$V"
asset="genoffice-$V-$plat.tar.gz"
sha=$(curl -fsSL --http1.1 --retry 5 --retry-all-errors "$base/SHA256SUMS" | awk -v f="$asset" '$2 == f {print $1}')
[ -n "$sha" ] || { echo "这个发布里没有 $plat 的包"; exit 1; }
tmp=$(mktemp -d)
curl -fsSL --http1.1 --retry 5 --retry-all-errors "$base/$asset" -o "$tmp/g.tgz"
if command -v shasum >/dev/null 2>&1; then
	echo "$sha  $tmp/g.tgz" | shasum -a 256 -c -
else
	echo "$sha  $tmp/g.tgz" | sha256sum -c -
fi
mkdir -p "$HOME/.local/share/genoffice"
tar xzf "$tmp/g.tgz" -C "$HOME/.local/share/genoffice"
ln -sfn "$HOME/.local/share/genoffice/genoffice-$V-$plat" "$HOME/.local/share/genoffice/current"
"$HOME/.local/share/genoffice/current/genoffice" --version
```

Windows (PowerShell；Windows 10+ 自带 `tar`)：

```powershell
$plat='windows-x64'
$V=(curl.exe -fsSL --http1.1 "https://api.github.com/repos/MiracleLau/genoffice-cli/releases/latest" | ConvertFrom-Json).tag_name -replace '^v',''
if (-not $V) { throw "取不到最新版本号" }
$base="https://github.com/MiracleLau/genoffice-cli/releases/download/v$V"
$dst="$env:LOCALAPPDATA\genoffice"; New-Item -ItemType Directory -Force $dst | Out-Null
curl.exe -fsSL --http1.1 --retry 3 "$base/SHA256SUMS" -o "$dst\SHA256SUMS"
$asset="genoffice-$V-$plat.tar.gz"
$sha=(Select-String -Path "$dst\SHA256SUMS" -Pattern $asset).Line.Split() | Where-Object { $_ -match '^[0-9a-f]{64}$' }
curl.exe -fsSL --http1.1 --retry 3 "$base/genoffice-$V-$plat.tar.gz" -o "$dst\g.tgz"
$got=(Get-FileHash "$dst\g.tgz" -Algorithm SHA256).Hash.ToLower()
if ($got -ne $sha) { throw "下载校验失败：$got" }
tar xzf "$dst\g.tgz" -C $dst
& "$dst\genoffice-$V-$plat\genoffice.cmd" --version
```

装完固定用全路径：Unix 是 `~/.local/share/genoffice/current/genoffice`，Windows 是 `%LOCALAPPDATA%\genoffice\genoffice-<版本>-windows-x64\genoffice.cmd`。不需要 `PATH`。

版本号不写死：上面两段都是现取 `releases/latest`。上游引擎单独发版时，装新机器会自动拿到最新版；已经装好的机器不会自己升级——删掉 `current` 再跑一次安装即可。

## 包里是什么

| 文件 | 说明 |
|---|---|
| `genoffice` / `genoffice.cmd` | 启动脚本，转调同目录的 `runtime/bun` |
| `genoffice.cjs` | 31MB CLI bundle，docx / pptx / xlsx 引擎都在里面（jsdom 已内联） |
| `runtime/bun` | 自带运行时（Windows 是 `bun.exe`），不依赖系统 node/bun |
| `package.json` | `{"name":"genoffice"}`，上游靠它定位资源目录 |
| `skills/genoffice/SKILL.md` | 上游自带的命令手册 |
| `LICENSE` / `NOTICE` | Apache-2.0 |

各平台实测（本仓库发布前跑过）：

| 平台 | 包大小 | 解包 | 验证 |
|---|---|---|---|
| darwin-arm64 | 27MB | 89MB | `--version` / `docs read` / `docs apply` / `slides audit` / `create --spec` |
| darwin-x64 | 29MB | 94MB | `--version` / `docs read` / `slides audit`（Rosetta 下跑，Intel 真机未跑） |
| linux-arm64 | 43MB | 128MB | 干净 `debian:bookworm-slim` 容器里下载→校验→解包→`docs read` |
| linux-x64 | 44MB | 130MB | 同上（amd64 模拟） |
| windows-x64 | 45MB | 141MB | **未实测**（没有 Windows 环境），只有 `--version` 之外什么都没验过 |

冷启动约 0.24s。Linux 包比 macOS 大，因为 bun 的 Linux 二进制本身更大（已压过，压不动）。

## 已知限制

- 不含 Electron 渲染层：`render`、PDF 分页预览、`docx→pdf` 走应用导出的命令不可用（退出码 4）。结构编辑全部可用。
- PPT 版式用本机已装字体度量，跨机器可能多一行/少一行。
- `bun` 需要 AVX 才能跑 x64 构建。极老的 x64 CPU、屏蔽了 AVX 的虚拟机会打印 `CPU lacks AVX support`；这种机器要把包里的 `runtime/bun` 换成 [bun-v1.3.10 的 `-baseline` 构建](https://github.com/oven-sh/bun/releases/tag/bun-v1.3.10)（同版本、同文件名，换完重跑即可）。
- 需要桌面应用的命令——`render`、`open`、`selection`、`convert --to pdf`——直接返回 `code: 4 app_unavailable`，不会启动任何东西。`v0.10.0-k1` 在这里会尝试拉起 Electron 并弹一个「Unable to find Electron app at …/apps/shell」的窗口，`v0.10.0-k2` 已修（`appLaunch()` 只在真的存在 `apps/shell` 时才走 dev 分支）。
- 曾尝试 `bun build --compile` 的单文件版：pptx 可用，docx 在 jsdom 解析样式表时抛 `Attempted to assign to readonly property`（bun 编译态与 `bun run` 行为不一致），所以改为「bundle + bun 运行时」。Node SEA 注入后启动 `SIGSEGV`，也否了。
- 不想下 27–45MB、机器上已经有 node ≥22 或 bun 的话，只取 `genoffice.cjs`（约 6MB gz）加一个 shim 也能跑；各平台的包只是替你带好了运行时。

## 许可

上游 Apache-2.0，`LICENSE` / `NOTICE` 随包分发。本仓库只做打包，未修改上游的 ops 语义；构建期的三处改动：

1. `resources.ts`：`installDir()` 优先用可执行文件所在目录（单文件包里 `__dirname` 指向构建机）。
2. `dom.ts` + `build.mjs`：jsdom 改为打包内联，并在构建时把 `default-stylesheet.css` 与 `xhr-sync-worker.js` 的磁盘解析替换掉，否则单文件无法运行。
