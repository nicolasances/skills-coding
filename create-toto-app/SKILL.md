---
name: create-toto-app
description: Creates a new, empty but working Toto web app (Next.js, toto-design, Google sign-in, Cloud Run deployment) from the toto-ui next-app template. Use when the user wants to start a new Toto app or scaffold a new Toto frontend.
---

# Create Toto App

This skill creates the skeleton of a new Toto web app from the template in `nicolasances/toto-ui`, at `templates/next-app`.

The result is an **empty but working** app: it installs, builds, typechecks, passes its tests and runs locally. It has the side menu, a home page, a settings page, Google sign-in through toto-ms-auth, error pages, the PWA manifest and the GitHub Actions workflows to deploy to Cloud Run.

The skill does **not** build any feature of the app. Once the skeleton works, the user builds on it (for example with the `implement` or `frontend-development` skills).

---

## Before Starting

Ask the user for anything below they have not already given. Suggest sensible defaults, derived from the app name, so they can just confirm.

| Input | Example | Used for |
|---|---|---|
| **Folder** | `~/dev/repos/toto-budget` | Where the app is created. Must not exist, or be empty. |
| **Package name** | `toto-budget` | `name` in `package.json`. Lowercase, dashes only. Also the name of the Artifact Registry repo and Cloud Run service (see `DEPLOY.md`). Default: the folder name. |
| **App name** | `Toto Budget` | `APP_NAME`: shown in the side menu, browser tab and installed app. |
| **Short name** | `Budget` | `APP_SHORT_NAME`: shown under the icon on a phone. About 12 characters max. Default: the app name if short enough. |
| **Description** | `Tracks monthly spending.` | `APP_DESCRIPTION` and the first line of `CLAUDE.md`. One sentence. |

If the target folder exists and is **not** empty, stop and ask the user. Never overwrite or delete existing files.

---

## The Workflow

You **must** follow these steps in order.

### 1. Copy the template

Copy the template into the target folder, **without** the toto-ui git history:

```sh
npx degit nicolasances/toto-ui/templates/next-app <folder>
```

If `degit` fails (no network, GitHub rate limit), and a local clone of toto-ui exists (e.g. `~/dev/repos/toto-ui`), copy from it instead, leaving out build output and installed packages:

```sh
rsync -a --exclude node_modules --exclude .next --exclude '*.tsbuildinfo' --exclude next-env.d.ts <toto-ui>/templates/next-app/ <folder>/
```

If you copy from a local clone, tell the user, because it may not match the latest `main` of toto-ui (check with `git -C <toto-ui> status` and `git -C <toto-ui> log -1`).

### 2. Read the template's instructions

Read `TEMPLATE.md` in the copied folder. It is the source of truth on what to rename. If it lists steps that this skill does not cover (the template may have changed), follow `TEMPLATE.md` and tell the user.

### 3. Rename the placeholders

| File | Change |
|---|---|
| `package.json` | `name` → the package name. `version` → `0.1.0`. |
| `config/app.ts` | `APP_NAME`, `APP_SHORT_NAME`, `APP_DESCRIPTION`. `APP_VERSION` → `'0.1.0'`. In the comment on `APP_NAME`, drop the reference to `TEMPLATE.md` (it gets deleted). |
| `CLAUDE.md` | The first line under the title (`A Toto web app: ...`): say what this app is, using the description, and keep the stack (`Next.js (App Router), React, Tailwind, built on the Toto design system`). |

Leave `public/app-icon.svg` as it is, unless the user gave an icon. Tell the user it is still the placeholder icon.

Then check nothing of the template's identity is left:

```sh
grep -rn "toto-next-app-template\|Toto App\|TEMPLATE.md" . --exclude-dir=node_modules --exclude-dir=.next
```

The only acceptable hits are in files you are about to delete.

### 4. Delete `TEMPLATE.md`

It only describes how to start from the template.

### 5. Install

```sh
npm install
```

This creates `package-lock.json`. It **must** be committed: the Docker build installs from it with `npm ci`.

### 6. Check it works

Run, in this order, and fix any failure before going on:

```sh
npm run typecheck
npm test
npm run build
```

If a failure comes from the template itself (and not from your renaming), do **not** patch around it silently. Tell the user what fails and that it should be fixed in toto-ui's template.

Then start the app with `npm run dev` (in the background) and check that `http://localhost:3000` answers. Stop the dev server you started once checked.

Sign-in will not work until `.env.local` is filled in (see step 8): that is expected and not a failure of this step.

### 7. Create the git repository

```sh
git init -b main
git add -A
git commit -m "Created app from toto-ui next-app template"
```

Check that `.env.local`, `node_modules` and `.next` are **not** in the commit (the template's `.gitignore` covers them).

Do **not** create a GitHub repository or push without asking the user first: that is outward-facing. If they want it, use `gh repo create` with the visibility they choose.

### 8. Hand over to the user

Tell the user, briefly:

- Where the app is, and that typecheck, tests and build pass.
- What they must do themselves before sign-in works locally:
  1. `cp .env.example .env.local`
  2. Fill in `NEXT_PUBLIC_AUTH_API_ENDPOINT` (toto-ms-auth base URL) and `NEXT_PUBLIC_GOOGLE_CLIENT_ID`.
  3. Add `http://localhost:3000` to the authorized JavaScript origins of the Google OAuth client.
  4. `npm run dev`
- That deployment needs one-time setup in Google Cloud and GitHub, described in `DEPLOY.md`. Do not do this setup unless asked.
- That the app icon is still the placeholder, if they did not give one.
- Where to start building: `CLAUDE.md` in the app explains how to add a screen, a menu item and a backend API.

Never put real values for secrets, client IDs or endpoints into committed files. `NEXT_PUBLIC_*` values end up in the browser bundle: never use one for a secret.

---

## Acceptance Criteria

- [ ] The app is in the folder the user chose, and no existing file was overwritten
- [ ] `package.json`, `config/app.ts` and `CLAUDE.md` carry the new app's name and description; nothing still says `toto-next-app-template` or `Toto App`
- [ ] `TEMPLATE.md` is deleted
- [ ] `npm run typecheck`, `npm test` and `npm run build` pass
- [ ] The dev server answered on `http://localhost:3000`, and was stopped afterwards
- [ ] A git repo exists with one commit, including `package-lock.json` and excluding `.env.local`, `node_modules` and `.next`
- [ ] The user got the hand-over: env setup, `DEPLOY.md`, placeholder icon

**Red Flags:**
Any of these mean something is going wrong. Stop and rethink.
- You are adding pages, components or features the user did not ask for. This skill creates an empty skeleton only.
- You are about to write into a folder that already has files in it.
- You are patching template code to make the build pass, without telling the user.
- You are filling `.env.local` or `.env.example` with real values, or committing `.env.local`.
- You are creating a GitHub repo, pushing, or setting up Google Cloud without the user asking.
