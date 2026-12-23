<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=180&section=header&text=OneToolKit&fontSize=40&fontColor=ffffff&fontAlignY=36&desc=573%20strumenti%20per%20i%20file%20in%20una%20sola%20app.%20Nessun%20upload&descSize=18&descAlignY=58" alt="OneToolKit" width="100%" />
</p>

<p align="center"><a href="README.md">🇬🇧 English</a> · <b>🇮🇹 Italiano</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/codice-privato-555555?style=for-the-badge&logo=github" alt="Codice privato" />
  <img src="https://img.shields.io/badge/vetrina-progetto-36BCF7?style=for-the-badge" alt="Vetrina del progetto" />
</p>

> [!NOTE]
> Questo repository è una **vetrina del progetto**: il codice sorgente è privato. L'app si può [scaricare qui](https://github.com/Salvo1583/OneToolKit/releases/latest).

## 🧭 Panoramica

**OneToolKit** è il coltellino svizzero per i file: PDF, immagini, video, audio, documenti e dati in un'unica app, al posto di dieci siti che ti chiedono di caricare i tuoi file.

**Tutto gira sul tuo dispositivo.** I file non vengono mai inviati a un server e, dopo il primo utilizzo, la maggior parte degli strumenti funziona anche offline.

## ✨ Funzionalità principali

- 🧰 **573 strumenti in 27 categorie**: PDF, conversioni, immagini, video, audio, testo e dati, archivi, eBook, sottotitoli, sicurezza, mappe, calendario, finanza e altro
- 🔒 **Privato per scelta**: l'elaborazione avviene in locale con WebAssembly e Web Worker
- 🧾 **Documenti aziendali**: preventivi, ordini, note di credito e DDT in PDF, con diciture italiane
- 🔁 **Workflow**: più passaggi in sequenza, come ridimensiona, filigrana e comprimi, su molti file insieme
- 🇮🇹 Interfaccia in **italiano e inglese**
- 🔄 **Aggiornamenti automatici** nelle app installate

## 📦 Download

| Windows | macOS | Linux | Android |
|:-:|:-:|:-:|:-:|
| `.exe` · `.msi` | `.dmg` | `.AppImage` · `.deb` · `.rpm` | `.apk` |

👉 **[Scarica l'ultima versione](https://github.com/Salvo1583/OneToolKit/releases/latest)**

## 🏗️ Come funziona

```mermaid
flowchart LR
    F[Il tuo file] --> T[Strumento<br/>caricato su richiesta]
    subgraph D[Il tuo dispositivo]
        T --> E[Motori locali<br/>PDF · ffmpeg · OCR · Office]
        E --> O[Risultato]
    end
```

Un solo codice, distribuito su desktop con Tauri e su mobile con Capacitor. Ogni strumento è un modulo separato che si carica solo quando lo apri, quindi averne centinaia non rallenta l'avvio.

## 🧰 Tecnologie

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat&logo=webassembly&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-24C8D8?style=flat&logo=tauri&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat&logo=capacitor&logoColor=white)
![ffmpeg.wasm](https://img.shields.io/badge/ffmpeg.wasm-007808?style=flat&logo=ffmpeg&logoColor=white)

## 🙏 Crediti

OneToolKit è partito da [OpenFile](https://github.com/aniruddhaadak80/OpenFile) di Aniruddha Adak (licenza MIT) ed è oggi sviluppato in modo indipendente: localizzazione italiana, app native, aggiornamenti automatici, nuovi strumenti e identità propria.

## 📬 Contatti

Realizzato da **Salvatore Cutaia**, ingegnere informatico specializzato in agenti AI e automazioni.

[![GitHub](https://img.shields.io/badge/GitHub-Salvo1583-181717?style=flat&logo=github)](https://github.com/Salvo1583)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Salvatore_Cutaia-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/salvatore-cutaia-6047b0155/)
[![Website](https://img.shields.io/badge/Website-neuralform.it-111111?style=flat&logo=googlechrome&logoColor=white)](https://neuralform.it/)
