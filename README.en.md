# 叠号 Studio

[简体中文](README.md) · **English**

Diehao Studio is an independently maintained desktop app for managing multiple AI accounts. It is based on the open-source community edition of [ldjx7/multi-agent-account-manager v0.9.14](https://github.com/ldjx7/multi-agent-account-manager/tree/19abed8bf2fc4870aca5974bc90af70c60a813a3) and retains the [Apache License 2.0](LICENSE).

## Changes from upstream

- Studio redesigns the desktop interface and removes advertising, sponsor links, giveaways and promotional pop-ups.
- Both apps can coexist on the same Mac. Studio stores its data in `~/Library/Application Support/com.yuanxuguang.diehao.studio/`. Add your accounts separately on first launch.
- On macOS, press `⌘ + ⌥ + ⇧ + M` to show or hide the main window and `Control + Option + Shift + Esc` to stop desktop control.
- Studio loads the bundled frontend and skips upstream application and frontend updates. To upgrade, rebuild from the latest source on this branch.
- The build below has no preconfigured official cloud endpoint. Add AI platform accounts directly on the home screen. Configure a server if you want to sign in to a Diehao account or use cloud sync.
- This build contains only publicly available source code and excludes the official closed-source Pro extensions. Build verification covers Apple Silicon Macs only.

## Build locally

Install Xcode Command Line Tools, native arm64 Node.js 22.13 or later, npm and the current stable Rust toolchain. Run these commands from the repository root. The preparation script downloads sing-box 1.12.24 for macOS ARM64 from [SagerNet/sing-box](https://github.com/SagerNet/sing-box/releases/tag/v1.12.24).

```bash
npm ci
node scripts/fetch-sing-box.mjs --targets aarch64-apple-darwin
npm run tauri -- build --bundles app --config src-tauri/tauri.desktop.conf.json --ci

APP="src-tauri/target/release/bundle/macos/叠号 Studio.app"
codesign --force --sign - "$APP/Contents/MacOS/sing-box"
codesign --force --sign - "$APP"
codesign --verify --deep --strict "$APP"
```

After verification, drag the generated `叠号 Studio.app` into Applications. These commands apply ad hoc signatures for local use. The resulting app has no Apple notarization.

## Upstream documentation and credits

See the [upstream guide](https://github.com/ldjx7/multi-agent-account-manager/blob/19abed8bf2fc4870aca5974bc90af70c60a813a3/README.en.md) and [upstream screenshots](docs/screenshots) for background on accounts, group chats and proxy pools. The downloads, interface and Pro features described there apply to the original release.

Upstream credits [qybaihe/botark](https://github.com/qybaihe/botark) for the native protocol design, [Resinat/Resin](https://github.com/Resinat/Resin) for sticky proxy routing and the [LINUX DO community](https://linux.do/) for its support.
