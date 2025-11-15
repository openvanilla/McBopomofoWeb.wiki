在 Chrome OS 上有一套虛擬的 Linux 環境，叫做 [Crostini](https://chromeos.dev/en/linux)，可以讓用戶在 Chromebook 或是安裝了 Chrome OS Flex 的 PC 上也可以安裝、運行各種 Linux 的應用程式，像是 LibreOffice、GIMP 等等，也可以跑 Android Studio、 Visual Studio Code 等開發工具進行軟體開發工作。可以參見官方的說明：[啟用 Chrome OS 上的 Linux](https://support.google.com/chromebook/answer/9145439?hl=zh-Hant)。

中文用戶大概都離不開輸入中文的需求，在網路上，很容易可以查到，只要裝了像是 fcitx 這類的 Linux 輸入法，就可以在 Crostini 中輸入中文。

## cros_im

不過，Chrome OS 官方過去一陣子也開發了 [cros_im](https://chromium.googlesource.com/chromiumos/platform2/+/HEAD/vm_tools/cros_im/README.md)，用途是在 Crostini 應用程式中，也可以直接使用 Chrome OS 本身的系統輸入法。之前沒有特定留意相關消息，在 Chrome OS 120 版本後，應該都可以使用，而且使用體驗也比 Linux 的輸入法來得好—像 Fcitx 等輸入法，可能會有 Crostini 下 UI 無法正確出現的問題。

根據 cros_im 本身的說明，在建立好了 Crostini 環境後，首先透過 chrome://flags 連結，打開 Chrome OS 的進階設定，把像是 #crostini-ime-support 、#crostini-qt-ime-support 這些選項都打開，或是指定一些環境變數，包括

```bash
GTK_IM_MODULE=cros
QT_IM_MODULE=cros
```

用滑鼠把輸入法切換成中文，應該就可以打出中文了。如果想要使用 Ctrl + Space 等快速鍵，在 Crostini 中的 Linux 應用程式中切換中英輸入法，則請在終端機底下，輸入以下命令：

```bash
setup_conf() {
  mkdir -p "$1"
  echo -e '[Service]\nEnvironment="SOMMELIER_ACCELERATORS=Super_L,<Alt>bracketleft,<Alt>bracketright,<Control>space,<Control><Shift>space"' > "$1"/override.conf
}
setup_conf ~/.config/systemd/user/sommelier@.service.d
setup_conf ~/.config/systemd/user/sommelier-x@.service.d
# This will likely kill all running GUI apps
systemctl --user daemon-reload
systemctl --user restart sommelier{,-x}@{0,1}.service
```

## 支援的應用程式

cros_im 主要可以用在 GTK 開發的程式，像是 Gnome 自己的文書編輯、小記事本等軟體。另外，像是 VIM 與 LibreOffice，因為也有 GTK 的前端，也可以使用。 

請用以下命令安裝 VIM 與 LibreOffice

```sh
sudo apt install vim-gtk3
sudo apt install libreoffice-gtk3
```

cros_im 也可以用在 Visual Studio 上，但 Linux 版本的 Visual Studio 在 Crostini 中的表現實在差強人意，建議可以改用 PWA 版本的 Visual Studio Code，搭原本就在 Chrome OS 中的輸入法。

## Emacs

要在 Crostini 下的 Emacs，使用 Chrome OS 本身的輸入法，請在 Emacs 的設定檔中加上這幾行

``` lisp
(setq x-gtk-use-native-input t)
(global-unset-key (kbd "C-SPC"))
```

<img width="783" height="358" alt="image" src="https://github.com/user-attachments/assets/8a51f31f-2a3e-4dc7-9228-7f26a575b475" />
