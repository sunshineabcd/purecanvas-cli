# purecanvas CLI (v26.12.19)

PureCanvas 独立命令行工具，与 PureCanvas App 的版本号保持一致。支持模拟器采集与 FlowRunner UI 流程、多语言截图项目创建、设备外壳排版、渲染与商店规格校验，以及 App Store Connect 离线交付包导出。

## 下载安装

### Homebrew（推荐）

```bash
brew trust --formula sunshineabcd/tap/purecanvas && brew install sunshineabcd/tap/purecanvas
```

### 直装

```bash
curl -fsSL https://github.com/sunshineabcd/purecanvas-cli/raw/v26.12.19/purecanvas-cli-26.12.19.zip -o /tmp/purecanvas-cli.zip && mkdir -p ~/.local ~/.local/bin && ditto -x -k /tmp/purecanvas-cli.zip ~/.local && ln -sf ~/.local/purecanvas-cli-26.12.19/purecanvas ~/.local/bin/purecanvas
```

## 要求

- macOS 14+，Apple Silicon
- Xcode 命令行工具；FlowRunner 采集需要完整 Xcode

## 26.12.19 更新

- `capture --engine flow` 会在启动前检查当前 FlowRunner 是否支持流程要求的启动参数，避免旧 Runner 静默丢弃语言、环境变量或启动参数。
- `new --locales` 支持按匹配的语言子目录一次创建多语言项目，并校验文件名与像素尺寸一致后只写入一次项目。
- `export-package` 可校验并导出多语言 ASC 截图交付包，生成含尺寸、顺序和 SHA-256 的 `delivery.json`；订阅审核材料单独打包，不会混入截图组。
- 新项目可根据输入截图尺寸与方向推断预设。

## 快速开始

```bash
./purecanvas --version
./purecanvas help
./purecanvas capture doctor
./purecanvas capture describe --bundle-id com.example.app
./purecanvas new --images screenshots/ --locales zh-Hans,en-US --out App.pcanvas
./purecanvas export-package --store asc --bundle-id com.example.app --version 1.0 --dir rendered/ --out delivery/
```

常驻采集桥（供 PureCanvas App 与 MCP 使用）：

```bash
./purecanvas serve
```

## 校验下载包

```bash
shasum -a 256 purecanvas-cli-26.12.19.zip
# e4049c758ee2286254eb5813875c12937d1507c3d16ff418378655d2cd4b75d3
```

本包由 macOS Apple Silicon Release 构建；此发行环境未配置 Developer ID Application 证书，二进制未做 Developer ID 签名或公证。包内包含 FlowRunner 工程源码，不包含 PureCanvas App 源码。
