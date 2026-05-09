# bench-landing

Public **marketing / landing** site for [Bench](https://github.com/get-bench/bench).

Deploy **`dist/`** to static hosting (Vercel, Netlify, GitHub Pages, S3, etc.). This repo intentionally does **not** ship the product — self-host and macOS packaging live elsewhere:

| Repo | Role |
|------|------|
| [get-bench/bench](https://github.com/get-bench/bench) | Server + board UI (localhost / self-hosted) |
| [get-bench/bench-macos](https://github.com/get-bench/bench-macos) | macOS `.app` / DMG |

## Local dev

```bash
pnpm install
pnpm dev
```

## Build

```bash
pnpm build
```

Output: `dist/`.
