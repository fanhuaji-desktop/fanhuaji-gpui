# 繁化姬 GPUI

[English](README.md) | 正體中文

[![CI](https://github.com/fanhuaji-desktop/fanhuaji-gpui/actions/workflows/ci.yml/badge.svg)](https://github.com/fanhuaji-desktop/fanhuaji-gpui/actions/workflows/ci.yml)

以 [GPUI](https://gpui.rs) 撰寫的[繁化姬](https://zhconvert.org)桌面應用程式：
[fanhuaji-tauri](https://github.com/fanhuaji-desktop/fanhuaji-tauri) 的原生 Rust 改寫版，不使用
WebView。透過 zhconvert.org API 在繁簡體之間轉換中文文字檔（txt、srt、ass、lrc、vtt、csv、json、
xml、html、md、epub）。

API 用戶端、分段、編碼偵測、EPUB 處理與備份都來自 Tauri repo 的 `fanhuaji-core` crate，兩個
App 共用同一套後端。

> 這是第三方用戶端，並非繁化姬官方產品。
>
> **Beta：** 這個版本正在公開測試，遇到問題請到
> [Issues](https://github.com/fanhuaji-desktop/fanhuaji-gpui/issues/new/choose) 回報。日常使用請選
> 穩定的 [Tauri 版](https://github.com/fanhuaji-desktop/fanhuaji-tauri)。

## 下載

前往 [Releases](https://github.com/fanhuaji-desktop/fanhuaji-gpui/releases) 下載最新版本：

| 平台 | 架構 | 檔案 |
|------|------|------|
| macOS | Apple Silicon | `Fanhuaji-macos-aarch64.zip` |
| macOS | Intel | `Fanhuaji-macos-x86_64.zip` |
| Windows | x86_64 | `Fanhuaji-windows-x86_64.zip` |
| Linux | x86_64 | `Fanhuaji-linux-x86_64.zip` |
| Linux | ARM64 | `Fanhuaji-linux-aarch64.zip` |

沒有安裝程式：解壓縮後直接執行 `Fanhuaji.app`（macOS）、`fanhuaji-gpui.exe`（Windows）或
`fanhuaji-gpui`（Linux）。請放在有寫入權限的位置，例如 `/Applications` 或家目錄下的資料夾：
接受新版本時，App 會直接取代這個檔案來更新自己。

### 首次開啟

由於應用程式未經簽名，系統會在第一次開啟時警告。

- **macOS** 會顯示「無法打開」。點擊 **Done**（完成），前往 **系統設定 → 隱私與安全性**，在
  「Fanhuaji was blocked」旁點擊 **仍要打開**。或在終端機執行
  `xattr -cr /Applications/Fanhuaji.app`。
- **Windows** SmartScreen 會顯示「Windows 已保護您的電腦」。點擊 **其他資訊 → 仍要執行**。

## 功能

- 拖入檔案或資料夾即開始轉換（也可關閉自動轉換，改按「轉換」）
- 支援 txt、srt、ass、ssa、lrc、vtt、sub、csv、tsv、json、xml、html、md、nfo、**epub**
- EPUB 電子書逐章轉換，保留結構、CSS 與圖片
- 逐句對照預覽原文與轉換結果，改動處會標出來（EPUB 不支援預覽）
- 覆蓋原檔前先備份，結束 App 前都能按「復原」放回原檔
- 轉換中可停止、重試失敗的檔案、移除單一檔案或清除已完成
- 鍵盤操作：方向鍵切換檔案，⌘/Ctrl+O 加入檔案，⌘/Ctrl+Enter 開始轉換
- 多種轉換模式：繁體化、簡體化、台灣化、香港化、中國化、注音化、拼音化、火星化等
- 詞語模組設定（自動 / 啟用 / 停用）
- 自訂取代規則（轉換前取代、轉換後取代、保護詞彙）
- 自訂輸出資料夾與命名方式（自動命名、自訂後綴、覆蓋原檔）
- 所有設定自動記憶（重啟後保留）
- 介面支援正體中文、簡體中文、English；淺色、深色或跟隨系統主題
- 應用程式內更新，下載檔經過簽章驗證

## 建置

```bash
cargo run                       # 除錯版建置
cargo test                      # 單元測試
cargo clippy --all-targets -- -D warnings
./scripts/bundle-macos.sh       # target/release/bundle/Fanhuaji.app（未簽名）
```

不需要完整的 Xcode：Metal shader 在啟動時編譯（`runtime_shaders`）。
Linux 需要 `libxkbcommon-x11-dev libwayland-dev libvulkan-dev libfontconfig-dev
libx11-xcb-dev libzstd-dev`（見 `.github/workflows/ci.yml`）。

`fanhuaji-core` 是指向 Tauri repo 的 git 相依套件。要搭配本機 checkout 開發，請在
`.cargo/config.toml`（不要提交）加入：

```toml
[patch."https://github.com/fanhuaji-desktop/fanhuaji-tauri"]
fanhuaji-core = { path = "../fanhuaji-tauri/src-tauri/core" }
```

## 發布

更新 `Cargo.toml` 的 `version`，再推送 tag `v<version>`。`release.yml` 會建置 macOS（arm64、
x86_64）、Windows（x86_64）與 Linux（x86_64、arm64）的 zip，以 minisign 簽章後發布 GitHub
Release。需要 `MINISIGN_SECRET_KEY` secret；對應的公鑰是 `src/updater.rs` 裡的 `PUBLIC_KEY`，
更換金鑰會讓所有已安裝的版本停在目前版本，無法再更新。

## 程式結構

- `src/main.rs` — App 狀態與行為：加入檔案、轉換、復原、更新、選單
- `src/view.rs` — 畫面：頂列、檔案列表、預覽、設定抽屜、彈出選單
- `src/files.rs` — 把拖入或選取的資料夾展開成要排入的檔案
- `src/queue.rs` — 檔案佇列與批次狀態（移植自 `queue.ts`）
- `src/diff.rs` — 預覽用的逐行與行內差異比對（移植自 `diff.ts`）
- `src/settings.rs` — 持久化設定，存成設定資料夾裡的 JSON 檔
- `src/i18n.rs`、`locales/` — 介面字串與錯誤碼翻譯（移植自 `i18n.ts`）
- `src/updater.rs` — 檢查 GitHub Releases、下載並驗證簽章、原地安裝
- `src/theme.rs` — 淺色與深色配色
- `build.rs` — 把圖示嵌入 Windows 執行檔

純邏輯模組是以測試先行的方式，從 Tauri 版的 vitest 測試移植過來的。

## 與 Tauri 版的差異

- 更新：release zip 會直接取代已安裝的 `.app` 或執行檔（需要該資料夾的寫入權限；否則會顯示
  錯誤，並提供 Release 頁面連結）。沒有安裝程式：Windows 與 Linux 是 zip 裡的單一執行檔。
- 打包：未簽名，所以 macOS Gatekeeper 與 Windows SmartScreen 會在首次開啟時警告。
- 檔案對話框沒有類型篩選（GPUI 的對話框不支援）。與 Tauri 版相同，拖入或選取的檔案不論副檔名
  都會排入佇列，不是文字檔的會顯示錯誤。
- 拖入或選取的資料夾會展開成其中支援的檔案，包含子資料夾（略過隱藏項目，每次最多 1000 個
  檔案）。Tauri 版會把資料夾本身排入佇列，結果轉換失敗。

## 授權

本程式原始碼以 [MIT](LICENSE) 授權釋出。

本程式使用了[繁化姬](https://docs.zhconvert.org/)的 API 服務，其使用須遵守繁化姬的
[服務條款](https://docs.zhconvert.org/license/)。
