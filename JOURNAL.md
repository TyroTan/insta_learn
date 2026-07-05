# Project Journal

A running, prose changelog of how this project came to be and how it evolves — decisions, diagnoses, and fixes, distilled. Not a substitute for the code; when this drifts from the authoritative source, trust the code and correct the entry.

Format: newest entries at the top. Each entry is dated, states what happened and *why*, and points at the files that hold the truth.

---

## 2026-07-05 — Renamed to `insta_learn`, wired to GitHub, first push

**What changed.** Renamed the project from `my-app` to **`insta_learn`**: the directory (`/Users/tyrohunt/upwork/my-app` → `/Users/tyrohunt/upwork/insta_learn`), `package.json` → `name`, and `app.json` → `name` + `slug`. Left `app.json` → `scheme` as `myapp` (deep-link scheme; not touched to avoid breaking any existing links — change later if desired). `expo config` accepted the `insta_learn` slug (underscores are allowed).

**Gate before pushing.** Re-verified on the simulator from the new path *before* committing: dev server up (Node 24.11.1), manifest HTTP 200, iOS bundle built (~1477 modules), and the Home screen ("Welcome to Expo") rendered in the iPhone 16 Pro sim with the Home/Explore tab bar. Only then did we push.

**Git.** No remote existed. Added `origin` = `git@github.com:TyroTan/insta_learn.git`, folded the working-tree changes (this rename + the onboarding docs) into a single initial commit messaged **`init`**, and pushed `main`.

---

## 2026-07-05 — Fixed: "can't start it" was a stale Expo auth session (iOS sim)

**The real root cause.** The genesis entry (below) was right that bundling/config were healthy, but the Node-26 hypothesis was a red herring. The actual failure only surfaced when running on the iOS simulator in Expo Go:

- Expo Go showed **"There was a problem running the requested project — HTTP response error 500: `UnexpectedServerData: Unexpected server error: No returned query result`."**
- The dev server's **manifest endpoint** (`GET /` with `Expo-Platform: ios`) returned **HTTP 500**, even though every *bundle* endpoint returned 200. Metro was fine; manifest *serving* was not.
- Stack trace pinned it exactly: `ExpoGoManifestHandlerMiddleware._resolveProjectSettingsAsync` → `getUserAsync` → `UserQuery.currentUserAsync` (a GraphQL call to `api.expo.dev`) → threw in `@expo/cli/.../graphql/client.js`.

Serving the Expo Go manifest resolves the **logged-in Expo account** on every launch. There was a stored session for user `tan_tyro` (a `sessionSecret` in `~/.expo/state.json`) that had gone stale; the `currentUserAsync` query returned an empty result, and this `@expo/cli` version *throws* on that instead of treating it as logged-out. `api.expo.dev` itself was reachable (HTTP 200), so it was not a network problem. `expo whoami` reproduced the same throw in isolation.

**The fix.** `npx expo logout` — cleared the stale session. You don't need to be logged in for local Expo Go development; the manifest handler then skips the user lookup. Immediately after, the manifest returned **HTTP 200**, Expo Go loaded the project, the iOS bundle built (1666 modules), and the Home screen ("Welcome to Expo") rendered in the iPhone 16 Pro simulator (iOS 18.3, Xcode 16.2). Reversible with `npx expo login` if account features (EAS) are needed later.

**Also done along the way.** Moved off system **Node 26** onto **Node 24.11.1** LTS via `nvm use 24 && nvm alias default 24` (Node 26 is ahead of SDK 57's supported 20/22/24 matrix). This wasn't the cause, but it keeps us on a tested runtime.

**If it recurs:** re-check `npx expo whoami`; if it throws `UnexpectedServerData`, `npx expo logout` again (or delete the `auth` block from `~/.expo/state.json`).

---

## 2026-07-05 — Genesis & first health check

**How it started.** Scaffolded from the current `create-expo-app` starter on **Expo SDK 57** — the redesigned template with an animated splash overlay, native bottom tabs, and light/dark theming. Single "Initial commit" (`583af01`) on `main`. It's a universal app (iOS/Android/web static) built for the New Architecture, with React Compiler turned on (`app.json` → `experiments.reactCompiler`).

The shape worth remembering: routes live under **`src/app`** (not the repo root) via `expo-router`, the entry is `expo-router/entry` (`package.json` → `main`), and there is deliberately **no `babel.config.js` or `metro.config.js`** — `babel-preset-expo@57` auto-wires the `react-native-worklets` plugin that Reanimated 4 needs. Styling is plain `StyleSheet` plus a `Colors` palette in `src/constants/theme.ts`; the web build additionally pulls `src/global.css` (side-effect import). No NativeWind.

**Why we looked.** Reported symptom: "can't start it." Ran the toolchain end-to-end to find the failure.

**What we found — it starts.** Every automated angle passed on this machine and Node:
- `expo-doctor` → 20/20, no issues.
- `expo config` → valid.
- Web dev server boots; `GET /` returns 200 and the entry bundles (1293 modules).
- iOS bundle builds (1696 modules, ~8.9 MB, worklets transformed — 612 worklet factories in output).
- Full production web export renders **all four routes** (`/`, `/explore`, `/_sitemap`, `/+not-found`) with no errors.
- Default port 8081 is free; no stray Metro processes.

Along the way we ruled out the usual "bundles but crashes" suspects: the `_layout.tsx` imports (`ThemeProvider`/`DarkTheme`/`DefaultTheme`) **are** valid — `expo-router` re-exports them from `build/exports.js` (vendored react-navigation), so no missing-export runtime crash. Reanimated's babel plugin **is** applied. `@expo/ui` and `expo-glass-effect` are in `package.json` but imported nowhere, so they can't be crashing anything.

**Prime suspect for the user's failure: Node version.** The machine runs **Node v26.0.0**, which is ahead of SDK 57's tested LTS range (20/22/24). Headless bundling tolerates it, but the interactive `expo start` surface (raw-mode TTY, file watchers) is the most fragile and the most likely to misbehave on an out-of-matrix runtime. No fix applied yet — recommendation on the table is to switch to Node 24 LTS (e.g. via `nvm`) and, if a start still hangs, clear the Metro cache with `npx expo start -c`.

**Status:** no code change made. The app is healthy from the build's perspective; the open question is the user's exact runtime error, which we could not reproduce. Next entry should record either the Node switch result or the precise error message if it persists.

---

<!-- Template for future entries — copy above this line:

## YYYY-MM-DD — <short title>

**Context:** what prompted this (issue, request, observation).
**Change:** what we actually did, and the files that now hold the truth (`path:line`).
**Why:** the reasoning, so a later reader doesn't undo it blindly.
**Verification:** how we confirmed it works (command + result).
**Follow-ups:** anything deferred.

-->
