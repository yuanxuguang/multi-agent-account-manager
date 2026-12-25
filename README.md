# 叠号 Studio

**简体中文** · [English](README.en.md)

叠号 Studio 是独立维护的 AI 多账号桌面工作台，基于 [ldjx7/multi-agent-account-manager v0.9.14](https://github.com/ldjx7/multi-agent-account-manager/tree/19abed8bf2fc4870aca5974bc90af70c60a813a3) 的开源社区版，沿用 [Apache License 2.0](LICENSE)。

## 与上游的差异

- 重新设计桌面界面，移除广告位、赞助入口、福利抽奖和上游推广弹窗。
- 可以与原版叠号并装。Studio 使用独立的数据目录 `~/Library/Application Support/com.yuanxuguang.diehao.studio/`，首次启动需单独添加账号。
- 在 macOS 上，默认按 `⌘ + ⌥ + ⇧ + M` 显示或隐藏主窗口，按 `Control + Option + Shift + Esc` 急停电脑控制。
- Studio 只加载内置前端，不接收上游客户端更新或前端热更新。升级时请从本分支的新版源码重新构建。
- 按下方命令构建时不预设官方云服务地址。可从首页直接添加 AI 平台账号。使用右上角的叠号账号登录或云同步时，需自行配置服务。
- 仅包含公开源码，未包含官方闭源 Pro 扩展。当前构建仅在 Apple Silicon Mac 上验证。

## 在本机构建

准备 Xcode 命令行工具、原生 arm64 版 Node.js 22.13 或更高版本、npm 和最新稳定版 Rust。以下命令从仓库根目录执行。准备脚本会从 [SagerNet/sing-box](https://github.com/SagerNet/sing-box/releases/tag/v1.12.24) 下载 macOS ARM64 版 sing-box 1.12.24。

```bash
npm ci
node scripts/fetch-sing-box.mjs --targets aarch64-apple-darwin
npm run tauri -- build --bundles app --config src-tauri/tauri.desktop.conf.json --ci

APP="src-tauri/target/release/bundle/macos/叠号 Studio.app"
codesign --force --sign - "$APP/Contents/MacOS/sing-box"
codesign --force --sign - "$APP"
codesign --verify --deep --strict "$APP"
```

验证通过后，可将生成的 `叠号 Studio.app` 拖到“应用程序”。以上为本机临时签名（ad hoc），未经过 Apple 公证。

## 上游资料与致谢

[原版使用文档](https://github.com/ldjx7/multi-agent-account-manager/blob/19abed8bf2fc4870aca5974bc90af70c60a813a3/README.md)和[原版截图](docs/screenshots)供了解多账号、群聊和代理池功能。上游文档中的安装包、界面和 Pro 功能说明适用于原版。

上游项目参考了 [qybaihe/botark](https://github.com/qybaihe/botark) 的原生协议设计与 [Resinat/Resin](https://github.com/Resinat/Resin) 的粘性代理路由。感谢 [LINUX DO](https://linux.do/) 社区。
