# QR Code Generator 🔳

[![Live Demo](https://img.shields.io/badge/Live%20Demo-tahadeab.github.io%2Fqr--code--generator-2ea44f?style=flat&logo=githubpages&logoColor=white)](https://tahadeab.github.io/qr-code-generator/)
[![Release](https://img.shields.io/github/v/release/tahadeab/qr-code-generator?style=flat&logo=github)](https://github.com/tahadeab/qr-code-generator/releases/latest)
[![CodeQL](https://github.com/tahadeab/qr-code-generator/actions/workflows/codeql.yml/badge.svg)](https://github.com/tahadeab/qr-code-generator/actions/workflows/codeql.yml)

[![CI](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml)

[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A clean, browser-based **QR code generator**. Type any text or URL and get a scannable QR code instantly — then download it as a PNG in one click. No account, no backend, no tracking.

---

## ✨ Features

- ⚡ **Instant generation** — convert any text, URL, phone number or contact info into a QR code
- ⬇️ **Download as PNG** — save the generated QR image locally
- 🧹 **Clear** — reset the input and remove the generated code
- ✅ **Input validation** — friendly toast notifications when the input is empty
- 📱 **Responsive design** — works on mobile and desktop
- 🧩 **Modern UI** — shadcn/ui + Radix primitives, Lucide icons, Tailwind CSS
- 🚫 **Custom 404 page** and SPA routing

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | React · TypeScript · Vite |
| UI | shadcn/ui (Radix UI) · Tailwind CSS · Lucide icons |
| QR rendering | [`qrcode`](https://www.npmjs.com/package/qrcode) |
| Routing | React Router |
| Notifications | Sonner / toast |
| Linting | Biome · tsgo · repo check scripts |

---

## 📁 Project Structure

```
├── src/
│   ├── pages/
│   │   ├── QRCodeGenerator.tsx   # main tool
│   │   └── NotFound.tsx
│   ├── components/ui/            # shadcn/ui components
│   ├── hooks/                    # use-debounce, use-toast, ...
│   └── lib/utils.ts
├── docs/prd.md                   # product requirements
├── public/
└── vite.config.ts
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- pnpm

### Run locally

```bash
git clone https://github.com/tahadeab/qr-code-generator.git
cd qr-code-generator
pnpm install
pnpm dev        # http://localhost:5173
```

### Production build

```bash
pnpm build      # outputs to dist/
pnpm preview
```

### Lint / checks

```bash
pnpm lint
```

---

## 🧭 Usage

1. Type or paste the content you want to encode.
2. Click **Generate** — the QR code appears immediately.
3. Click **Download** to save it as `qrcode.png`.
4. Click **Clear** to start over.

---

## 📄 License

MIT — see [LICENSE](LICENSE).

**Author:** Taha Dhiab · [github.com/tahadeab-ai](https://github.com/tahadeab-ai)
