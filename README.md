<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=OneToolKit&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=573%20file%20tools%20in%20one%20app.%20Nothing%20gets%20uploaded&descSize=18&descAlignY=58" alt="OneToolKit" width="100%" />
</p>

<p align="center"><b>🇬🇧 English</b> · <a href="README.it.md">🇮🇹 Italiano</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/source-private-555555?style=for-the-badge&logo=github" alt="Source private" />
  <img src="https://img.shields.io/badge/project-showcase-36BCF7?style=for-the-badge" alt="Project showcase" />
</p>

> [!NOTE]
> This repository is a **project showcase**: the source code is private. The app can be [downloaded here](https://github.com/Salvo1583/OneToolKit/releases/latest).

## 🧭 Overview

**OneToolKit** is a Swiss Army knife for files: PDFs, images, video, audio, documents and data in a single app, instead of ten websites that ask you to upload your files.

**Everything runs on your device.** Files are never sent to a server, and after the first use most tools work offline too.

## ✨ Key features

- 🧰 **573 tools in 27 categories**: PDF, conversions, images, video, audio, text and data, archives, eBooks, subtitles, security, maps, calendar, finance and more
- 🔒 **Private by design**: processing happens locally with WebAssembly and Web Workers
- 🧾 **Business documents**: quotes, orders, credit notes and delivery notes as PDFs, with Italian wording
- 🔁 **Workflows**: chain several steps, such as resize, watermark and compress, and run them on many files
- 🇮🇹 **Italian and English** interface
- 🔄 **Automatic updates** in the installed apps

## 📦 Download

| Windows | macOS | Linux | Android |
|:-:|:-:|:-:|:-:|
| `.exe` · `.msi` | `.dmg` | `.AppImage` · `.deb` · `.rpm` | `.apk` |

👉 **[Get the latest version](https://github.com/Salvo1583/OneToolKit/releases/latest)**

## 🏗️ How it works

```mermaid
flowchart LR
    F[Your file] --> T[Tool<br/>loaded on demand]
    subgraph D[Your device]
        T --> E[Local engines<br/>PDF · ffmpeg · OCR · Office]
        E --> O[Result]
    end
```

One codebase, packaged for desktop with Tauri and for mobile with Capacitor. Each tool is a separate module loaded only when opened, so hundreds of tools do not slow down startup.

## 🧰 Tech stack

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat&logo=webassembly&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat&logo=tauri&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white)
![ffmpeg.wasm](https://img.shields.io/badge/ffmpeg.wasm-007808?style=flat&logo=ffmpeg&logoColor=white)

## 🙏 Credits

OneToolKit started from [OpenFile](https://github.com/aniruddhaadak80/OpenFile) by Aniruddha Adak (MIT license) and is now developed independently: Italian localization, native apps, automatic updates, new tools and its own branding.

## 📬 Contact

Built by **Salvatore Cutaia**, Computer Engineer specialized in AI agents & automations.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
