# genoffice-cli

koda 用的 genoffice 文档引擎发布包。**不是 genoffice 的官方仓库**——上游是 [genspark-ai/genoffice](https://github.com/genspark-ai/genoffice)（Apache-2.0），这里只放按需下载的构建产物。

## 装

macOS (Apple Silicon)：

```bash
set -e
V=0.10.0-k1
sha=$(curl -fsSL --http1.1 --retry 3 "https://github.com/MiracleLau/genoffice-cli/releases/download/v$V/SHA256SUMS" | awk '$2 ~ /darwin-arm64/ {print $1}')
tmp=$(mktemp -d)
curl -fsSL --http1.1 --retry 3 "https://github.com/MiracleLau/genoffice-cli/releases/download/v$V/genoffice-$V-darwin-arm64.tar.gz" -o "$tmp/g.tgz"
echo "$sha  $tmp/g.tgz" | shasum -a 256 -c -
mkdir -p "$HOME/.local/share/genoffice"
tar xzf "$tmp/g.tgz" -C "$HOME/.local/share/genoffice"
ln -sfn "$HOME/.local/share/genoffice/genoffice-$V-darwin-arm64" "$HOME/.local/share/genoffice/current"
"$HOME/.local/share/genoffice/current/genoffice" --version
```

装完固定在 `~/.local/share/genoffice/current/genoffice`，不需要 `PATH`，不需要系统 node。

## 包里是什么

| 文件 | 说明 |
|---|---|
| `genoffice` | 启动脚本，转调同目录的 `runtime/bun` |
| `genoffice.cjs` | 32MB CLI bundle，docx / pptx / xlsx 引擎都在里面（jsdom 已内联） |
| `runtime/bun` | 自带运行时，58MB，不依赖系统 node/bun |
| `skills/genoffice/SKILL.md` | 上游自带的命令手册 |

解包 89MB，压缩 27MB，冷启动约 0.24s。

## 已知限制

- macOS arm64 单平台构建；其他平台需要自行从上游构建。
- 不含 Electron 渲染层：`render`、PDF 分页预览、`docx→pdf` 走应用导出的命令不可用（退出码 4）。结构编辑全部可用。
- PPT 版式用本机已装字体度量，跨机器可能多一行/少一行。
- 曾尝试 `bun build --compile` 的单文件版：pptx 可用，docx 在 jsdom 解析样式表时抛 `Attempted to assign to readonly property`（bun 编译态与 `bun run` 行为不一致），所以这里改为「bundle + bun 运行时」。

## 许可

上游 Apache-2.0，`LICENSE` / `NOTICE` 随包分发。本仓库只做打包，未修改上游的 ops 语义；构建期的三处改动：

1. `resources.ts`：`installDir()` 优先用可执行文件所在目录（单文件包里 `__dirname` 指向构建机）。
2. `dom.ts` + `build.mjs`：jsdom 改为打包内联，并在构建时把 `default-stylesheet.css` 与 `xhr-sync-worker.js` 的磁盘解析替换掉，否则单文件无法运行。
