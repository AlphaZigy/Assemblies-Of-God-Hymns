<div align="center">

<img src="docs/banner.png" alt="AOG Hymns — the Assemblies of God Zimbabwe hymnal" width="100%" />

<h3>The Assemblies of God Zimbabwe hymnal, in your pocket.</h3>

<p>Built to be read in a pew in poor light — and to work with no signal at all.</p>

<p>
  <a href="https://github.com/AlphaZigy/Assemblies-Of-God-Hymns/actions/workflows/ci.yml"><img src="https://github.com/AlphaZigy/Assemblies-Of-God-Hymns/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status" /></a>
  <img src="https://img.shields.io/badge/Android%20%C2%B7%20iOS-762006?style=flat&logo=android&logoColor=white" alt="Android and iOS" />
  <img src="https://img.shields.io/badge/Expo%20SDK-58-1C1917?style=flat&logo=expo&logoColor=white" alt="Expo SDK 58" />
  <img src="https://img.shields.io/badge/React%20Native-0.88-1C1917?style=flat&logo=react&logoColor=61DAFB" alt="React Native 0.88" />
  <img src="https://img.shields.io/badge/TypeScript-strict-3178C6?style=flat&logo=typescript&logoColor=white" alt="TypeScript, strict" />
  <img src="https://img.shields.io/badge/works-offline-8E3316?style=flat" alt="Works offline" />
  <img src="https://img.shields.io/badge/WCAG-AA-8E3316?style=flat" alt="WCAG AA contrast" />
</p>

<p>
  <a href="#features"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#built-for-the-pew"><b>Design</b></a> &nbsp;·&nbsp;
  <a href="#getting-started"><b>Getting started</b></a> &nbsp;·&nbsp;
  <a href="#adding-or-correcting-a-hymn"><b>Correcting a hymn</b></a> &nbsp;·&nbsp;
  <a href="#architecture"><b>Architecture</b></a>
</p>

</div>

<br />

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Find any hymn in seconds</h4>
      Search by number, title or any line you remember. Accents don't matter —
      plain spelling finds the accented words. A <b>123</b> key switches to the
      number pad for when a hymn is announced.
    </td>
    <td width="50%" valign="top">
      <h4>Comfortable to read</h4>
      Four reading sizes on top of your phone's own text setting, light and dark
      themes, and the screen stays awake for the whole hymn.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>Turn the page your way</h4>
      Swipe to the next hymn, or use the Previous and Next buttons at the
      bottom — whichever suits the moment.
    </td>
    <td valign="top">
      <h4>Your favourites, one tap away</h4>
      Keep the hymns you sing most, newest first. Removed one by mistake?
      <b>Undo</b> brings it back.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h4>Share the words</h4>
      Send a whole hymn to someone, or copy it into a message or a service
      sheet.
    </td>
    <td valign="top">
      <h4>Help keep it right</h4>
      Spotted a wrong word? <b>Report a mistake</b> opens the correction form
      right inside the app, on the hymn you're reading.
    </td>
  </tr>
</table>

<div align="center">
  <sub>Free · No account · No adverts · 168 hymns and 2 mission songs in isiZulu, chiShona and English</sub>
</div>

<!--
  SCREENSHOTS — remove this comment line and the closing one below once the
  images are in docs/screenshots/ (see docs/screenshots/README.md for the list).

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/hymns.png" width="220" alt="The list of hymns" /><br /><sub><b>Hymns</b></sub></td>
    <td align="center"><img src="docs/screenshots/reader.png" width="220" alt="Reading a hymn" /><br /><sub><b>Reading a hymn</b></sub></td>
    <td align="center"><img src="docs/screenshots/reader-dark.png" width="220" alt="Reading a hymn in the dark theme" /><br /><sub><b>Dark theme</b></sub></td>
    <td align="center"><img src="docs/screenshots/more.png" width="220" alt="Share, copy and report options" /><br /><sub><b>Share, copy, report</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/search.png" width="220" alt="Searching by number" /><br /><sub><b>Search</b></sub></td>
    <td align="center"><img src="docs/screenshots/favourites.png" width="220" alt="Favourite hymns" /><br /><sub><b>Favourites</b></sub></td>
    <td align="center"><img src="docs/screenshots/settings.png" width="220" alt="Reading size and theme settings" /><br /><sub><b>Settings</b></sub></td>
    <td align="center"><img src="docs/screenshots/report.png" width="220" alt="Reporting a mistake in a hymn" /><br /><sub><b>Report a mistake</b></sub></td>
  </tr>
