<img width="1970" height="1428" alt="image" src="https://github.com/user-attachments/assets/b15ae007-494d-4f93-b417-b9ddf8b16dd4" />

這篇文件快速介紹如何在 Claude 中加上注音轉換成台灣點字的能力，透過 AI 輕鬆地將各種文件轉換出台灣點字，製作點字文件。

台灣點字其實就是用點字符號表現的注音符號，要產生台灣點字文件，其實就是先把國字轉換成注音，再把國字轉換成點字。

說起來雖然簡單，但國字轉注音最大的挑戰就是破音字，如果只是用簡單的字典標示字詞的讀音，那麼很容易就會把音標錯，但這幾年的大語言模型的發展中，卻讓國字轉換注音的能力有著明顯提升，那麼，我們就只需要讓 AI 再學會點字轉換邏輯，就可以得到不錯的國字轉點字的成果。[MCP](https://zh.wikipedia.org/wiki/%E6%A8%A1%E5%9E%8B%E4%B8%8A%E4%B8%8B%E6%96%87%E5%8D%8F%E8%AE%AE) 就是讓 AI 語言模型擴展能力的技術。

## 小麥注音 MCP

小麥注音是一套注音輸入法，但是在完整的輸入法功能之外，也是一套可以拆出來獨立運作的注音語言引擎，最近也加上了 MCP 的前端。如果在 macOS 上，安裝了 [git](https://git-scm.com/) 與 [node](https://nodejs.org/) 之後，可以使用以下命令，編譯小麥注音的 MCP server：

``` sh
git clone https://github.com/openvanilla/McBopomofoWeb.git
cd McBopomofoWeb
npm install
npm run build:mcp
```

<img width="720" height="563" alt="image" src="https://github.com/user-attachments/assets/8716c320-b635-49b6-836d-d04f1537b4fb" />


編譯出來的檔案會放在 output/mcp/index.js 下。

## Claude Desktop

在 Claude Desktop 中，先進入設定畫面，選擇 Developer，可以看到 Locsl MCP Servers 畫面。

<img width="720" height="602" alt="image" src="https://github.com/user-attachments/assets/c61a75a5-b47c-4def-a3d6-dd9a008d9e72" />


Press enter or click to view image in full size

按下上面的 “Edit Config” 按鈕，Claude Desktop 就會打開一個設定檔，我們在設定檔當中增加以下內容。

```json
{
  "mcpServers": {
    "mcbopomofo": {
      "command": "node",
      "args": ["/Users/zonble/Work/McBopomofoWeb/output/mcp/index.js"]
    }
  }
}
```

這邊 `/Users/zonble/Work/McBopomofoWeb/` 是在我的電腦上的小麥注音專案的位置，每一台電腦上都不一樣，請小心設定。回到 Claude Desktop 的至主要對話功能後，你可以問 AI 現在有哪些 MCP 可以用。

<img width="720" height="627" alt="image" src="https://github.com/user-attachments/assets/a4a3ae75-e04c-4617-9cf3-c3dff0173e37" />


如果成功載入，就會出現 McBopomofo （小麥注音）的 MCP 功能。

## 點字轉換功能

小麥注音提供「國字轉點字」跟「注音轉點字」。由於小麥自己有一套輸入法詞庫，所以用這套詞庫，本身就可以一次做完國字轉注音轉點字的完整流程，但缺點就像前面說的—破音字處理的並不好。所以在跟 AI 對話的時候，可以這樣下 prompt：

「請使用 AI 本身的能力，將句子轉換成注音後，再呼叫 MCP 轉換成點字」

畫面如下：

<img width="720" height="541" alt="image" src="https://github.com/user-attachments/assets/b52e359b-c4b5-4e2c-99d3-477806430706" />


## Gemini CLI

在 macOS 上要讓 Gemini CLI 支援 MCP，可以編輯 .gemini 目錄下的 settings.json 檔案，加上跟上面一樣的 MCP server 設定。

然後用 `/mcp list`，看看是不是已經成功載入 MCP。

<img width="720" height="334" alt="image" src="https://github.com/user-attachments/assets/684c1ade-1940-4a36-b944-be954f7b129f" />


之後就可以在 Gemini CLI 中轉換點字了。