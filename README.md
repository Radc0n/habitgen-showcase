<p align="center">
  <img src="assets/icon.png" width="96" alt="HabitGen app icon" />
</p>

<h1 align="center">HabitGen</h1>

<p align="center">
  Habit tracking and daily tasks in one calm surface — keep the chain going, one day at a time.
</p>

HabitGen, alışkanlık takibini ve günlük görevleri tek bir sakin arayüzde birleştiren bir üretkenlik uygulamasıdır. İşaretlenen her gün zincire yeni bir halka ekler; atlanan veya kaçırılan günler ise ceza yerine kaldığın yerden devam edebileceğin bir adım olarak ele alınır. Telefon ve masaüstünde çevrimdışı öncelikli çalışır, isteğe bağlı hesapla cihazlar arasında eşzamanlanır.

> **Note:** This is a public showcase repository containing only screenshots and project notes. The application source code is private.

## Screenshots

<p align="center">
  <img src="screenshots/01-today.png" width="220" alt="Today screen showing daily habits with inline 14-day chains and streak badges" />
  <img src="screenshots/02-chain.png" width="220" alt="Seasonal chain calendar showing monthly completion rings and unbroken chain links" />
  <img src="screenshots/03-todos.png" width="220" alt="Tasks screen with folder filters, priority checkboxes, and expanded subtasks" />
</p>

## Features

- **Daily habits with inline 14-day chains:** Schedule habits on chosen weekdays, break routines into sub-habits, filter by tags, and see a 14-day linked chain directly on every card.
- **Non-punitive streak tracking:** Skip days preserve active streaks without breaking momentum, habits can be paused indefinitely or until a date, and full completion days highlight the chain without noisy gamification.
- **Seasonal chain calendar and per-habit history:** View overall monthly consistency as joined chain links over four seasonal photo themes, or open any habit to inspect its individual streak, monthly rate, and done/skipped/missed history.
- **Folder-organized tasks:** Group todos into colored folders with a pinnable default folder, four priority levels, due dates, expandable inline subtasks, and deferred planned tasks that stay hidden until their start date.
- **Offline-first guest mode and optional cloud sync:** Use the full app locally with no account required, or sign in to sync across devices with a guided flow to move local guest records into an account.
- **Friends and shared challenges:** Set up a username profile, connect with friends via search or invite links, and run group habit challenges that mirror into personal daily lists with server-enforced edit windows.
- **Multilingual UI and deliberate themes:** Localized in Turkish, English, German, Spanish, and Italian, with tailored light and dark themes built around Plus Jakarta Sans and Inter.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Core | Expo `~54.0.36`, React Native `0.81.5`, React `19.1.0`, TypeScript `~5.9.2` |
| Navigation & Styling | Expo Router `~6.0.24`, NativeWind `^4.2.5`, Tailwind CSS `^3.4.19`, Reanimated `~4.1.1` |
| Local State & Sync | Legend-State `^3.0.0-beta.47`, AsyncStorage `2.2.0` |
| Backend | Supabase (`@supabase/supabase-js` `^2.108.1` — PostgreSQL, Auth, Realtime, RLS) |
| Validation & Dates | Zod `^4.4.3`, React Hook Form `^7.78.0`, date-fns `^4.4.0` |
| Lists & Graphics | FlashList `2.0.2`, react-native-svg `15.12.1`, expo-blur `~15.0.8` |
| Desktop Shell | Electron `^43.1.0`, electron-builder `^26.15.3` |

## How It Works

```mermaid
flowchart LR
  UI["Mobile & Electron UI"] --> Store["Legend-State Observables"]
  Store <--> Local["AsyncStorage Cache (Guest & Offline)"]
  Store <--> Sync["Sync Engine & 30s Reconciler"]
  Sync <--> DB["Supabase PostgreSQL (RLS + Realtime)"]
```

### Offline-First Sync and Conflict Convergence

Every data collection (`habits`, `sub_habits`, `habit_logs`, `todo_folders`, `todos`, `sub_tasks`) is backed by a Legend-State observable persisted to AsyncStorage, keeping reads and writes synchronous in both guest and signed-in modes. Habit check-offs generate deterministic IDs from `(habit, date, kind)` paired with natural-key conflict resolution and soft-deletes (`deleted = true`), so concurrent toggles from a phone and desktop converge without duplicate-key collisions.

On sign-in, full remote pulls keep local guest rows intact as placeholders until the user explicitly chooses whether to merge them into the account. On sign-out or account deletion, a custom resettable persistence adapter drops both AsyncStorage keys and the plugin's in-memory mirror so cached account data cannot leak into a subsequent session.

### Self-Healing Reconciliation Over Realtime

Realtime subscriptions alone are not reliable across OS sleep, network changes, or long-lived desktop windows because dropped channels can stop delivering updates silently. HabitGen treats Supabase Realtime strictly as a latency hint and runs a dedicated sync lifecycle that triggers throttled incremental pulls (`changesSince: 'last-sync'`) on app foreground, window focus, network reconnect, and a 30-second reconciliation timer.

### Pure Streak Logic and Shared Mobile/Desktop Shell

All schedule, streak, chain-link, and monthly completion rules live in pure, unit-tested TypeScript modules decoupled from UI state. Skipped days remain invisible during streak walks, unscheduled weekdays bridge chains without inflating counts, and back-dated `created_at` timestamps ensure historical completion rates include habits that were missed rather than only those with logs.

The macOS and Windows desktop builds reuse the same React Native screens via Expo's static web export hosted inside Electron. A custom privileged `app://` protocol maps font and asset MIME types explicitly so bundled vector icon fonts render cleanly and falls back client routes to `index.html` for Expo Router, while the tab layout switches from a bottom bar on phones to a fixed sidebar on wide viewports.

## Development

- **Started:** 12 June 2026 (following an earlier Flutter prototype started on 24 July 2025)
- **Platforms:** iOS, Android, macOS, Windows, Web
- **Status:** In active development, not publicly released yet

---

© 2026 Alp. All rights reserved.
