# AGENTS.md

## Pre-Commit Checks (Required Only When User Asks to Commit)

Run these checks only when the user explicitly asks to commit changes.
Do not run them for normal edit/view requests.

Run all commands from:

`/Users/gnsh/work/repo/website`

1. Prettier check

```bash
npx prettier . --check
```

2. Jekyll build (CI-equivalent path)

```bash
docker compose run --rm jekyll bundle exec jekyll build
```

3. PurgeCSS check

```bash
npx purgecss -c purgecss.config.js
```

## Known Errors and Required Solutions

### Local Ruby/Bundler mismatch

Error:

```text
Could not find 'bundler' (2.6.5) required by Gemfile.lock
```

and/or:

```text
bundler requires Ruby version >= 3.1.0
```

Why it happens:

- Local Ruby is 2.6.x.
- This repo/lockfile expects Bundler 2.6.5 and CI uses the latest Ruby 3.3.x (`ruby-version: "3.3"` in `.github/workflows/deploy.yml`).

Required solution:

- Prefer Docker build command above (`docker compose run --rm jekyll bundle exec jekyll build`), which matches CI behavior.
- If you want local native build instead of Docker, first install Ruby >= 3.1 (prefer 3.3.x), then install Bundler 2.6.5.

### npm network error during PurgeCSS

Error:

```text
getaddrinfo ENOTFOUND registry.npmjs.org
```

Why it happens:

- No network access / restricted environment.

Required solution:

- Run with network access enabled.
- If npm cache/log permissions fail, run with a temp cache:

```bash
export npm_config_cache=/tmp/codex_npm_cache
npx purgecss -c purgecss.config.js
```
