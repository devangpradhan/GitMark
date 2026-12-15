<div align="center">
  <img src="./public/images/Banner.png" alt="GitMark — Git-Backed Repository Bookmark Manager & CMS" width="100%" />

  <h1>GitMark</h1>
  <p>
    <strong>Open-source, Git-backed repository bookmark manager and developer directory.</strong><br />
    Bookmark, organize, rate, link to personal projects, and commit directly to GitHub — zero backend or database required.
  </p>

  <p>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white" alt="React 18" />
    <img src="https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Deploy-GitHub%20Pages-222?logo=github" alt="GitHub Pages" />
  </p>
</div>

---

## Why GitMark?

GitHub Stars only give you flat lists without nested folders, personal project links, workflow statuses, or private evaluation notes. **GitMark** turns a single JSON file ([data/gitmark.json](data/gitmark.json)) in your repository into a fast, static, searchable CMS hosted for free on GitHub Pages.

<div align="center">
  <img src="./public/images/heroimg.png" alt="GitMark Ninja Mascot" width="320" />
</div>

---

## Key Features

- **Nested Categories & Directories** — Group repositories cleanly into top-level categories and sub-directories with live counts and easy management.
- **Personal Projects Linking** — Maintain your own list of personal projects, tag any library or repo with one or multiple projects, and add/manage repositories directly inside a project view.
- **Instant Command Search & Filtering** — Press `/` to focus search (and `Esc` to clear) across repo names, descriptions, languages, notes, `#tags`, and linked project names, plus filter by status (`Production`, `Testing`, `Bookmarked`, `Archived`) or pinned items.
- **GitHub API Metadata & Star Importer** — Fetch live stars, forks, primary language, license, topics, and avatars automatically, or bulk-import your starred repositories with pagination and duplicate detection.
- **Zero-Backend Git Storage** — Edit locally in **Admin** mode, preview changes, and commit straight to `data/gitmark.json` via the GitHub Contents API — or switch to **Reader** mode for a clean public showcase.
- **Theme & Custom CSS Studio** — Switch between `dark`, `light`, `system`, or create fully custom color palettes, typography, border radius, and custom CSS overrides.
- **Markdown & JSON Export / Import** — Generate a formatted `README.md` awesome-list (grouped by categories, directories, and personal projects) or download/restore full JSON backups.

---

## Local Development

```bash
git clone https://github.com/devangpradhan/GitList.git
cd GitList
npm install
npm run dev
```

The development server starts at `http://localhost:3000`.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite development server |
| `npm run typecheck` | Run TypeScript type checking (`tsc --noEmit`) |
| `npm test` | Run unit tests via `scripts/run-tests.mjs` |
| `npm run build` | Typecheck and build production bundle to `dist/` |
| `npm run preview` | Preview the production build locally |

---

## Publishing on GitHub Pages

1. Fork or push this repository to GitHub on the `main` branch.
2. Open **Settings → Pages** in your GitHub repository.
3. Set **Source** to **GitHub Actions**.
4. The workflow in [.github/workflows/deploy.yml](.github/workflows/deploy.yml) automatically runs `typecheck`, `test`, `build`, and deploys `dist/` to GitHub Pages on every push to `main`.

---

## Committing Changes from the Web UI

1. Open **Settings** (gear icon) in the top bar.
2. Set **Repository** to `owner/repo` (automatically inferred on `*.github.io` if left as `username/gitmark`).
3. Create a **Fine-Grained Personal Access Token** on GitHub scoped only to your GitMark repository with **Repository permissions → Contents: Read and write** (stored only in your browser's `localStorage`).
4. Make changes in **Admin** mode and click **Commit** to push updates directly to `data/gitmark.json`, triggering an automatic GitHub Pages rebuild.

---

## Project Structure

```text
.
├── .github/workflows/deploy.yml
├── data/
│   └── gitmark.json
├── public/
│   ├── favico/
│   │   ├── android-chrome-192x192.png
│   │   ├── android-chrome-512x512.png
│   │   ├── apple-touch-icon.png
│   │   ├── favicon-16x16.png
│   │   ├── favicon-32x32.png
│   │   ├── favicon.ico
│   │   └── site.webmanifest
│   └── images/
│       ├── Banner.png
│       └── heroimg.png
├── scripts/
│   └── run-tests.mjs
├── src/
│   ├── components/
│   │   ├── cms/
│   │   ├── common/
│   │   ├── directories/
│   │   ├── export/
│   │   ├── projects/
│   │   └── repos/
│   ├── data/
│   ├── services/
│   ├── styles/
│   ├── types/
│   ├── App.tsx
│   └── main.tsx
├── tests/
│   └── gitmark.test.ts
├── CONTRIBUTING.md
├── LICENSE
├── index.html
├── package.json
└── vite.config.ts
```

---

## Contributing

Contributions, bug reports, and feature ideas are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Released under the [MIT License](LICENSE).
