---
name: create-toto-app
description: Creates a new, empty but working Toto web app (Next.js, toto-design, Google sign-in, deployment to Cloud Run and GKE) from the toto-ui next-app template, and opens the issues on toto-terra and toto-terra-gke for its infrastructure. Use when the user wants to start a new Toto app or scaffold a new Toto frontend.
---

# Create Toto App

This skill creates the skeleton of a new Toto web app from the template in `nicolasances/toto-ui`, at `templates/next-app`.

The result is an **empty but working** app: it installs, builds, typechecks, passes its tests and runs locally. It has the side menu, a home page, a settings page, Google sign-in through toto-ms-auth, error pages, the PWA manifest, a health check, and the GitHub Actions workflows to deploy to Cloud Run and GKE.

The app's infrastructure does not live in the app: it lives in `nicolasances/toto-terra` (GCP project and GitHub environments) and `nicolasances/toto-terra-gke` (GKE hostname and workloads). The template ships the Terraform for both in `terraform/`. This skill fills it in for the new app and opens **one issue on each repo** with what must be added there. It does **not** change or apply those repos.

The skill does **not** build any feature of the app. Once the skeleton works, the user builds on it (for example with the `implement` or `frontend-development` skills).

---

## Before Starting

Ask the user for anything below they have not already given. Suggest defaults, derived from the app name, so they can just confirm. Ask everything in **one** round.

| Input | Example | Used for |
|---|---|---|
| **Folder** | `~/dev/repos/toto-react-budget` | Where the app is created. Must not exist, or be empty. |
| **Package name** | `toto-react-budget` | `name` in `package.json`. Lowercase letters, digits and dashes, starting with a letter. Names the image, the Artifact Registry repo, the Cloud Run service and the GKE Deployment. Replaces `toto-react-xxx` in the Terraform. Default: the folder name. |
| **App name** | `Toto Budget` | `APP_NAME`: shown in the side menu, browser tab and installed app. Replaces `Toto React XXX` in the Terraform. |
| **Short name** | `Budget` | `APP_SHORT_NAME`: shown under the icon on a phone. About 12 characters max. Default: the app name if short enough. |
| **Description** | `Tracks monthly spending.` | `APP_DESCRIPTION` and the first line of `CLAUDE.md`. One sentence. |
| **Subdomain** | `budget` | Replaces `xxx` in the Terraform. The app is served on `budget.dev.dr.<domain>` (dev) and `budget.dr.<domain>` (prod). Lowercase letters, digits and dashes. Default: the package name without its `toto-react-` or `toto-` prefix. |
| **GitHub repository** | `nicolasances/toto-react-budget` | The app's repo. toto-terra creates its GitHub environments, so the repo must exist before toto-terra is applied. Default: `nicolasances/<package name>`. Also ask whether to **create it now** (and if so, public or private). |
| **Deploy to** | `both` | `both` (default), `cloudrun` or `gke`. See "Only one of Cloud Run or GKE" in the template's `DEPLOY.md`. |

Checks before going on:

- If the target folder exists and is **not** empty, stop and ask the user. Never overwrite or delete existing files.
- If deploying to Cloud Run: the package name is the Cloud Run service account's `account_id`, which must be **6 to 30 characters**. If it is longer, agree a shorter `account_id` with the user.
- Check that `gh auth status` works: the skill needs it to open the issues (and create the repo).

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

Read `TEMPLATE.md` and `DEPLOY.md` in the copied folder, and the header of each file in `terraform/`. They are the source of truth on what to rename and where each Terraform file goes. If they say something this skill does not cover, or contradicts it (the template may have changed), follow the template and tell the user.

### 3. Rename the app's placeholders

| File | Change |
|---|---|
| `package.json` | `name` → the package name. `version` → `0.1.0`. |
| `config/app.ts` | `APP_NAME`, `APP_SHORT_NAME`, `APP_DESCRIPTION`. `APP_VERSION` → `'0.1.0'`. In the comment on `APP_NAME`, drop the reference to `TEMPLATE.md` (it gets deleted). |
| `CLAUDE.md` | The first line under the title (`A Toto web app: ...`): say what this app is, using the description, and keep the stack (`Next.js (App Router), React, Tailwind, built on the Toto design system`). |

Leave `public/app-icon.svg` as it is, unless the user gave an icon. Tell the user it is still the placeholder icon.

### 4. Fill in the Terraform

In each file of `terraform/`, replace the placeholders **in this order**, or the app's name gets the subdomain in it:

