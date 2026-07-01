# Tarkov SPT 一鍵伺服器設定工具

**繁體中文** ｜ [English](README_en.md)

給《逃離塔科夫》單機版（SPT，SPT-AKI）玩家使用的一鍵伺服器設定與連線管理工具。
用簡單的圖形介面，幫你快速完成伺服器啟動、連線設定、模組管理與多人連機，免去手動改設定檔的麻煩。

![儀表板](images/dashboard.png)

---

## 下載

到本頁右側的 **[Releases](../../releases)** 頁面，下載最新版的 `Tarkov_SPT_Tool_v*.exe`。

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
