# xiaotuan-pet

「阿团桌宠」的跨平台：**Rust + Tauri 2 + Svelte 5**。
Windows(x64/arm64) 与 macOS(x86_64/aarch64) 四 target 同一份代码。真实美术/音效已从原应用接入。

## 形态与嘿咻（核心语义）

- **主宠形态**：`cat`（猫）/ `human`（人）/ `ball`（已收起）。
- **收缩态就是原版「嘿咻」形象**（`settings/ic_hx.png` 圆头大眼黑猫头像，**不是金属球**）。
- **ball是独立实体**，可与主宠并存、可多只：`Ball` 独自、`Ball+Cat`、`Ball+Human`，上限 `ballKeep`。
- 一键收球：任意形态**一步直达**球（不经猫）；球**双击**展开；球→猫→人链路可用。
- 每只黑球一个独立透明小窗口，独立行为、独立穿透。

## 运行与构建

```bash
# 前端构建（本仓库必须用这条；pnpm build 会因 esbuild 安装脚本被忽略而失败）
node node_modules/vite/bin/vite.js build

# Rust 编译/测试/静态检查
cargo build
cargo test
cargo clippy --all-targets -- -D warnings
```

四 target：

```bash
rustup target add aarch64-apple-darwin x86_64-apple-darwin \
                  x86_64-pc-windows-msvc aarch64-pc-windows-msvc

# macOS universal
 cargo tauri build --target aarch64-apple-darwin
 cargo tauri build --target x86_64-apple-darwin
 lipo -create ...  # 合并为 universal

# Windows：需 MSVC 工具链或 CI（windows-latest）
cargo check --target x86_64-pc-windows-msvc
cargo check --target aarch64-pc-windows-msvc
```

> 本机 macOS 上交叉到 Windows 会卡在 `ring`（updater 的 TLS 依赖）的 C 编译——需 MSVC C 工具链 /
> `cargo-xwin` / Windows runner。这不是代码问题。
>
> **四 target 出包由 CI 覆盖**：`.github/workflows/ci.yml` 在 `windows-latest` 上跑
> x64 / arm64 的 `cargo test` + `tauri build --bundles nsis`，在 `macos-14` 上跑
> `universal-apple-darwin` 的 `.app` 构建，产物作为 artifact 上传。

## 设计要点

- **单写者状态**：Rust `StateStore` 权威，点路径改写，去抖 500ms 原子写盘，`state-changed` 广播多窗口。
- **动态穿透**：`cursor_position()` 直接问 OS（穿透时也拿得到），70ms 轮询发 `input:cursor`（窗口相对）+ `input:cursor-global`（桌面全局）；前端按精灵 alpha `hitTest` 决定 `setIgnoreCursorEvents`。
- **单一帧循环**：`FrameScheduler` 三档帧率（idle 250ms / active rAF / boost 受 `fpsCap`），空闲 CPU 压到最低。
- **macOS 零影片依赖的关键路径**：收缩态「嘿咻」直接用原版 `settings/ic_hx.png`（`forms/ironBall.ts` 绘制，缺失才退回 `heixiu.ts` 程序化同类造型）；猫↔球收/展是 `stow.json` 的**逐帧 PNG 动画**；拖拽用 `lift_*` 骨骼段（拎起→吊着→落地）。三者不吃 VP9-alpha，WKWebView 也一致。
- **配置驱动调度**：喝水/伸懒腰/吃饭/睡觉/倒计时 + 自定义提醒 + 看剧安静/夜间静音/吃饭守卫 Guard。
- **Finder**：SQLite 轻量索引（只存名字/路径/时间/大小，不读内容不联网），根目录 mtime 增量重扫，搜索/打开/显示/复制路径。

## macOS 权限

输入监控（全局键盘/打字音）需要系统授权。应用内可**深链**到「系统设置 → 隐私与安全 → 输入监控 / 辅助功能」，
并用 `IOHIDCheckAccess` / `IOHIDRequestAccess` 查询/请求授权状态（命令 `permission_status` / `open_privacy_settings`）。

## 已知边界

- Windows 两 target 需在 Windows/CI 出包验证（本机无 MSVC 交叉工具链）。
- 高 DPI 多屏 `safe_bounds` 为主屏逻辑坐标近似；自动栖息 v1 回主屏底边落脚点。
- 自动更新插件已注册，`pubkey` / `endpoints` 为空，发布前需填 `src-tauri/tauri.conf.json`。
- 第三方 `block@0.1.6`（Cron 传递依赖）有 future-incompat 提示，无法在本仓库消除。