1. `Toto React XXX` → the app name (free text in descriptions and display names)
2. `toto-react-xxx` → the package name
3. `toto_react_xxx` → the package name with `_` instead of `-`
4. `xxx` → the subdomain
5. Any `XXX` left → the app name

Then:

- In the toto-terra file, set `local.<package_name>_repo` to the repo's **name** (without the owner), if it differs from the package name.
- If the Cloud Run `account_id` must be shorter (see "Before Starting"), set it.
- Rename the files to their names in the target repos, as their headers say: `<package name>.tf` (toto-terra), `<package name>-hostname.tf` (toto-terra-gke `cluster/`), `<package name>.tf` (toto-terra-gke `workloads/`).

If the app deploys to **only one** of Cloud Run or GKE, apply the changes listed under "Only one of Cloud Run or GKE" in `DEPLOY.md`, both to `.github/workflows/deploy.yml` and to the Terraform. With `cloudrun` only, there is no toto-terra-gke issue.

Check nothing of the template's identity is left anywhere:

```sh
grep -rni "toto-next-app-template\|Toto App\|xxx" . --exclude-dir=node_modules --exclude-dir=.next
```

The only acceptable hits are in `TEMPLATE.md` (about to be deleted) and the generic explanations in `DEPLOY.md`. Read each remaining hit: don't dismiss one without looking.

### 5. Delete `TEMPLATE.md`

It only describes how to start from the template.

### 6. Install

```sh
npm install
```

This creates `package-lock.json`. It **must** be committed: the Docker build installs from it with `npm ci`.

### 7. Check it works

Run, in this order, and fix any failure before going on:

```sh
npm run typecheck
npm test
npm run build
```

If a failure comes from the template itself (and not from your renaming), do **not** patch around it silently. Tell the user what fails and that it should be fixed in toto-ui's template.

Then start the app with `npm run dev` (in the background) and check that `http://localhost:3000` answers and that `http://localhost:3000/api/health` returns `{"status":"ok"}`. Stop the dev server you started once checked.

Sign-in will not work until `.env.local` is filled in (see step 11): that is expected and not a failure of this step.

### 8. Create the app's GitHub repository (if the user asked for it)

Only if the user said so in "Before Starting":

```sh
gh repo create <owner>/<repo> --<public|private>
```

Do not push yet: that happens in step 10, after the first commit.

### 9. Open the infrastructure issues

Open one issue on `nicolasances/toto-terra` and, unless the app deploys to Cloud Run only, one on `nicolasances/toto-terra-gke`. Write each body to a file in the scratchpad and use `gh issue create --repo <repo> --title <title> --body-file <file>`.

Before creating them, read the bodies once more: they go to another repo, so they must contain **no secret** and nothing that is not in the filled-in Terraform files or the inputs above. The Terraform only references secrets through Terraform resources and variables: never paste a real key, client ID or token.

**toto-terra issue**

- Title: `Add <package name>`
- Body:
  - One line: what the app is (the description) and its GitHub repository.
  - The file to add: `<package name>.tf`, at the root of toto-terra, in full, in an ` ```hcl ` block.
  - What it creates, per environment (dev and prod): the Artifact Registry repo (readable by the GKE nodes), the GitHub environment with its secrets and variables, and (if on Cloud Run) the service account Cloud Run runs the app as. Take this from `DEPLOY.md`.
  - Prerequisite: the GitHub repository must exist before this is applied.
  - How to apply: once for dev and once for prod.
  - What is left by hand after applying: add the app's URLs (the GKE hostnames `<sub>.dev.dr.<domain>` and `<sub>.dr.<domain>`, and the Cloud Run URLs) to the authorized JavaScript origins of the Google OAuth client.
  - If there is a toto-terra-gke issue: that it must be applied before it.

**toto-terra-gke issue**

- Title: `Add <package name>`
- Body:
  - One line: what the app is and its GitHub repository, and a link to the toto-terra issue (apply that one first).
  - The two files to add, each in full in an ` ```hcl ` block:
    - `cluster/<package name>-hostname.tf`: the app's hostname (DNS record, managed certificate, certificate map entry).
    - `workloads/<package name>.tf`: in the `dev` and `prod` namespaces, the Deployment, Service, HTTPRoute and health check on `/api/health`.
  - The order, from "First deploy" in `DEPLOY.md`:
    1. Apply `cluster/` (the certificate can take a while to become active).
    2. Wait until the app's CI has pushed its first image (a push to `dev`, and for prod to `main`). That run's "Deploy to GKE" step fails, as expected: the Deployment does not exist yet.
    3. Set `TF_VAR_<package_name>_image_tag` to the tag CI pushed (`<version>-<short sha>`, e.g. `{"dev":"0.1.0-1a2b3c4","prod":"0.1.0-1a2b3c4"}`) and apply `workloads/`.
    4. Re-run the failed job of the app's CI. From then on CI deploys every image.

