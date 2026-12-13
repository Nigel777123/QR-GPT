# QR-GPT — AI QR Code Generator

A Next.js web application for generating stylized, scannable AI QR codes from a URL and text prompt, powered by **Next.js App Router**, **Replicate**, **Vercel Blob**, and **Vercel KV**.

## Features

- **AI-Styled QR Generation UI:** Enter any destination URL and visual prompt (or pick from built-in prompt suggestions) with Zod + React Hook Form validation.
- **Shareable Result Pages (`/start/[id]`):** View, download, and share generated QR codes with latency telemetry.
- **Replicate & Vercel Storage Integration:** Configured for Replicate ControlNet QR generation, Vercel Blob image persistence, and Vercel KV caching/rate limiting.
- **Modern UI:** Built with Tailwind CSS, Radix UI primitives, Shadcn UI components, and Lucide icons.

## Tech Stack

- **Framework:** [Next.js](https://nextjs.org/) (App Router) + [TypeScript](https://www.typescriptlang.org/)
- **Styling & UI:** [Tailwind CSS](https://tailwindcss.com/), [Radix UI](https://www.radix-ui.com/), [Shadcn UI](https://ui.shadcn.com/), [Lucide React](https://lucide.dev/)
- **Forms & Validation:** React Hook Form + Zod
- **AI & Storage:** [Replicate](https://replicate.com/), [Vercel Blob](https://vercel.com/storage/blob), [Vercel KV](https://vercel.com/storage/kv) + Upstash Ratelimit

## Quick Start

### Prerequisites

- Node.js 18+ and npm
- Accounts/keys for [Replicate](https://replicate.com/), [Vercel Blob](https://vercel.com/docs/storage/vercel-blob/quickstart), and [Vercel KV](https://vercel.com/docs/storage/vercel-kv/quickstart)

### 1. Clone & Install

```bash
git clone https://github.com/Nigel777123/QR-GPT.git
cd QR-GPT
npm install
```

### 2. Configure Environment Variables

Copy `.example.env` to `.env.local` and fill in your credentials:

```bash
cp .example.env .env.local
```

| Variable | Description |
| :--- | :--- |
| `REPLICATE_API_KEY` | Replicate API token for QR ControlNet inference |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob storage read/write token |
| `KV_URL` | Vercel KV Redis connection URL |
| `KV_REST_API_URL` | Vercel KV REST endpoint URL |
| `KV_REST_API_TOKEN` | Vercel KV REST write token |
| `KV_REST_API_READ_ONLY_TOKEN` | Vercel KV REST read-only token |

### 3. Run Locally

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Next.js development server |
| `npm run build` | Build the production application |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint via `next lint` |
| `npm run format` | Format files with Prettier |

## Credits & Attribution

Based on the open-source [qrGPT](https://github.com/Nutlope/qrGPT) project by Hassan El Mghari (`@nutlope`) and Kevin Hou (`@kevinhou22`), using the QR ControlNet model by [Lim Zi Yang](https://github.com/ZYLIM0702).
