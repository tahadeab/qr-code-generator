# QR Code Generator ≡ƒö│

[![CI](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml)

[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A clean, browser-based **QR code generator**. Type any text or URL and get a scannable QR code instantly ΓÇö then download it as a PNG in one click. No account, no backend, no tracking.

---

## Γ£¿ Features

- ΓÜí **Instant generation** ΓÇö convert any text, URL, phone number or contact info into a QR code
- Γ¼ç∩╕Å **Download as PNG** ΓÇö save the generated QR image locally
- ≡ƒº╣ **Clear** ΓÇö reset the input and remove the generated code
- Γ£à **Input validation** ΓÇö friendly toast notifications when the input is empty
- ≡ƒô▒ **Responsive design** ΓÇö works on mobile and desktop
- ≡ƒº⌐ **Modern UI** ΓÇö shadcn/ui + Radix primitives, Lucide icons, Tailwind CSS
- ≡ƒÜ½ **Custom 404 page** and SPA routing

---

## ≡ƒ¢á∩╕Å Tech Stack

| Layer | Technology |
|---|---|
| Framework | React ┬╖ TypeScript ┬╖ Vite |
| UI | shadcn/ui (Radix UI) ┬╖ Tailwind CSS ┬╖ Lucide icons |
| QR rendering | [`qrcode`](https://www.npmjs.com/package/qrcode) |
| Routing | React Router |
| Notifications | Sonner / toast |
| Linting | Biome ┬╖ tsgo ┬╖ repo check scripts |

---

## ≡ƒôü Project Structure

```
Γö£ΓöÇΓöÇ src/
Γöé   Γö£ΓöÇΓöÇ pages/
Γöé   Γöé   Γö£ΓöÇΓöÇ QRCodeGenerator.tsx   # main tool
Γöé   Γöé   ΓööΓöÇΓöÇ NotFound.tsx
Γöé   Γö£ΓöÇΓöÇ components/ui/            # shadcn/ui components
Γöé   Γö£ΓöÇΓöÇ hooks/                    # use-debounce, use-toast, ...
Γöé   ΓööΓöÇΓöÇ lib/utils.ts
Γö£ΓöÇΓöÇ docs/prd.md                   # product requirements
Γö£ΓöÇΓöÇ public/
ΓööΓöÇΓöÇ vite.config.ts
```

---

## ≡ƒÜÇ Getting Started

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

## ≡ƒº¡ Usage

1. Type or paste the content you want to encode.
2. Click **Generate** ΓÇö the QR code appears immediately.
3. Click **Download** to save it as `qrcode.png`.
4. Click **Clear** to start over.

---

## ≡ƒôä License

MIT ΓÇö see [LICENSE](LICENSE).

**Author:** Taha Dhiab ┬╖ [github.com/tahadeab-ai](https://github.com/tahadeab-ai)