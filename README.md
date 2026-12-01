# zahranm-cloud

Central hub (zahranm.cloud) + WriteFreely blog (blog.zahranm.cloud) deployment.

The apex `zahranm.cloud` is the index of all public web properties: a hand-crafted
static HTML page served by nginx, replacing the retired Astro portfolio. The blog
is a single-user WriteFreely instance behind Traefik.

## Structure

```
hub/                  Static hub page (index.html) + nginx Dockerfile + compose
blog/                 WriteFreely instance (docker-compose.yml, data/)
docs/agents/          Wayfinder issue-tracker + domain docs
AGENTS.md             Agent conventions (issue tracking, domain docs)
CONTEXT.md            Domain glossary (implementation-free)
```

## Deploy

### Hub

```bash
cd hub
docker compose up -d --build
```

Serves `index.html` on port 80. Traefik routes `zahranm.cloud` to this container
(router `zahranm-cloud` in `~/hosted_projects/traefik/dynamic.yml`).

### Blog

```bash
cd blog
docker compose up -d
```

WriteFreely on `blog.zahranm.cloud`. Feed: `https://blog.zahranm.cloud/feed/`
(consumed by the hub's "latest from the blog" section).

## Hub page details

- Warm-paper monochrome portfolio in IBM Plex (Sans and Mono), self-hosted from `hub/fonts/` (the Dockerfile copies it). Two-column layout with a sticky left sidebar (bio, section nav, focus, stack, links) and right reading column (selected work, experience, project index, blog teaser with 15-min localStorage RSS cache, contact). Employer systems are described, not linked.
- `/about`, `/contact`, `/privacy` share `hub/site.css`, matching the homepage tokens and fonts. Every page has a Markdown twin (`index.md`) served to agents; keep them in sync with the HTML.
- No build step: plain HTML + inline CSS/JS.

## Notes

- Traefik config lives in `~/hosted_projects/traefik/` (not this repo).
- Planning is charted as a wayfinder map in this repo's Issues. See `AGENTS.md`.
