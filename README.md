# QR Code Generator Γëí╞Æ├╢Γöé

[![Live Demo](https://img.shields.io/badge/Live%20Demo-tahadeab.github.io%2Fqr--code--generator-2ea44f?style=flat&logo=githubpages&logoColor=white)](https://tahadeab.github.io/qr-code-generator/)

[![CI](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml/badge.svg)](https://github.com/tahadeab/qr-code-generator/actions/workflows/ci.yml)

[![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A clean, browser-based **QR code generator**. Type any text or URL and get a scannable QR code instantly ╬ô├ç├╢ then download it as a PNG in one click. No account, no backend, no tracking.

---

## ╬ô┬ú┬┐ Features

- ╬ô├£├¡ **Instant generation** ╬ô├ç├╢ convert any text, URL, phone number or contact info into a QR code
- ╬ô┬╝├ºΓê⌐Γòò├à **Download as PNG** ╬ô├ç├╢ save the generated QR image locally
- Γëí╞Æ┬║Γòú **Clear** ╬ô├ç├╢ reset the input and remove the generated code
- ╬ô┬ú├á **Input validation** ╬ô├ç├╢ friendly toast notifications when the input is empty
- Γëí╞Æ├┤ΓûÆ **Responsive design** ╬ô├ç├╢ works on mobile and desktop
- Γëí╞Æ┬║ΓîÉ **Modern UI** ╬ô├ç├╢ shadcn/ui + Radix primitives, Lucide icons, Tailwind CSS
- Γëí╞Æ├£┬╜ **Custom 404 page** and SPA routing

---

## Γëí╞Æ┬ó├íΓê⌐Γòò├à Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Γö¼Γòû TypeScript Γö¼Γòû Vite |
| UI | shadcn/ui (Radix UI) Γö¼Γòû Tailwind CSS Γö¼Γòû Lucide icons |
| QR rendering | [`qrcode`](https://www.npmjs.com/package/qrcode) |
| Routing | React Router |
| Notifications | Sonner / toast |
| Linting | Biome Γö¼Γòû tsgo Γö¼Γòû repo check scripts |

---

## Γëí╞Æ├┤├╝ Project Structure

```
╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç src/
╬ô├╢├⌐   ╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç pages/
╬ô├╢├⌐   ╬ô├╢├⌐   ╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç QRCodeGenerator.tsx   # main tool
╬ô├╢├⌐   ╬ô├╢├⌐   ╬ô├╢├╢╬ô├╢├ç╬ô├╢├ç NotFound.tsx
╬ô├╢├⌐   ╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç components/ui/            # shadcn/ui components
╬ô├╢├⌐   ╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç hooks/                    # use-debounce, use-toast, ...
╬ô├╢├⌐   ╬ô├╢├╢╬ô├╢├ç╬ô├╢├ç lib/utils.ts
╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç docs/prd.md                   # product requirements
╬ô├╢┬ú╬ô├╢├ç╬ô├╢├ç public/
╬ô├╢├╢╬ô├╢├ç╬ô├╢├ç vite.config.ts
```

---

## Γëí╞Æ├£├ç Getting Started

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

## Γëí╞Æ┬║┬í Usage

1. Type or paste the content you want to encode.
2. Click **Generate** ╬ô├ç├╢ the QR code appears immediately.
3. Click **Download** to save it as `qrcode.png`.
4. Click **Clear** to start over.

---

## Γëí╞Æ├┤├ñ License

MIT ╬ô├ç├╢ see [LICENSE](LICENSE).

**Author:** Taha Dhiab Γö¼Γòû [github.com/tahadeab-ai](https://github.com/tahadeab-ai)