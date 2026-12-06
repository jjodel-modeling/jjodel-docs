# Fix the local installation page (broken clone URL)

Prompt-ID: P-2026-12-06-1130
Chat: Jjodel Development, 2026-12-06
Status: eseguito 2026-12-06, lane docs/install-page-fix, 7be6c08; GO by the chat (docs only)
Lane: fast (docs only, one page)
Depends: none
Front: maintenance
Request: none (reported from another chat; the user's words are not kept here)

## COSA

The page `https://docs.jjodel.io/installation/install-jjodel/` tells readers to run
`git clone https://github.com/jjodel-modeling/jjodel.git`. That repository does not exist
publicly (GitHub API answers 404). The page also describes a Docker Compose setup and a
`npm run dev` flow that do not match the real repository. Rewrite the page so that every
command on it works against `jjodel-modeling/jjodel-frontend` as it is today.

Facts already established by the project chat (re-verify each one, do not trust them blindly):

1. The application lives in `jjodel-modeling/jjodel-frontend`. The npm project is in its
   `frontend/` subfolder; the repo root holds `Dockerfile`, `Dockerfile.microservices`,
   `nginx-standalone.conf`, `nginx-microservices.conf`. There is no `docker-compose.yml`
   anywhere in the repo, and `frontend/docker-compose.dev.yml` (used by `npm run dev`)
   does not exist either.
2. The root `Dockerfile` builds a standalone image: Node 22 builder, `npm i --legacy-peer-deps`,
   `vite build`, then nginx serving `dist/` on port 80. No backend, no database.
3. The repo README documents a pre-built image:
   `docker run --rm -p 3000:80 --name jjodel md2manoppello/jjodel-standalone:latest`,
   then `http://localhost:3000`.
4. `frontend/package.json`: `"start": "vite"`, `"build": "vite build"`.
   `frontend/vite.config.ts` sets `server.port: 3000`. So the dev server is on 3000, not 5173.

## DOVE

Repo: `~/jjodel-docs` (remote `jjodel-modeling/jjodel-docs`).

The chat already created your worktree: `~/jjodel-docs-w-install`, branch
`docs/install-page-fix` from `origin/main`. Work only there. Do NOT touch the main
checkout `~/jjodel-docs` (branch `docs/2026-09-update`, untracked files).

Files you may touch (nothing else):

- `src/content/docs/installation/install-jjodel.md`
- `docs/claude-code-log.md` (log entry)
- `docs/discovery/discovery_2026-12-06_install_page.md` (discovery report, create `docs/discovery/` if missing)

## COME

### Phase 1: verify (read-only), then continue without stopping

Write the discovery report to `docs/discovery/discovery_2026-12-06_install_page.md` with the
result of each check below. Then go straight to Phase 2 unless a stop condition fires.

- `git ls-remote https://github.com/jjodel-modeling/jjodel-frontend.git HEAD` succeeds;
  the same for `.../jjodel.git` fails.
- Read the current `README.md`, `Dockerfile` and `frontend/package.json` of jjodel-frontend
  from a fresh shallow clone in a temp dir (`git clone --depth 1 ... /tmp/jjfe-check`), not
  from Alfonso's worktrees. Record the Node version the README states as prerequisite and the
  one the Dockerfile uses.
- Check the Docker Hub image exists:
  `curl -s https://hub.docker.com/v2/repositories/md2manoppello/jjodel-standalone/tags/latest`
  returns a tag object (or `docker manifest inspect` if docker is available).
- In the temp clone: `cd frontend && npm i` (retry with `--legacy-peer-deps` only if the plain
  install fails, and record which one worked), then `npm start` long enough to see Vite print
  its URL, then stop it. Record the URL and port.
- Find out where the standalone build stores user projects (search `frontend/src` for the
  persistence layer: localStorage, IndexedDB, or a backend URL). One sentence in the report.

Stop conditions (write the report, end with `Outcome: question`, do not edit the page):
the jjodel-frontend clone fails; the Docker Hub image is missing; neither `npm i` variant
installs; the dev server does not start.

### Phase 2: rewrite the page

Keep the frontmatter (`title`, `description`, `sidebar.order: 1`). Structure:

- Intro paragraph: unchanged in substance.
- `## Option 1: Docker (recommended)`
  - Prerequisite: Docker only (Compose is not needed).
  - Run the pre-built image (command from fact 3), open `http://localhost:3000`, stop with
    `Ctrl+C` (the container runs with `--rm`).
  - `### Build the image yourself`: clone `jjodel-frontend`, `cd jjodel-frontend`,
    `docker build -t jjodel:latest .`, `docker run --rm -p 3000:80 jjodel:latest`.
  - `### What's included`: rewrite. The image is the standalone web application served by
    nginx, with no backend and no database. Say where projects are stored, from your Phase 1
    finding. Delete the current paragraph about backend services and database.
- `## Option 2: Build from source`
  - Prerequisites: Node.js at the version you recorded (state the README's minimum; if the
    README and the Dockerfile disagree, state the README's and note that the Docker build uses
    Node 22), npm, Git. Drop yarn unless the repo supports it.
  - Steps: `git clone https://github.com/jjodel-modeling/jjodel-frontend.git`,
    `cd jjodel-frontend/frontend`, the install command that worked, `npm start`,
    open `http://localhost:3000`.
  - Production build: `npm run build`, output in `frontend/dist/`.
  - `### Development notes`: keep the stack bullets (React 18 + TypeScript, Vite, SCSS,
    Bootstrap Icons, Monaco). Delete the sentence that points to `CLAUDE.md`; replace it
    with one sentence pointing to the repository README on GitHub for contribution details.
- Keep the `:::caution[Local vs Cloud]` admonition, adjusted if Phase 1 contradicts it.
- Remove both `<!-- TODO: verify ... -->` comments: this lane is the verification.

Writing rules: English, no em dashes, active voice, "you" for the reader, no filler, no
H4. Every command on the page must be one you ran or checked in Phase 1.

Gates before commit: `npm run build` in the docs worktree passes; `grep -n "jjodel-modeling/jjodel.git\|5173\|docker-compose\|CLAUDE.md" src/content/docs/installation/install-jjodel.md` returns nothing.

### Commit and close

```bash
git add src/content/docs/installation/install-jjodel.md docs/discovery/discovery_2026-12-06_install_page.md docs/claude-code-log.md
git commit -m "docs: fix local install guide to use jjodel-frontend (P-2026-12-06-1130)"
```

Do not push. Do not merge into `main`. Do not touch the `docs/2026-09-update` checkout.
Final line of your report: `Outcome: done | hard-stop | question | blocked`.

## Scope out

- The jjodel-frontend `README.md` has the same problem (`github.com/MDEGroup/jjodel.git`)
  and `npm run dev` points to a missing `docker-compose.dev.yml`. Note both in the discovery
  report under "Out of scope findings"; do not fix them here.
- No other docs page, no `astro.config.mjs`, no sidebar changes.

## RIFERIMENTI

- Published page: https://docs.jjodel.io/installation/install-jjodel/
- Source at report time: `jjodel-docs@104bcaf`, lines 23-24 and 59-60 (clone), 32 (port 3000), 73 (port 5173), 84 (CLAUDE.md)
- jjodel-frontend: https://github.com/jjodel-modeling/jjodel-frontend
