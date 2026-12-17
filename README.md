<p align="center"><img src="assets/icon.png" width="112" alt="Temple of Time icon"></p>

<h1 align="center">Temple of Time</h1>

<p align="center">
  <b>Four Zelda games in one app. Play them sharper, shuffle them together, or share them with friends.</b><br>
  Ocarina of Time, Majora's Mask, The Wind Waker and Twilight Princess, from your own copies.
</p>

<p align="center">
  <a href="https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-Setup.exe"><b>Download for Windows</b></a> ·
  <a href="https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-linux-x86_64.tar.gz"><b>Download for Linux</b></a> ·
  <a href="https://templeoftime.wolklaw.dev"><b>Website</b></a><br>
  Free · 64-bit Windows 10/11 or Linux · no game included
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#first-launch">First launch</a> ·
  <a href="#playing-with-friends">Playing with friends</a> ·
  <a href="#good-to-know">Good to know</a> ·
  <a href="#feedback">Feedback</a> ·
  <a href="#en-français">Français</a>
</p>

---

> **Early release.** This is 0.1.3, which fixes three things in Majora's Mask: shops stay sold out after you buy, Tatl's forced talks can wait for C-up, and Great Fairy rewards are never needed on new seeds unless stray fairies are shuffled. It has been played on Linux and tested under Wine, but not yet on many real Windows PCs, and online play hasn't yet been tried between two real homes. [Tell me](#feedback) if something breaks.

This repository holds the downloads and this guide. The source code is not public.

![The front screen, with the four ways to play](screenshots/home_temple.webp)

## What it does

- **Four ways to play:** play a game as it is, play with friends, randomize it alone, or randomize it with friends.
- **Modern extras:** widescreen, higher resolutions and quality-of-life changes for each game. One click on **Original** turns every extra off.
- **One seed for every game:** the items of all the games you pick go into one pool and get placed across all of them, with one set of rules making sure it can be finished. Any mix of the four, even just one.
- **With friends, each in your own game:** you play Ocarina of Time, a friend plays Majora's Mask. They open a chest, and your bow lands in your hands. Your PCs talk to each other directly: no account, no server in between.
- **Four looks:** Temple, Forest, Parchment and Spark. Pick one at setup and change it any time.

| Ocarina of Time | Majora's Mask |
|---|---|
| ![Ocarina of Time](screenshots/oot-field.webp) | ![Majora's Mask](screenshots/mm-town.webp) |

| The Wind Waker | Twilight Princess |
|---|---|
| ![The Wind Waker](screenshots/ww-sea.webp) | ![Twilight Princess](screenshots/tp-faron.webp) |

## Your own games

No game is included. Bring your own copy of each game you want to play (you only need the ones you want):

| Game | Version |
|---|---|
| Ocarina of Time | Nintendo 64, USA, version 1.0, or the USA GameCube disc it is on |
| Majora's Mask | Nintendo 64, USA |
| The Wind Waker | GameCube, USA |
| Twilight Princess | GameCube, USA |

Temple of Time reads your copies and never changes them.

## Install

### Windows

- **Installer:** download [`Temple-of-Time-Setup.exe`](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-Setup.exe) and run it. It offers to install for everyone or just for you, and adds a Start menu entry and an uninstaller.
- **Portable:** download [`Temple-of-Time-windows-portable.zip`](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-windows-portable.zip), right-click it, choose **Extract All**, and run `Temple of Time.exe` in the folder.

The installer, the uninstaller and the programs are signed. Windows shows the signer when it asks for permission. If SmartScreen still warns while the release is new, choose *More info → Run anyway*. If the Windows firewall asks, allow it: playing with friends needs it.

### Linux

Download [`Temple-of-Time-linux-x86_64.tar.gz`](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-linux-x86_64.tar.gz), then:

```sh
tar xf Temple-of-Time-linux-x86_64.tar.gz
cd Temple-of-Time-*-linux-x86_64
sh install.sh
```

That puts it in `~/.local/opt/temple-of-time`, adds it to the app menu and adds the command `temple-of-time`. No root needed. `sh install.sh --uninstall` removes it again.

It needs a 64-bit PC with glibc 2.31 or newer (Ubuntu 20.04, Debian 11, Fedora 32 and later) and an X11 or Wayland desktop. SDL3 is included. **gcc is optional:** with it installed, N64 games are turned into native code on your PC and run much faster.

Each release also has `SHA256SUMS` to check the downloads with.

## First launch

![Setup, step 1: how should it look?](screenshots/w1.webp)

1. Pick a look, the games you have, and where your copy of each one is.
2. Press **PLAY** once alone, to check the controller and the sound.
3. The first time with a Nintendo 64 game, Temple of Time turns your copy into native code in the background. That takes some minutes; you can play meanwhile. On Windows it first downloads a compiler (about 320 MB).

| Original | With extras |
|---|---|
| ![The Temple of Time in Original](screenshots/ba-temple-original.webp) | ![The same room with the extras](screenshots/ba-temple-extras.webp) |

## Playing with friends

![The window for making a seed](screenshots/seed_temple.webp)

1. One of you picks **With friends** or **Randomize with friends** and sends an invite, a line of text.
2. The others press **JOIN A FRIEND**, paste the invite and press **JOIN**.
3. If it shows **YOUR ANSWER**, press **COPY**, send that text back, and leave the window open until you're let in.
4. Pick yourself under **WHO ARE YOU?**, press **PLAY** and start a **NEW** file in the game.

The invite and the answer have your internet addresses in them. Send them privately. If the connection drops, keep playing: what you all found is passed on when you're back.

## Good to know

- **Escape** is the menu in the game: keys, hotkeys, and whether you're connected.
- Keyboard: arrows for the stick, X for A, Z for B, A or Space for Z, Q and W for L and R, Enter for START, I J K L for the C buttons. GameCube games also use C and V for X and Y. Controllers work too.
- Settings and saves are in `%APPDATA%\Temple of Time` on Windows, and `~/.local/share/temple-of-time` and `~/.config/temple-of-time` on Linux. They stay there if you uninstall.
- The interface is in English.
- Temple of Time is an unofficial fan project, not made, approved or supported by Nintendo. Nintendo owns its games and trademarks.

## Feedback

Something broken or odd? A screenshot and what you were doing is a big help: **hello@wolklaw.dev**

---

## En français

**Temple of Time** : quatre jeux Zelda dans une seule application. Ocarina of Time, Majora's Mask, The Wind Waker et Twilight Princess, à partir de vos propres copies : plus nets, mélangés ensemble, ou partagés entre amis.

- **Version 0.1.3** (la première version publique était la 0.1.0). Testée sur Linux et sous Wine, pas encore sur beaucoup de vrais PC Windows, et le jeu en ligne n'a pas encore été essayé entre deux vraies maisons.
- **Aucun jeu n'est inclus.** Il vous faut vos propres copies, versions américaines (voir le tableau plus haut).
- **Windows :** [l'installateur](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-Setup.exe) ou [la version portable](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-windows-portable.zip). Les fichiers sont signés.
- **Linux :** [l'archive](https://github.com/Wolklaw/templeoftime-releases/releases/latest/download/Temple-of-Time-linux-x86_64.tar.gz), puis `sh install.sh` dans le dossier extrait. gcc est facultatif, mais les jeux N64 vont beaucoup plus vite avec.
- L'interface est en anglais seulement. Le code source n'est pas public.
- Site : [templeoftime.wolklaw.dev/fr/](https://templeoftime.wolklaw.dev/fr/) · Contact : **hello@wolklaw.dev**

Projet de fan non officiel, sans lien avec Nintendo.
