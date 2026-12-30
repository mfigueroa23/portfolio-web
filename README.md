# Portfolio Web
[![Release](https://github.com/mfigueroa23/portfolio-web/actions/workflows/release.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-web/actions/workflows/release.yaml)
[![Security](https://github.com/mfigueroa23/portfolio-web/actions/workflows/security.yaml/badge.svg)](https://github.com/mfigueroa23/portfolio-web/actions/workflows/security.yaml)
[![Version](https://img.shields.io/github/v/release/mfigueroa23/portfolio-web)](https://github.com/mfigueroa23/portfolio-web/releases/latest)
[![License: MIT](https://img.shields.io/github/license/mfigueroa23/portfolio-web)](LICENSE)

Source code of [marco.figueroa-sanchez.com](https://marco.figueroa-sanchez.com), my personal portfolio: a bilingual, server-rendered Angular site with my projects, experience and blog.

**[Live site](https://marco.figueroa-sanchez.com)** · **[API repository](https://github.com/mfigueroa23/portfolio-api)** · **[Panel repository](https://github.com/mfigueroa23/portfolio-panel)**

[![Home page of the portfolio](public/og-image.webp)](https://marco.figueroa-sanchez.com)

## Features
- **Prerendered home and server-rendered pages**, so content is fast to load and easy to index.
- **English and Spanish**, with Spanish under `/es` and a redirect on the first visit based on the browser's language.
- **Blog** with tags, pagination, Mermaid diagrams and an RSS feed per language.
- **AI assistant** that visitors can chat with.
- **Contact form and testimonials**, which are published only after review.
- **PDF previews** of the resume and certificates.

## Tech stack
| Area | Technology |
|---|---|
| Framework | Angular 22 with SSR, TypeScript |
| Styles | Tailwind CSS 4 |
| Content | Mermaid, PDF.js |
| Testing | Vitest, jsdom |
| Code quality | oxlint, Prettier, SonarQube Cloud |
| Delivery | Docker, GitHub Actions, Kubernetes |

## Architecture
```mermaid
flowchart LR
    visitor([Visitor]) --> web[Web<br/>Angular SSR]
    owner([Owner]) --> panel[Panel<br/>Next.js]
    web --> api[API<br/>NestJS]
    panel --> api
    web --> agent[AI assistant]
    panel -. sign-in .-> google[Google Identity]
    api --> db[(PostgreSQL)]
    api --> brevo[Brevo<br/>email]
    style web stroke:#20b2a6,stroke-width:3px
```

| Path | Contents |
|---|---|
| `src/app/pages`, `sections`, `components` | Routes, home sections and reusable components |
| `src/app/core` | Services, configuration, translations and shared types |
| `src/server` | Production server: static files, security headers, cache, redirects and RSS |
| `docker`, `scripts` | Build helpers, including the CSP hash generation |

### Technical decisions
- **Prerender what is stable, render what changes.** The home is generated at build time and refreshed in the browser. Projects, experience and blog are rendered on each request, so edits made in the panel appear immediately.
- **Strict Content Security Policy.** Inline scripts are allowed only by hash. The hashes are computed when the image is built, and CI fails if a server-rendered page needs one that is missing.
- **One Node process.** The same server delivers static files and rendered pages, with no separate web server to configure. It runs unprivileged and writes nothing to disk.
- **Heavy libraries on demand.** Mermaid is not in the initial bundle: it is loaded only when a page has a diagram.

## Getting started
You need Node.js 26 and pnpm 12.

```bash
git clone https://github.com/mfigueroa23/portfolio-web.git
cd portfolio-web
pnpm install
cp .env.example .env
pnpm start   # http://localhost:4200
```

| Variable | Description | When not set |
|---|---|---|
| `API_URL` | Base URL of the [API](https://github.com/mfigueroa23/portfolio-api) | Production API |
| `AGENT_URL` | Base URL of the AI assistant | Production assistant |

Both are fixed at build time. The example file points to local services, so start the API first and allow `http://localhost:4200` in its `cors_origin` table.

## Commands
| Command | Description |
|---|---|
| `pnpm start` | Run the development server |
| `pnpm build` | Build the site for production |
| `pnpm test` | Unit tests |
| `pnpm test:cov` | Unit tests with coverage |
| `pnpm check:csp` | Check the CSP of the server-rendered pages (after `pnpm build`) |
| `pnpm lint` | Lint with oxlint |
| `pnpm format` | Format with Prettier |

## Testing and CI/CD
- **Testing**, on every pull request: lint, format, unit tests, build and the CSP check.
- **Security**, on pull requests and daily: CodeQL, SonarQube Cloud, OSV-Scanner, Dependency Review and Docker Scout. Critical and high findings fail the build.
- **Release**, on every push to `main`: builds the `amd64` and `arm64` image, scans it, tags it with the `package.json` version and deploys it to Kubernetes by digest.

The container, its required settings and the Kubernetes resources are described in [Deployment](docs/deployment.md).

## Security
Please report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## Author
**Marco Figueroa**, software engineer and system administrator in Santiago, Chile.

[Website](https://marco.figueroa-sanchez.com) · [LinkedIn](https://www.linkedin.com/in/mfigueroa23) · [marco@figueroa-sanchez.com](mailto:marco@figueroa-sanchez.com)

## License
[MIT](LICENSE) © 2026 Marco Antonio Figueroa Sanchez
