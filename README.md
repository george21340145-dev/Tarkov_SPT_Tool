# Tarkov SPT 一鍵伺服器設定工具

**繁體中文** ｜ [English](README_en.md)

給《逃離塔科夫》單機版（SPT，SPT-AKI）玩家使用的一鍵伺服器設定與連線管理工具。
用簡單的圖形介面，幫你快速完成伺服器啟動、連線設定、模組管理與多人連機，免去手動改設定檔的麻煩。

![儀表板](images/dashboard.png)

---

## 下載

先確認你玩的 SPT 版本，再下載對應的工具：

| 你的 SPT 版本 | 請用的工具版本 | 狀態 |
|---|---|---|
| SPT 5.0.x | **v3.x**（例如 `Tarkov_SPT_Tool_v3.0.0.exe`） | 持續更新 |
| SPT 4.1.x | **v2.x**（例如 `Tarkov_SPT_Tool_v2.0.26.exe`） | 只修錯，不再加新功能 |
| SPT 4.0.13 | **v1.0.137** | 最後一版，不再更新 |

三個版本都在本頁右側的 **[Releases](../../releases)** 頁面。

> **Releases 頁面標著「Latest」的是 v1.0.137，這是刻意的。**
> 這樣還在玩 SPT 4.0.13 的人，工具的「檢查更新」不會叫你升到不支援 4.0 的新版。
> **玩 SPT 5.0 或 4.1 的人請不要只點 Latest**，到 Releases 清單裡找版本：5.0 找 `v3.` 開頭，4.1 找 `v2.` 開頭。
> 裝好之後，「檢查更新」只會提示同一系列的新版（v2.x 只提示 v2.x，v3.x 只提示 v3.x）。

不確定自己是哪一版，看遊戲資料夾裡有什麼（SPT 啟動器上也看得到版本號）：

- 沒有 `SPT_Runtime` 資料夾：4.0
- 有 `SPT_Runtime`，沒有 `GameAssembly.dll`：4.1
- 有 `SPT_Runtime`，也有 `GameAssembly.dll`：5.0

如果留著不只一版的遊戲：每個系列的工具請放在**不同的資料夾**，v1.0.137 和 v2.x 也不要同時開著。
v1.x 和 v2.x 的設定與備份都存在 exe 旁邊的 `ToolData` 資料夾，放在一起會共用、互相干擾（v3.x 用自己的 `ToolData5`）。

下載後直接雙擊執行即可，**免安裝**。

---

## 防毒軟體可能誤判（重要）

本工具是用 Python 打包成單一執行檔，這種格式**常被 Windows Defender 或防毒軟體誤判為病毒**。
這是「誤判（false positive）」，並非真的有毒。若被攔截，可這樣處理：

1. 開啟「Windows 安全性」→「病毒與威脅防護」。
2. 在「防護歷程記錄」找到被攔截的項目，選擇「允許」。
3. 或將下載的 exe 所在資料夾加入「排除項目」。

如果不放心，可自行用線上掃描服務（例如 VirusTotal）檢查後再執行。

---

## 畫面預覽

**連線設定**：選單機／當主機／加入朋友，一鍵填入 IP、開放防火牆。

![連線設定](images/network.png)

**MOD 庫**：掃描整合包內的模組，一鍵安裝、可完整還原。

![MOD 庫](images/library.png)

---

## 圖文教學（PDF）

下載前可先看教學（點語言即可在 GitHub 直接預覽；工具內「說明」分頁也能開啟）：

- **新手上手教學**：
  [繁體中文](guides/Tarkov_SPT_Tool_新手上手教學_zh-TW.pdf) ｜
  [English](guides/Tarkov_SPT_Tool_新手上手教學_en.pdf) ｜
  [日本語](guides/Tarkov_SPT_Tool_新手上手教學_ja.pdf) ｜
  [한국어](guides/Tarkov_SPT_Tool_新手上手教學_ko.pdf) ｜
  [Русский](guides/Tarkov_SPT_Tool_新手上手教學_ru.pdf) ｜
  [Українська](guides/Tarkov_SPT_Tool_新手上手教學_uk.pdf) ｜
  [简体中文](guides/Tarkov_SPT_Tool_新手上手教學_zh-CN.pdf)
- **完整使用說明書**：
  [繁體中文](guides/Tarkov_SPT_Tool_使用說明書_zh-TW.pdf) ｜
  [English](guides/Tarkov_SPT_Tool_使用說明書_en.pdf)

---

## 主要功能

- 一鍵啟動 / 關閉 SPT 伺服器
- 連線設定：單機、當主機、加入別人主機，自動處理 IP 綁定
- 內建 Radmin VPN 引導，方便和朋友連機
- 模組（Mod）安裝與管理
- 儀表板總覽與快速連結
- 戰局回放（Raid Review）
- 無頭客戶端（Headless）管理

---

## 系統需求

- Windows 10 / 11
- 已安裝好的 SPT（SPT-AKI）

---

## 贊助支持

這是免費的個人作品。如果它對你有幫助，歡迎請我喝杯咖啡，讓我有動力繼續維護與更新，感謝你的支持。

[![在 Ko-fi 上支持我](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/george213401)

或直接前往：<https://ko-fi.com/george213401>

---

## 免責聲明

- 本工具僅供《逃離塔科夫》**單機模組 SPT** 使用，與官方遊戲 Escape from Tarkov（BSG）**無任何關聯**，也不涉及官方線上伺服器。
- 本工具不包含遊戲本體，請自行依 SPT 官方說明安裝遊戲與模組。
- 使用本工具所造成的任何結果，請自行評估與承擔。
