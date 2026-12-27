<p align="center">
  <img src="images/banner-en.jpg" alt="MeoWGuard by Tech MeoW: install games on the Switch over the cable, in Portuguese. Works with Windows, Mac and Linux" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/MeoWDev-MOD/MeoWGuard?label=version&color=7c3aed"></a>
  <img alt="N-Switch, homebrew" src="https://img.shields.io/badge/N--Switch-homebrew-e11d48">
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/MeoWDev-MOD/MeoWGuard/total?label=downloads&color=5a3cf0"></a>
  <a href="../../graphs/contributors"><img alt="Contributors" src="https://img.shields.io/github/contributors/MeoWDev-MOD/MeoWGuard?label=contributors&color=a78bfa"></a>
  <a href="../../issues"><img alt="Issues" src="https://img.shields.io/github/issues/MeoWDev-MOD/MeoWGuard?label=issues&color=c026d3"></a>
  <a href="LICENSE"><img alt="License GPLv3" src="https://img.shields.io/badge/license-GPLv3-2563eb"></a>
</p>

<p align="center">
  <a href="https://github.com/MeoWDev-MOD/MeoWGuard/releases/latest/download/MeoWGuard.zip"><b>⬇️ Download MeoWGuard</b></a> ·
  <a href="#-how-to-install">How to install</a> ·
  <a href="https://techmeow.app/MeoWGuard/en/">Install through the browser</a> ·
  <a href="https://github.com/MeoWDev-MOD/MeoWGuard/releases/latest/download/MeoWGuard-codigo-fonte.zip">Source code</a> ·
  <a href="README.md">Português</a>
</p>

**MeoWGuard** is a **free** homebrew app for the N-Switch. Its screens are in **Portuguese**. In one simple screen it does what used to take several programs: transfer files over the USB cable, install **NSP, NSZ, XCI, XCZ and MSP** games, back up the game card, keep your saves, send photos and videos to the computer and free up space.

Developed by **MeoWDev MOD** · [techmeow.app](https://techmeow.app/) · Instagram [@tech_meow.oficial](https://www.instagram.com/tech_meow.oficial)

## ✨ New in 2.2.0

| What's new | What it means for you |
|---|---|
| 📦 **Files of 4 GB or more over the cable** | The copy used to stop at 4 GB. Now the whole file goes through. |
| ⚡ **Installs while it arrives** | NSP, NSZ, XCI and XCZ install during the transfer, with no temporary copy on the SD card. A 26 GB game only needs the space of the installed game. |

## 🎮 What it does

| Card on the screen | What it does |
|---|---|
| 🔌 **Conectar ao PC** (connect to PC) | The console shows up on the computer with numbered folders: SD card, install games, my games, photos and videos. |
| ⬇️ **Instalar jogos** (install games) | Drag NSP, NSZ, XCI, XCZ or MSP files into the folder and the console installs them. |
| 💾 **Copiar meu cartucho** (back up my game card) | Backup copy of the game card you bought (XCI). |
| 🕹️ **Meus jogos** (my games) | See, copy to the computer (NSP or NSZ) or delete installed games. |
| 🗂️ **Meus saves** (my saves) | Back up and restore your progress. |
| 🖼️ **Fotos e vídeos** (photos and videos) | View them on the console or send them to the computer. |
| 🧹 **Liberar espaço** (free up space) | Games from largest to smallest, so you can decide what to delete. |
| 📁 **Arquivos do cartão** (SD card files) | Browse, copy and organize the SD card. |

In **Ajustes** (settings) you can turn on **background receiving**: the console receives games over the cable even with MeoWGuard closed, and installs them when you open the app.

<p align="center">
  <img src="images/tela-instalando.webp" alt="MeoWGuard install screen: purple book, progress bar and the list of files arriving, queued and done" width="85%">
</p>

## 📦 How to install

1. Download **[MeoWGuard.zip](https://github.com/MeoWDev-MOD/MeoWGuard/releases/latest/download/MeoWGuard.zip)**.
2. Extract it and copy the `switch` folder to the root of the SD card. If the computer asks, merge it with the existing folder.
3. On the console, open the homebrew menu and choose **MeoWGuard**.

> **Tip:** open the homebrew menu by holding **R** while starting a game, not from the Album. From the Album the app has little memory to install NSZ and XCZ.

## 💻 Install games from the computer

- **Windows and Linux:** in MeoWGuard, open **Instalar jogos**, plug in the USB cable and drag the files into the "Instalar jogos" folder that shows up on the computer.
- **Mac:** use the free app [OpenMTP](https://openmtp.ganeshrvel.com) or the [install through the browser](https://techmeow.app/MeoWGuard/en/) page.

**Speed:** the SD card matters most. A well-known brand card marked **U3** and **A1** or **A2** writes much faster than a basic one.

## 🌐 Install through the browser

The page [techmeow.app/MeoWGuard/en](https://techmeow.app/MeoWGuard/en/) sends games over the cable straight from the browser (Google Chrome, Microsoft Edge or Opera). Its code is also in this repository. Also in [Español](https://techmeow.app/MeoWGuard/es/) and [Русский](https://techmeow.app/MeoWGuard/ru/).

1. On the console: open MeoWGuard → **Instalar jogos** → **Mac** → **Pelo navegador Chrome**.
2. On the computer: open the page, click **Connect to the Switch** and choose the Switch in the list.
3. Choose the files and click **Send to the Switch**. The console installs them one by one.

Safari and Firefox do not have WebUSB.

## 🐞 Something went wrong?

Open an [issue](../../issues) with the console firmware, the MeoWGuard version, the file type and what happened.

## ⚖️ Legal notice

Only for games you bought. Making a backup copy of what is yours is allowed (Brazilian Law 9.609/1998, art. 6, I). Selling or passing copies on is piracy and a crime. MeoWGuard is not affiliated with the console maker.

## 📜 Credits and license

- Built on [sphaira](https://github.com/ITotalJustice/sphaira), by ITotalJustice and contributors, under the **GPLv3** license (`LICENSE` file). Installing while the file arrives uses sphaira's own fix (PR #461).
- The other libraries it uses, such as libhaze (the connection to the computer), are in the source code, each under its own license.
- **Source code:** every version includes the file `MeoWGuard-codigo-fonte.zip` on the [downloads page](../../releases).
- The GPLv3 covers the code and gives no right to the Tech MeoW and MeoWGuard names and logos.
- The install-through-the-browser page is based on sphaira's WebUSB tool (same license) and uses the Inter font, by The Inter Project Authors, under the SIL Open Font License 1.1 (`fonts/OFL.txt`).

Developed by MeoWDev MOD.
