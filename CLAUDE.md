@AGENTS.md

# insta_learn — project onboarding

A fresh **Expo SDK 57** app (formerly scaffolded as `my-app`) scaffolded from the current `create-expo-app` starter (the redesigned "Expo starter" template with animated splash, native tabs, and light/dark theming). Universal: iOS, Android, and web (static output).

> ⚠️ Expo 57 changed a lot. Always confirm APIs against the versioned docs at
> https://docs.expo.dev/versions/v57.0.0/ before writing code (see AGENTS.md).

## Stack

| Area | Choice | Notes |
|------|--------|-------|
| Framework | Expo SDK `~57.0.2` | New Architecture only |
| Router | `expo-router` `~57.0.3` | File-based, root is **`src/app`** |
| React / RN | React `19.2.3` / RN `0.86.0` | React Compiler **enabled** (`app.json` → `experiments.reactCompiler`) |
| Language | TypeScript `~6.0.3`, strict | Path alias `@/*` → `src/*`, `@/assets/*` → `assets/*` |
| Animation | `react-native-reanimated` `4.5` + `react-native-worklets` `0.10` | Worklets babel plugin auto-wired by `babel-preset-expo` (no `babel.config.js` needed) |
| Styling | Plain `StyleSheet` + a `Colors` palette; web uses CSS modules + `src/global.css` | **No NativeWind/Tailwind.** `global.css` is imported for its side effect from `src/constants/theme.ts` |
| Package manager | npm (`package-lock.json`) | |

## Commands

```bash
npm start          # expo start (dev server, interactive)
npm run ios        # expo start --ios
npm run android    # expo start --android
npm run web        # expo start --web
npm run lint       # expo lint
npm run reset-project   # moves src/ + scripts/ to example/ and scaffolds a blank src/app
```

Clear a stuck Metro cache with `npx expo start -c`.

## Layout

```
src/
  app/              # expo-router routes (file = route)
    _layout.tsx     # root layout: ThemeProvider (from expo-router) + AnimatedSplashOverlay + AppTabs
    index.tsx       # "/"  Home screen
    explore.tsx     # "/explore"
  components/       # UI; note platform variants: app-tabs.tsx (native) vs app-tabs.web.tsx (web)
  constants/theme.ts  # Colors, Fonts, Spacing, layout constants; imports global.css
  hooks/            # use-color-scheme(.web), use-theme
  global.css        # web-only global styles (side-effect import)
assets/
  images/           # icons, splash, tab icons
  expo.icon/        # iOS Icon Composer bundle (referenced as ios.icon in app.json)
app.json            # Expo config (plugins: expo-router, expo-splash-screen)
```

## Conventions & gotchas

- **Platform-specific files**: Metro picks `*.web.tsx` on web, base file elsewhere. `app-tabs` uses native `NativeTabs` (`expo-router/unstable-native-tabs`) on native and a custom `expo-router/ui` `Tabs` on web. Keep both in sync when changing tabs.
- **Theme colors** live in `src/constants/theme.ts` (`Colors.light` / `Colors.dark`), consumed via `useColorScheme()`. `ThemeProvider`, `DarkTheme`, `DefaultTheme` are re-exported by `expo-router` (not imported from `@react-navigation/native`, which is only vendored transitively).
- **Runtime target**: no `expo-dev-client` installed → intended to run in **Expo Go** or a standard dev server. `@expo/ui` and `expo-glass-effect` are listed in `package.json` but **not imported anywhere** yet — treat as available-but-unused.
- **Node**: use **Node 24 LTS** (`nvm use 24`; it's the nvm default). Avoid system Node 26 — it's ahead of SDK 57's supported matrix (20/22/24).
- **Expo auth / "can't start" on device**: if Expo Go shows `HTTP 500 … UnexpectedServerData: No returned query result`, a stale login session is breaking manifest serving. Fix: `npx expo whoami` → if it throws, `npx expo logout`. You do **not** need to be logged in for local Expo Go dev. (See JOURNAL.md, 2026-07-05.)

## Health check (verified 2026-07-05)

`expo-doctor` 20/20 · web + iOS bundles clean · full web export renders all routes · **runs in the iOS simulator (Expo Go, iPhone 16 Pro / iOS 18.3)** after clearing a stale Expo session. See `JOURNAL.md` for the diagnosis log.
