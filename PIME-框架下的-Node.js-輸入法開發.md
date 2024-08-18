這篇文件說明如何在 PIME 框架下，使用 Node.js 開發輸入法。

## 安裝 PIME 以及開發環境

在使用 JavaScript/TypeScript 等語言開發 PIME 輸入法之前，您需要先安裝 PIME 以及開發環境。

- PIME：您可以在 PIME 的[下載區](https://github.com/EasyIME/PIME/releases)中，下載最新穩定版本的 PIME。在安裝時，由於 node.js 是可以選的，所以請記得勾選。
- 開發環境：您可以使用各種偏好的編輯器，編輯 JavaScript/TypeScript 等程式碼。可以使用 Visual Studio Code、Atom、Sublime Text 等…。

## PIME 與其他輸入法框架的差異

絕大多數的輸入法框架與輸入法模組的關係，是屬於 plugin 架構：輸入法框架與輸入法是用同一種程式語言寫成的，在執行輸入法框架的時候，會載入輸入法模組，在收到鍵盤事件的時候，將鍵盤事件轉發到輸入法模組上，然後，輸入法引擎會提供一些基本 UI 的 API，包括輸入緩衝區、選字窗等，而輸入法模組可以透過這些 API 操作 UI。

但 PIME 則採用了 client/server 架構，每一個輸入法模組可以想成是一個 server，當 PIME 收到了用戶的鍵盤事件之後，
