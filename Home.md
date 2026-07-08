在 McBopomofoWeb 專案中，我們透過網頁前端技術，將原本用於 macOS、Linux 等平台的小麥注音輸入法，移植到更多平台上，包括可以直接在瀏覽器當中使用，Chrome OS 的系統輸入法，以及透過 PIME 架構移植到 Window 平台等。

這些移植工作包括：

- 原本在 macOS、Linux 上使用 C++ 開發的小麥注音選字引擎，我們翻譯成 TypeScript 語言
- 另外撰寫了與網頁平台的結接部分
- 與 Chrome OS 介接的相關部分
- 與 PIME 介接的部分

如果您想要開發新的輸入法，也可以參考這套輸入法的架構，就能夠一次支援 Windows 與 Chrome OS 平台。

## Chrome OS 相關

- [[在 Crostini 當中使用 Chrome OS 的輸入法]]
- [[Chrome OS 輸入法開發]]

## PIME 相關

- [[PIME 框架下的 Node.js 輸入法開發]]

## 過去的技術分享

- [如果在 2022 年你想用 Google Extension 開發輸入法](https://docs.google.com/presentation/d/1iXhRjecwkdnTq83SG0ayFetiRkH0mreWo4Zoho1AjZc/edit?usp=sharing) - 2022 年於 COSCUP 分享
  - [錄影](https://www.youtube.com/watch?v=tJLRhgsJWY8)
- [小麥注音的點字輸入與轉換](https://docs.google.com/presentation/d/1MCEYoj0ajubsPIMu_7nwkz1l92jF7kbS9oFnjVSRM90/edit?usp=sharing) - 2024 年於 COSCUP 分享
  - [錄影](https://www.youtube.com/watch?v=CFw8mtumP98)

## 注音 Layout

- [[蘇氏鍵盤]] 

