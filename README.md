# Youssef Yasser | Angular Portfolio

![Angular](https://img.shields.io/badge/Angular-17-DD0031?logo=angular&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

An Angular 17 personal portfolio presenting AI/software engineering projects, technical background, certificates and ways to get in touch. Dynamic content is separated into services rather than hardcoded into every page.

## Architecture

- Angular standalone components and Router: home, about, certificates and contact views.
- RxJS/HttpClient services: fetch recent public GitHub repositories and portfolio content from configured Google Sheets, with fallbacks.
- Shared theme and loading services, reusable navigation, responsive CSS, and local media assets.

| Source | Role |
|---|---|
| [app.routes.ts](src/app/app.routes.ts) | Route table |
| [github.service.ts](src/app/github.service.ts) | Repository fetch and language icon handling |
| [sheets.service.ts](src/app/sheets.service.ts) | Settings, certificates, experience and featured projects |
| [theme.service.ts](src/app/theme.service.ts) | Theme state |
| [styles.css](src/styles.css) | Global visual styles |

## Local development

```bash
npm install
npm start
```

Open http://localhost:4200. For an optimized static build, run `npm run build`. Configure your own data sources and restrict any browser-facing Google API keys to the required APIs and approved origins. Never store private credentials in frontend source.

The application relies on external API availability; failed requests may return empty data. No live deployment or successful build is asserted by this README.
