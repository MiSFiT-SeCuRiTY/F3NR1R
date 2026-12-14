<div align="center">

<img width="800" height="356" alt="gpt-image-2 5-sunburst_Create_a_professional_high-tech_open-source_GitHub_repository_banner_16_9_aspect-0" src="https://github.com/user-attachments/assets/27b7f2a9-7a4f-40bf-99d2-a533acbdfed2" />


# 🐺 F3NR1R 🐺

**DETECT. ANALYZE. DEFEND. / The Hunter of Digital Threats.**

[![License: GPL-3.0](https://img.shields.io/badge/license-%20%20GNU%20GPLv3%20-green?style=plastic)](https://github.com/MiSFiT-SeCuRiTY/F3NR1R/blob/main/LICENSE)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-orange.svg)](https://developer.chrome.com/docs/extensions/mv3/)
[![Platform: Chrome Edge](https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge-green.svg)](https://microsoft.microsoft.com/en-us/edge/extensions)
[![Open Source](https://img.shields.io/badge/Open%20Source-✔-critical.svg)](https://github.com/yourusername/F3NR1R)

</div>

---

## For Users 👤

### What is F3NR1R?
F3NR1R is a free, open‑source browser security extension for Chrome and Edge that **detects phishing links, malicious URLs, and fraudulent login pages**—completely offline, with no telemetry and no external API keys required for core protection.

### ✨ Key Features
- **25 Structural URL Features** – length, entropy, digit ratio, etc.
- **Bundled ML Model** – 302 KB ONNX Runtime Web model for phishing probability prediction.
- **11 Specialized Guards**:
  - 🔐 **Login Guard** – detects fake login pages.
  - 🎭 **Typosquat Radar** – spots misspelled domain tricks.
  - 🔤 **Unicode Guard** – catches homograph/IDN attacks.
  - 🔗 **Shortlink Guard** – reveals hidden short URLs.
  - 📥 **Download Guard** – warns on malicious downloads.
  - 🏷️ **Clone Detector** – identifies cloned sites.
  - 🛡️ **Certificate Watch** – flags invalid/TLS cert issues.
  - 📋 **Clipboard Guard** – protects against clipboard‑swap attacks.
  - 🧩 **Iframe Guard** – spots embedded malicious frames.
  - 📊 **Analytics Dashboard** – view protection stats.
  - 🎯 **Hunter Mode** – manual URL investigation.

### 🤖 How It Works (Simple Terms)
1. When you visit a page, F3NR1R extracts **25 features** from the URL.
2. A **tiny local ML model** (ONNX WASM) predicts the phishing probability—entirely on your machine.
3. **11 guards** inspect page structure (forms, iframes) **without ever reading your passwords**.
4. If a threat is detected, a warning overlay appears; you can enable **Hunter Mode** to investigate any URL manually.

### ⛓️‍💥 Showcase
https://github.com/user-attachments/assets/471b3446-1744-4b24-a980-2f522dcb4d41


### 📸 Screenshots 
---
Dashboard

<img width="1861" height="1003" alt="Screenshot 2026-12-14 143821" src="https://github.com/user-attachments/assets/d0560606-f0a8-4140-a8db-aff3bdc0732e" />

---

Hunter (Manual URL Scan)

<img width="1642" height="782" alt="Screenshot 2026-12-14 143859" src="https://github.com/user-attachments/assets/eb984121-d114-4a15-883c-4dde04aedea0" />

---

Analytics

<img width="1665" height="715" alt="Screenshot 2026-12-14 143905" src="https://github.com/user-attachments/assets/01ab720c-bc98-456f-87e3-da0e307db73f" />

---

Watchlist

<img width="1631" height="785" alt="Screenshot 2026-12-14 143910" src="https://github.com/user-attachments/assets/28f473ba-b59a-4465-8961-3d0d6c70bafa" />

---

Threat History

<img width="1730" height="982" alt="Screenshot 2026-12-14 143916" src="https://github.com/user-attachments/assets/20bd172b-6453-4bb4-a862-a05d194dd04b" />

---

Lab - Custom Detection rules

<img width="1643" height="750" alt="Screenshot 2026-12-14 143922" src="https://github.com/user-attachments/assets/7a98033b-ace9-46f9-8501-aa547f342fa7" />

---

Settings

<img width="1112" height="1002" alt="Screenshot 2026-12-14 143940" src="https://github.com/user-attachments/assets/20bd29e0-43b5-4dc5-b3af-76bc02955d43" />


---

### 🛠️ Installation (Unpacked Extension)
1. **Download** this tool from [Releases](https://github.com/MiSFiT-SeCuRiTY/F3NR1R/releases) - For Chrome and Edge Users there are Different Zip.
2. After Downloading the zip file, Extract in into the folder.
3. Open Chrome/Edge and navigate to `chrome://extensions/` (or `edge://extensions/`).
4. Enable **Developer mode** (toggle switch).
5. Click **“Load unpacked”** and select the extracted `F3NR1R-Chrome-vx.x.x` or `F3NR1R-Edge-vx.x.x` folder of the project.
6. The F3NR1R icon will appear in your toolbar—click it to open the dashboard.

---

## For Developers 👨‍💻

### 🏗️ Architecture
- **Manifest V3** service worker + background scripts.
- **React 18** (strict TypeScript) for the popup/options UI.
- **ONNX Runtime Web** (WASM) for in‑browser ML inference.
- **Vanilla CSS** dark‑mode design system; no external UI frameworks.
- **Vite** for fast dev/build cycles.
- **Vitest** for the 101‑test suite.

### 📦 Tech Stack
| Layer | Technology |
|------|------------|
| Language | TypeScript (strict mode) |
| UI Library | React 18 |
| Build Tool | Vite |
| ML Inference | ONNX Runtime Web (WASM) |
| Testing | Vitest |
| Styling | Custom CSS (dark mode) |
| Packaging | `web-ext` (Chrome/Edge) |

### 🚀 Terminal Commands
```bash
npm install          # Install dependencies
npm run ort          # Copy ONNX WASM files into dist/
npm run icons        # Generate PNG icons (via icon font generator)
npm run test         # Run 101 tests with Vitest
npm run build        # Build for Chrome & Edge
npm run validate     # Validate the build (lint + manifest check)
npm run package      # Create .zip releases
```

### 📁 Project Folder Structure

```bash
F3NR1R/
├── public/               # Static assets (Branding, Icons, ONNX model, WASM)
├── src/
│   ├── background/       # Service Worker, Navigation Monitor, DNR rules
│   ├── content/          # Page inspectors (forms, iframes, clipboard)
│   ├── engine/           # ML classifier, URL analyzer, Guards, Risk Engine
│   ├── intelligence/     # External provider adapters & caching
│   ├── pages/            # React UIs (Popup, Dashboard, Warning, Hunter)
│   ├── storage/          # IndexedDB & chrome.storage wrappers
│   └── types/            # Shared TypeScript interfaces
├── scripts/              # Build, validation, and packaging scripts
└── tests/                # Vitest unit and integration tests
```


---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please ensure your code passes all tests (`npm run test`) and type checks (`npm run typecheck`) before submitting a PR.

---

## 🛡️ Security Policy

Because F3NR1R is a security tool, we take vulnerabilities in our own code seriously. 

**Please do not report security vulnerabilities through public GitHub issues.** 

If you discover a flaw in F3NR1R's detection engine or a way to bypass the warning screens, please email the maintainers directly at `misfitsecurity@gmail.com` or reach out via GitHub Private Vulnerability Reporting. We will review the issue and patch it as quickly as possible.

---

## 📜 License

Distributed under the **GNU General Public License v3.0**. See `LICENSE` for more information.

```text
F3NR1R — Web Threat Intelligence
Copyright (C) 2026 F3NR1R Contributors

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.
```

---

## ⭐ Acknowledgements

This project would not be possible without the incredible open-source tools and datasets that power it:

*   **[ONNX Runtime Web](https://onnxruntime.ai/)** — For making local, privacy-preserving, in-browser Machine Learning inference possible via WebAssembly.
*   **[React](https://react.dev/) & [Vite](https://vitejs.dev/)** — For the incredibly fast and modern UI framework and build tooling.
*   **[PhiUSIIL (UCI)](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)** — For providing the massive, high-quality dataset of legitimate and phishing URLs used to train the detection model.
*   **[Vitest](https://vitest.dev/)** — For the blazing-fast unit and integration testing suite.

---

<p align="center"> <i>F3NR1R — The Hunter of Digital Threats.</i><br> <b>DETECT. ANALYZE. DEFEND.</b> </p>
