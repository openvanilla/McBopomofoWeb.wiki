這篇文件說明如何在 PIME 框架下，使用 Node.js 開發輸入法。

## 安裝 PIME 以及開發環境

在使用 JavaScript/TypeScript 等語言開發 PIME 輸入法之前，您需要先安裝 PIME 以及開發環境。

- PIME：您可以在 PIME 的[下載區](https://github.com/EasyIME/PIME/releases)中，下載最新穩定版本的 PIME。在安裝時，由於 node.js 是可以選的，所以請記得勾選。
- 開發環境：您可以使用各種偏好的編輯器，編輯 JavaScript/TypeScript 等程式碼。可以使用 Visual Studio Code、Atom、Sublime Text 等…。

## 編譯與執行

- 一樣是先 `npm install`，安裝相關的相依套件
- 然後執行 `npm run build:pime`，會在 output/pime 目錄下，產生 PIME 所需要的輸入法模組檔案
- 將 output/pime 目錄下的檔案，複製到 PIME 的輸入法模組目錄下（通常是 `C:\Program Files (x86)\PIME\node\input_methods\`），這個步驟可以用 `build_pime.bat` 簡化
- 如果是第一次使用，執行一次 `run_register_ime.bat`，將輸入法模組註冊到 Windows 系統當中
- 然後重新啟動 PIME server
- 第一次執行小麥輸入法，會稍微卡頓一下，主要是啟動 Node.js 的執行環境需要一些時間

## PIME 與其他輸入法框架的差異

絕大多數的輸入法框架與輸入法模組的關係，是屬於 plugin 架構：輸入法框架與輸入法是用同一種程式語言寫成的，在執行輸入法框架的時候，會載入輸入法模組，在收到鍵盤事件的時候，將鍵盤事件轉發到輸入法模組上，然後，輸入法引擎會提供一些基本 UI 的 API，包括輸入緩衝區、選字窗等，而輸入法模組可以透過這些 API 操作 UI。

但 PIME 則採用了 client/server 架構，每一個輸入法模組可以想成是一個 server，當 PIME 收到了用戶的鍵盤事件之後，再用 JSON 格式
回應 PIME server。換句話說，在其他的輸入法框架當中，輸入法可以在收到鍵盤事件時，可以多次呼叫 UI API，來更新 UI；但在 PIME 當中，輸入法模組只能在收到鍵盤事件時，只能夠回應一次。

小麥輸入採用狀態機設計。大致上會有空白狀態、輸入中狀態等。當用戶打了一定的數量的字之後，會先產生一個「送字中」（committing）狀態，送到輸入法框架上，然後自己再進入到空白狀態。但是在 PIME 上面就不能這麼做，如果只送出最後的空白狀態，那就會覆蓋前一個「送字中」，導致字送不出去。因次，在提供給 PIME 的前端，就需要額外保存應該要送出的字，合併在最後的回應中。

## PIME 協定與生命週期

```mermaid
sequenceDiagram
    PIME->>+Module: init: 初始化輸入法
    Module-->>+PIME: 回應
    PIME->>+Module: onActivate 切到當前輸入法
    Module-->>+PIME: 回應
    PIME->>+PIME: 用戶按下按鍵
    PIME->>+Module: filterKeyDown PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: filterKeyDown PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+PIME: 用戶按下按鍵
    PIME->>+Module: filterKeyDown PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: onKeyDown PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+PIME: 用戶放開按鍵
    PIME->>+Module: filterKeyUp PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: onKeyUp PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+Module: onDeactivate 切到其他輸入法
    Module-->>+PIME: 回應
    PIME->>+Module: close: 初始化輸入法
    Module-->>+PIME: 回應
sequenceDiagram
    PIME->>+Module: init: 初始化輸入法
    Module-->>+PIME: 回應
    PIME->>+Module: onActivate 切到當前輸入法
    Module-->>+PIME: 回應
    PIME->>+PIME: 用戶按下按鍵
    PIME->>+Module: filterKeyDown PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: filterKeyDown PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+PIME: 用戶按下按鍵
    PIME->>+Module: filterKeyDown PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: onKeyDown PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+PIME: 用戶放開按鍵
    PIME->>+Module: filterKeyUp PIME 詢問輸入法是否該處理這個按鍵
    Module-->>+PIME: 回應
    PIME->>+Module: onKeyUp PIME 要求輸入法處理這個按鍵
    Module-->>+PIME: 回應

    PIME->>+Module: onDeactivate 切到其他輸入法
    Module-->>+PIME: 回應
    PIME->>+Module: close: 初始化輸入法
    Module-->>+PIME: 回應

```
