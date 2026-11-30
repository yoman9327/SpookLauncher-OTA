# SpookLauncher-OTA

Zelig 車機桌面的自動更新來源。車機上的 Zelig 讀取這裡的 `update.json`，從 Releases 下載安裝檔，核對 SHA-256、套件名稱和簽章都相符後才安裝。

Update source for the Zelig launcher. The app reads `update.json` here, downloads the installer from Releases, and installs it only when the SHA-256, package name and signature all match.
