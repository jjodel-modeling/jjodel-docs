# Discovery: local installation page (broken clone URL)

**Prompt**: P-2026-12-06-1130 (`docs/prompts/claude_2026-12-06_1130_prompt_docs_install_page_fix.md`)
**Repo**: `jjodel-docs`, worktree `~/jjodel-docs-w-install`, branch `docs/install-page-fix` (from `origin/main`)
**Phase**: 1 of 2, read-only. No project file touched.
**Result**: every stop condition clear. One finding changes the page: the standalone build has a login screen that talks to the cloud service, and local storage applies only after "Offline mode" (check 6).

All checks ran on 2026-12-06 against `jjodel-frontend@cb1e0ec` (default branch HEAD), from a fresh `git clone --depth 1` in `/tmp/jjfe-check`, not from any of Alfonso's worktrees.

## Checks

| # | Check | Result |
|---|---|---|
| 1 | `git ls-remote .../jjodel-frontend.git HEAD` | OK: `cb1e0ec08b4dbadeeffce4fc8b8a0ffae43d3e4b HEAD` |
| 1 | `git ls-remote .../jjodel.git HEAD` | Fails as expected: `remote: Repository not found.`, `fatal: repository ... not found`, exit 128 |
| 2 | README Node prerequisite | **Node.js 22.12 or higher**, npm 10+, Git (Docker section: Docker and Docker Compose, Git) |
| 2 | Dockerfile Node version | `FROM node:22-alpine` (builder), `nginx:alpine` (runtime). No conflict with the README: 22 satisfies 22.12+ |
| 2 | Vite engine range | `vite@7.3.2` declares `"node": "^20.19.0 || >=22.12.0"` (`node_modules/vite/package.json`) |
| 3 | Docker Hub image | `https://hub.docker.com/v2/repositories/md2manoppello/jjodel-standalone/tags/latest` returns a tag object: `tag_status: active`, linux/amd64 only, 50.5 MB, last pushed 2026-12-04T11:19Z |
| 4 | `npm i` in `frontend/` | Works plain, no `--legacy-peer-deps` needed. Node 22.23.3 / npm 10.9.9: "added 873 packages". Also worked on Node 26.8.1 / npm 11.19.0 |
| 4 | `npm start` | `jjodel@3.2.0-beta start` runs `vite`; Vite v7.3.2 ready in ~0.6 s, prints `Local: http://localhost:3000/`; `curl` returns HTTP 200; port 3000 free again after I stopped it. Run on Node 22.23.3 (and on 26.8.1) |
| 4 | `npm run build` (extra) | Exit 0 on Node 26.8.1; output in `frontend/dist/` (`index.html`, `assets/`, ...); only the chunk-size warning |
| 5 | Repo files | `docker-compose.yml` and `frontend/docker-compose.dev.yml` are absent (`git ls-files` returns nothing for either). Root has `Dockerfile`, `Dockerfile.microservices`, `nginx-standalone.conf`, `nginx-microservices.conf` |
| 6 | Where projects are stored | See below |

### 6. Persistence

`ProjectsApi` (`frontend/src/api/persistance/projects.ts`) branches on `U.isOffline()` (`src/common/U.tsx:448`, reads the `offline` key). The `Offline` branch reads and writes the project list under the `projects` key through `Storage` (`src/data/storage.ts`), which is browser `localStorage`. The `Online` branch calls `${JODEL_PERSISTANCE}/project`, and `.env.production` sets that to the Jjodel cloud persistence service. The standalone image is built in production mode, so its sign-in form talks to the cloud service. `src/pages/Auth.tsx:717-719` renders an **Offline mode** button on the sign-in page only when the host contains `localhost` (or the URL is not http). At `http://localhost:3000` it shows.

Consequence for the page: projects live in the browser's `localStorage` (per browser and per origin) when you choose Offline mode. The "no backend, no database" wording describes the image (nginx serving static files). The sign-in form still reaches the cloud service, so say so.

## Not run, and why

- **`docker run` and `docker build`**: Docker is installed but the daemon is not running (`Cannot connect to the Docker daemon at unix:///var/run/docker.sock`). I did not start Docker Desktop. The pre-built image command comes from the README (fact 3) and the image exists on Docker Hub (check 3). The self-build commands come from the README and match the `Dockerfile` I read (`COPY frontend/ .`, `npm i --legacy-peer-deps`, `npm run build`, nginx on port 80). The build steps inside it match what I ran by hand, except the Dockerfile uses `--legacy-peer-deps` and I used plain `npm i`.
- **Offline-mode behaviour in a browser**: read from source (check 6), not clicked through in a browser. No browser was driven.
- **The `CI=` / `NODE_OPTIONS` env vars in the Dockerfile and the README's `CI='' npm run build`**: `npm run build` exited 0 without them, so the page omits them.

## Page decisions that follow

- Node requirement: state the README's "22.12 or higher"; mention the Docker build uses Node 22 (they agree, so no conflict note beyond that).
- Install command: `npm install`/`npm i` (plain). Yarn dropped: `frontend/` has `package-lock.json` and no `yarn.lock`, and the README names npm only.
- Port: 3000 everywhere (dev server, Docker mapping). 5173 removed.
- `:::caution[Local vs Cloud]` stays, adjusted: local projects are stored in the browser (Offline mode), not "on your machine" in a file or folder.
- `CLAUDE.md` pointer replaced with a pointer to the repository README. (The README does link a `CLAUDE.md` for its own design system section and ships a `CONTRIBUTING.md` at the repo root; the prompt asks for the README, so the page points there.)

## Out of scope findings

Not fixed here, to report to the frontend chat:

1. `jjodel-frontend/README.md` clones `https://github.com/MDEGroup/jjodel.git` in two places (Docker build option, development installation) and lists the same URL for issues. It carries the same broken-clone problem as the docs page.
2. `npm run dev` (`frontend/package.json:98`) runs `docker-compose -f docker-compose.dev.yml up`, and that file does not exist in the repo. The README lists `npm run dev` as "Docker Compose dev environment".
3. The README's "Deploy with Docker Compose" section gives a `docker-compose.yml` snippet inline, but no such file ships in the repo. Not an error, but easy to misread.
4. In `jjodel-docs`, `grep` for `docker-compose`, `jjodel-modeling/jjodel.git` and `MDEGroup/jjodel` over `src/` and `README.md` matches only `install-jjodel.md`. No other docs page needs the fix.

## Cleanup

Temp clone left at `/tmp/jjfe-check` (with `node_modules` and `dist`). No process of mine is still running. Other Vite processes on ports 3001 and 3012 belong to other lanes and were not touched.

Outcome: continue to Phase 2