</table>

-->

## Built for the pew

Most of this app's decisions come from one picture: someone holding a phone in
one hand during a service, in a dim hall, often with their system text already
turned up.

| | |
| --- | --- |
| **Offline by design** | Every hymn ships inside the app. Only *Report a mistake* uses the network. |
| **Legible first** | Verse text follows the phone's text size with no cap, never drops below 16pt, and keeps lines to about 50 characters. |
| **Accessible** | TalkBack and VoiceOver labels on every control, 48dp touch targets, hymn changes announced, reduce-motion respected. |
| **Contrast you can count on** | Every colour pair the app draws is tested against WCAG AA (4.5:1) in both themes, on every pull request. |
| **Forgiving** | Destructive actions ask first; anything removed can be undone. |
| **Text you can trust** | The build refuses any hymn edit that would lose a single character, and CI checks the shipped database against the source. |

<br />

---

<div align="center">
  <h2>Developer guide</h2>
</div>

## Getting started

```bash
npm install
npm start
```

The hymnal database is committed, so a fresh clone runs without a generation
step. Building it requires FTS5 in Node's built-in SQLite, which arrived in
**Node 24** — checking the artifact in keeps that requirement on one developer
machine instead of putting it inside the release build, where an EAS builder
pinned to Node 22 failed on `no such module: fts5`.

## Scripts

| Command                   | What it does                                                     |
| ------------------------- | ---------------------------------------------------------------- |
| `npm start`               | Expo dev server                                                   |
| `npm run content:build`   | Parses `content/source/*` into a validated SQLite + FTS5 database |
| `npm run content:check`   | Fails if the committed database no longer matches the source      |
| `npm run assets:optimize` | Regenerates icons and splash from `design/source-emblem.png`      |
| `npm run verify`          | Typecheck, lint and test — what CI runs                           |

### Versions

`expo.version` in app.json is the one number to look at. Settings → About
shows it, and it moves on its own:

```bash
eas build --platform android --profile production       # Play Store AAB
eas build --platform android --profile production-apk   # APK
```

Both profiles have `autoIncrement: "version"` with `appVersionSource: local`,
so each run bumps the patch in app.json (1.0.4 → 1.0.5) before uploading.
Commit app.json afterwards. For a minor or major release, edit the number by
hand; the next build carries on from there. `development` and `preview` builds
leave it alone.

The store build number (`android.versionCode`, `ios.buildNumber`) is not kept
anywhere. `app.config.js` computes it from the version, carrying on from
versionCode 10 where EAS's own counter stopped — 1.0.1 → 11, 1.2.0 → 2010,
2.0.0 → 1000010 — so it rises with every build and cannot drift out of step.

## Architecture

```
app/                  routes only (expo-router); no business logic
  (tabs)/             Hymns · Mission Songs · Favourites · Settings
  song/[id].tsx       the reader
  search.tsx          full-screen search
  report.tsx          the correction form, in a WebView under the app's header
src/
  components/         presentational primitives, no data access
  features/           screen logic shared between routes
  lib/
    db/               content database, repository, FTS query building
    store/            zustand slices, persisted synchronously
    theme/            the single source of colour, spacing and type
    a11y/             reduce-motion, screen-reader, announcements
scripts/              build-time tooling (plain Node, no transpile step)
content/source/       the original hymn text — the input to content:build
```

### Content is data, not code

Hymns live in a SQLite database built from `content/source/`. The build script
splits each hymn into structured verses, and **fails the build** if it cannot
classify a line or if a single character of hymn text would be lost. That check
runs in CI.

Structured verses are what make the rest work: verse-level selection and copy,
distinct chorus styling, per-hymn language tags, and FTS5 search that folds
diacritics — so a query typed on a plain keyboard finds accented text.

### Adding or correcting a hymn

1. Edit `content/source/HymnsData.ts` or `content/source/MissionSongsData.ts`.
   Verse numbers may be written `1.` or `1<tab>`; both are understood.
2. `npm run content:build` — it will refuse anything it cannot parse cleanly.
3. Commit `assets/content/hymnal.db` and `src/lib/db/content-version.ts`
   alongside the source change.

That is the whole procedure. The build writes a hash of the parsed content into
`content-version.ts`, and the app re-copies the bundled hymnal whenever that
value differs from the one on the device — so there is no version constant to
remember to bump. `content:check` fails the build if the committed database and
the source have drifted apart, which is what stops a forgotten step in 2 from
shipping the old text silently.

