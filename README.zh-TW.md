# Lambda23 Aqua

[English](README.md) | [简体中文](README.zh.md) | 繁體中文 | [日本語](README.ja.md) | [Español](README.es.md)

我有點懷念老 Mac OS X 的樣子——Tiger 時代的 Aqua 介面，細條紋加水晶按鈕——所以把它在 Obsidian 裡重做了一遍。純 CSS，什麼都不打包：沒有素材、沒有字體、沒有圖片，全靠漸層和陰影，像 2005 年那樣。

![Aqua 明亮模式](screenshots/main.png)

這不是 Tahoe 或 Liquid Glass，也不是 Apple Notes 的黃——這是 2005 年的 Tiger，水晶時代。

做的時候我一直想著一件事：主題應該原生、優雅、基本無感，不擋路。你寫東西的時候如果注意到主題的存在，那它多半做錯了。所以外殼是明明白白的 Aqua，但筆記本身保持安靜——灰桌子上一張白紙、Lucida 風格的字體，沒有什麼跟你的文字搶注意力。

## 有什麼

- **細條紋視窗外殼**：標題列、工具列、標籤井、ribbon、狀態列、彈出視窗、命令面板
- **水晶按鈕**：光澤膠囊，主操作是藍色發光的預設按鈕；開關和滑桿是果凍質感
- **紅黃綠交通燈**：Mac 順序、懸停出符號，Obsidian 自己畫邊框的地方都有；macOS 原生邊框下就是系統真按鈕
- **藍色果凍捲軸**：細條紋軌道，帶箭頭按鈕
- **Finder 來源清單邊欄**：藍灰底、光澤藍選取條、檔案樹裡的 Aqua 資料夾圖示，標籤面板是乾淨的層級清單，巢狀標籤縮排加引導線，計數安靜地靠右對齊
- **膠囊搜尋框**和凹陷輸入井，老 Aqua 欄位的樣子
- **Graphite 外觀**：就是當年系統偏好設定裡 Blue / Graphite 那個選擇，選取態、捲軸、標籤全部跟著變灰，不只是換個強調色
- **深色模式**：經典 Aqua 沒有深色，這是我做的詮釋——石墨視窗，水晶控制項保持可讀，盡量像 Apple 當年會做的那個。我把頁面、側欄、邊框的層級拉得比較開，保證好讀；程式碼區塊是冷色凹井、引用是暖色紙面，一眼能分開；寬表格能橫向捲動時，邊緣會有陰影提示

不只是編輯器，每個表面都做了：標題、連結、標籤、任務、callout 全類型、引用、Finder 清單式斑馬表格、程式碼區塊與語法配色、安靜凹井裡的 Properties、Canvas、Bases、關係圖、設定、選單、通知，還有行動端——觸控尺寸的水晶控制項和來源清單抽屜。

![Aqua 深色模式](screenshots/aqua-desktop-dark-reading.png)

![Graphite，另一個外觀](screenshots/aqua-desktop-graphite-light.png)

![行動端，同樣的水晶](screenshots/aqua-mobile-light.png)

## 選項

裝 [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) 外掛可以調：

- **外觀**：Blue（預設）或 Graphite。Obsidian 自帶的強調色設定在這裡不生效，和當年的系統偏好設定一樣，只有這兩個選擇
- **文件頁面**：Sheet（預設，灰桌白紙，像 Tiger 的預覽）或 Flat（鋪滿）
- **細條紋強度**：正常（預設）、淡、關
- **字體**：Lucida Grande 風格（預設）或系統預設。Lucida Grande 隨 macOS 提供，Windows/Android 上自動回退系統字體，和截圖會略有不同
- **介面字號**：11–16px（預設 13）

不裝 Style Settings 也完整可用，預設值就是成品。

## 安裝

社群目錄已上架：**設定 → 外觀 → 主題 → 管理**，搜 **Lambda23 Aqua** 安裝啟用。條目頁：https://community.obsidian.md/themes/lambda23-aqua

也可以手動：把 `manifest.json` 和 `theme.css` 放進
`<你的庫>/.obsidian/themes/Lambda23 Aqua/`，再到**設定 → 外觀 → 主題**裡選 **Lambda23 Aqua**。

需要 Obsidian 1.9.0 或更高。桌面和行動端都可用。

## 已知限制

- 編輯態引用右緣是直角、閱讀態是圓角。Obsidian 編輯器逐行 DOM 沒有首末行標記，逐行圓角更難看，所以保持現狀。
- 水晶預設按鈕上的白字達不到 WCAG AA 對比度，這是忠於原作；其他地方我都保證了可讀。
- 交通燈只出現在 Obsidian 自己畫視窗邊框的地方；macOS 原生邊框下是系統真按鈕。

## 授權與聲明

GPL-3.0。Copyright (C) 2026 lambda23kimi。

Lambda23 Aqua 是獨立的致敬主題，靈感來自經典 Mac OS X Aqua 介面，不含任何 Apple 素材、字體或資源，所有效果都是 CSS 畫的。與 Apple Inc. 無隸屬或背書關係。Mac OS X 與 Aqua 是 Apple Inc. 的商標。
