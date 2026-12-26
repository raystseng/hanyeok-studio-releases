# 韓譯札記（HanYeok Studio）桌面版發布區

本儲存庫僅提供 **韓譯札記（HanYeok Studio）** 的官方封裝安裝檔與自動更新資訊（`latest.yml` / `latest-mac.yml`），**不包含應用程式原始碼或任何個人資料**。

## 該下載哪個檔案？

請前往 **[Releases 頁面](https://github.com/raystseng/hanyeok-studio-releases/releases/latest)** 下載對應系統的安裝檔：

- **macOS (Apple Silicon M1–M4)**：下載 `HanYeok-Studio-*-mac-arm64.dmg`
- **macOS (Intel 舊款晶片)**：下載 `HanYeok-Studio-*-mac-x64.dmg`
- **Windows (x64)**：下載 `HanYeok-Studio-*-win-x64.exe`

> 不確定自己的 Mac 是哪一種晶片？點左上角  →「關於這台 Mac」，看到 **Apple M1/M2/M3/M4** 就下載 `arm64`，看到 **Intel** 就下載 `x64`。
>
> 其餘檔案（`.zip`、`.blockmap`、`latest-mac.yml`、`latest.yml`）是供應用程式自動更新與差量下載使用，一般使用者**不需要**手動下載；`Source code` 為 GitHub 自動附加，裡面只有這份說明文件，不含應用程式原始碼。

## 首次開啟說明（未簽章應用程式）

### macOS
若打開時出現 **「韓譯札記.app」已損毀，無法打開** 的提示，這並非檔案損毀，而是 macOS 對瀏覽器下載且未經過 Apple 付費公證 App 的安全攔截。請依以下步驟操作一次即可：

1. 將 **`韓譯札記.app`** 拖進「**應用程式（Applications）**」資料夾。
2. 打開「終端機（Terminal）」，貼上以下指令並按 Enter：
   ```bash
   xattr -cr /Applications/韓譯札記.app
   ```
3. 完成後即可直接雙擊開啟（之後不會再跳出警告）。

### Windows
若出現 Microsoft Defender SmartScreen 提示，請點選「**其他資訊 → 仍要執行**」。

## 自動更新

安裝完成後，應用程式會在背景自動偵測本發布區的新版本並提示更新。