The build is idempotent: if the content hash is unchanged it leaves the database
alone rather than rewriting 400 KB with a new build date. `--force` overrides.

User data lives in a separate database (`user.db`), so replacing the hymnal
never touches anyone's favourites.

### Where corrections come from

Readers report mistakes from inside the app: **More → Report a mistake** in the
reader, or Settings → About. Both open the correction form from aogzim.org.zw
on the app's own *Report a mistake* screen (`app/report.tsx`) — a WebView under
the app's header, deep-linked to the hymn being read
(`/hymnal/corrections/<collection>/<number>`).

**The hymnal itself stays offline.** That screen is the only thing in the app
that uses the network; without a signal it says so in plain words and offers
*Try again*. Only https pages on aogzim.org.zw load inside it — any other link
the form contains opens in the phone's browser. `__tests__/corrections.test.ts`
pins both the URL shape and that rule.

Corrections arrive in the site's Django admin, where they are reviewed against
the current wording and approved. `python manage.py export_corrections` in
`aogzim_backend` then prints the corrected verses ready to paste into
`content/source/HymnsData.ts` — from there it is the procedure above. Nothing
rewrites the source automatically.

## Typography

Running text — verses, list rows, body copy — uses the **platform font**.
Titles, buttons and hymn numbers use **Poppins Bold**, and the few display
moments use **Poppins Black**.

Both shipped faces are *static*. Variable TTFs (an earlier version used Outfit
and Oswald) are deliberately avoided: Android does not reliably resolve their
weight axis and renders towards the thin end, which is what made verse text hard
to read on a light background. For the same reason nothing in the app sets
`fontWeight` — emphasis is chosen by family. `__tests__/a11y.test.ts` fails if a
variable font is loaded again.

## Accessibility

These are contracts, not aspirations — the contrast ones are asserted in
`__tests__/theme.test.ts` and run on every pull request.

- Body text meets 4.5:1 in both themes; the accent is legible as text on every
  ground it is used on.
- Verse text follows the OS font size with no cap. Interface text is capped at
  1.6× so a very large system setting cannot destroy the layout.
- Moving between hymns works by swipe and by **Previous/Next** buttons, so it
  never depends on a gesture. (Custom screen-reader increment/decrement actions
  were tried and removed: they have to sit on the pager container, which must
  stay non-accessible for the verses inside it to be readable, so no screen
  reader could focus them.)
- Hymn changes are announced.
- Reduce-motion turns the page slide into a cut.
- Every interactive element is at least 48×48 — the Material minimum that
  Google's Accessibility Scanner enforces in the Play Console pre-launch report
  — and carries a label, which the shared `Touchable` makes a required prop.
- Pressing back on the first tab asks before closing the app.

## Interaction

- **Search is the icon in each list's header.** Inside it, a **123** toggle
  switches to the number keypad. In the reader, Previous · Favourite · More ·
  Next share the bottom bar.
- **Headers carry the brand tint**; hymn numbers in the lists are plain accent
  numerals with no fill behind them. The reader's header stays flat so the
  hymn is the only thing on the page.
- **Secondary actions are one tap away, not on screen.** Share, Copy and
  Report a mistake live in the reader's **More** sheet.
- **Every action that has no visible result confirms itself** with a snackbar
  (copying a hymn). Anything that removes something can be taken back: clearing
  favourites asks first *and* offers Undo; un-favouriting and clearing search
  history offer Undo.
- **Selection is never colour alone.** Chosen settings carry a tick; the active
  tab has an indicator pill.
- **Running text is 16pt or more**, and the hymn column is capped at about 50
  characters a line, measured in ems so it holds as the text grows.

`__tests__/a11y.test.ts` checks what can be decided from source: contrast for
every foreground/background pair the UI actually renders, the touch-target
minimum, mandatory labels, and that no icon is declared but unused. It does not
replace testing with TalkBack and VoiceOver on a device.

## Security

Signing credentials must never enter this repository. `.gitignore` blocks
`credentials.json`, `*.jks`, `*.keystore` and friends. Use EAS-managed
credentials so secrets stay in Expo's store.

---

<div align="center">

<img src="assets/brand-mark.png" width="40" alt="" />

<sub><b>AOG Hymns</b> — made for the congregations of the Assemblies of God Zimbabwe.</sub><br />
<sub>Hymn texts are reproduced for use in worship. Found a mistake? Report it from inside the app.</sub>

</div>
