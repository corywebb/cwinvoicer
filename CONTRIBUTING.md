# Contributing

CW Invoicer is a small, local invoicing app for macOS, with a Windows desktop build. Keep contributions focused and easy to run.

## Work in a disposable workspace

The app requires Node.js 22 or newer. CI tests Node.js 22 and 24.

```sh
git clone https://github.com/YOUR-USERNAME/cwinvoicer.git
cd cwinvoicer
git remote add upstream https://github.com/corywebb/cwinvoicer.git
git switch -c your-change
npm ci
npm test
npm run demo
```

`npm test` and `npm run demo` build first, so both need the TypeScript build tools from `npm ci`.
Neither uses Electron; `ELECTRON_SKIP_BINARY_DOWNLOAD=1 npm ci` skips its download, as CI does.
The demo prints its local URL and creates fictional clients and work in a new temporary directory.
Stopping it with Ctrl+C discards the demo data. It never reads the desktop app's configuration.
An abrupt termination such as `kill -9` can leave the temporary directory behind.

For Electron development, run `npm run app` on macOS after a full `npm ci`. **Normal desktop and
browser modes share your configured business data.** Set `CWINVOICER_DATA` to a separate
folder when testing changes against either mode. Use only one app process per data folder.

## Keep the architecture small

- Preserve the dependency-free Node server (`src/server/`). Everything is TypeScript: esbuild bundles the UI (`src/client/`, no framework) and compiles the server and Electron code file for file into `out/`.
- Put shared rules in `src/shared/` (`lines.ts`, `ledger.ts`, record types in `types.ts`); the server and browser both use them.
- Keep invoice HTML in `src/server/invoice-template.ts` so preview, print and PDF stay consistent.
- Avoid changing existing invoice totals, saved schemas or numbering as a side effect of presentation work.
- Use fictional data and `example.com` addresses in screenshots and fixtures.

## Validate a change

```sh
npm run typecheck   # browser and Node/Electron code
npm test            # builds first
# after npm ci:
npm run dist       # macOS only: .app and .dmg
npm run dist:win   # macOS or Windows: x64 NSIS installer
```

The Node tests exercise rates, line grouping, escaping, and the invoice lifecycle through HTTP.
CI runs them on Node 22 and 24. It does not build, sign or notarize the desktop apps, and it doesn't run on Windows.

For UI changes, use `npm run demo` and check:

1. Desktop layout at 1440 × 1000 and narrow browser layout at 390 × 844.
2. Each navigation section, table scrolling, visible keyboard focus and invoice links.
3. A modal using Tab, Shift+Tab, Escape, invalid input and a successful save.
4. Invoice preview in both formats; navigate away while a preview is pending.
5. Create an invoice, mark it paid, mark it unpaid, then delete it and verify its work is unbilled again.
6. For desktop-specific changes, native menus, shortcuts, printing and PDF export in Electron.

Capture updated images only after checking the actual rendered screens. See
[the visual guide](docs/visual-guide.md) for screenshot sources and diagram maintenance.

## Send a pull request

Push a topic branch to your fork and open a PR against `corywebb/cwinvoicer:main`.
Describe the problem, resulting behavior, checks run, and any untested platform behavior.
Keep unrelated refactors and generated build output out of the diff. Screenshots help explain
UI changes; they do not replace a runnable demo or regression checks.