Check each issue was created (`gh issue view <url>`) and keep the URLs for the hand-over.

If the user declined the issues, or `gh` cannot create them, keep `terraform/` in the app, skip step 10's deletion of it, and tell the user.

### 10. Remove `terraform/` and create the git repository

Once the issues exist, the Terraform lives in the issues and, later, in toto-terra and toto-terra-gke: delete `terraform/` from the app, as `TEMPLATE.md` says.

```sh
git init -b main
git add -A
git commit -m "Created app from toto-ui next-app template"
```

Check that `.env.local`, `node_modules` and `.next` are **not** in the commit (the template's `.gitignore` covers them).

If you created the GitHub repository in step 8, add it as `origin` and push `main`:

```sh
git remote add origin git@github.com:<owner>/<repo>.git
git push -u origin main
```

Pushing `main` starts `release-prod.yml`. It **fails** until toto-terra is applied (the `prod` environment and its secrets do not exist yet): tell the user that this first failure is expected. Do **not** push `dev` or any other branch: the user does that when the infrastructure is ready (see the toto-terra-gke issue). If the user did not ask for the repo to be created, do not push anywhere.

### 11. Hand over to the user

Tell the user, briefly:

- Where the app is, and that typecheck, tests and build pass.
- The URLs of the issues created, and of the GitHub repo if created.
- To run the app locally with sign-in:
  1. `cp .env.example .env.local`
  2. Fill in `NEXT_PUBLIC_AUTH_API_ENDPOINT` (toto-ms-auth base URL) and `NEXT_PUBLIC_GOOGLE_CLIENT_ID`.
  3. Add `http://localhost:3000` to the authorized JavaScript origins of the Google OAuth client.
  4. `npm run dev`
- The order to get it deployed: toto-terra issue → toto-terra-gke `cluster/` → first push to `dev` → toto-terra-gke `workloads/` → re-run the failed job. Plus the OAuth origins for the deployed URLs.
- That the app icon is still the placeholder, if they did not give one.
- Where to start building: `CLAUDE.md` in the app explains how to add a screen, a menu item and a backend API. When they add an API, its variable also goes in the app's toto-terra file (see "Configuration" in `DEPLOY.md`).

Never put real values for secrets, client IDs or endpoints into committed files. `NEXT_PUBLIC_*` values end up in the browser bundle: never use one for a secret.

---

## Acceptance Criteria

- [ ] The app is in the folder the user chose, and no existing file was overwritten
- [ ] `package.json`, `config/app.ts` and `CLAUDE.md` carry the new app's name and description
- [ ] No `toto-next-app-template`, `Toto App` or `xxx` placeholder is left, in the app or in the Terraform put in the issues
- [ ] `TEMPLATE.md` is deleted
- [ ] `npm run typecheck`, `npm test` and `npm run build` pass
- [ ] The dev server answered on `/` and `/api/health`, and was stopped afterwards
- [ ] An issue on toto-terra holds the app's filled-in toto-terra file, with what it creates, its prerequisite and how to apply it
- [ ] Unless Cloud Run only: an issue on toto-terra-gke holds both filled-in files, links to the toto-terra issue, and gives the first-deploy order
- [ ] `terraform/` is deleted from the app once the issues exist
- [ ] A git repo exists with one commit, including `package-lock.json` and excluding `.env.local`, `node_modules` and `.next`
- [ ] The user got the hand-over: issue URLs, env setup, deploy order, placeholder icon

**Red Flags:**
Any of these mean something is going wrong. Stop and rethink.
- You are adding pages, components or features the user did not ask for. This skill creates an empty skeleton only.
- You are about to write into a folder that already has files in it.
- You are patching template code to make the build pass, without telling the user.
- You replaced `xxx` before `toto-react-xxx`, and the package name now has the subdomain in it.
- You are cloning, changing, committing to or applying toto-terra or toto-terra-gke. This skill only opens issues on them.
- An issue body has a real secret, key, token or client ID in it.
- You are filling `.env.local` or `.env.example` with real values, or committing `.env.local`.
- You are pushing a branch other than `main`, or pushing at all without the user having asked for the repo to be created.
