## 開發環境建制

小麥注音輸入法的 Chrome OS 版本是一套 Chrome OS 的系統輸入法，而不是一套在瀏覽器裡頭運作的延伸套件。因此，直接在一台 Chrome Book 或是裝有 Chrome OS Flex 的個人電腦上開發，還是比較方便。而由於我們使用 TypeScript 開發，所以，您需要在您的 Chrome OS 設備上，安裝 node.js 與 npm 等工具。

- 您首先需要啟用 Chrome OS 中的 Linux 虛擬環境（Crostini），請參考 Google 官方的文件 [在 Chromebook 上設定 Linux](https://support.google.com/chromebook/answer/9145439)
- 我們目前使用 node 18.5 開發，建議使用 [nvm](https://github.com/nvm-sh/nvm) 安裝。您可以在 Linux 的命令行中輸入
  - `curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash`
  - `nvm insyall 18.5`

接著，繼續在 Linux 命令行中，使用 git 將本專案的程式碼 clone 下來。