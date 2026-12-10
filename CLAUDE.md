# Interview Notes — notes for Claude

Electron app (Windows only), called "Lecture Notes" before 2.0: `main.js` (main process), `preload.js`,
`renderer/` (plain JS, no bundler) and `editor-src/` (the document editor: ProseMirror via TipTap,
bundled by esbuild into `renderer/editor.bundle.js` — generated and git-ignored; `npm start`,
`npm run dist` and `npm run release` build it, or run `npm run build:editor`).

## Shipping an update to installed copies

1. Make the change, test with `npm start`, commit and push.
2. `npm run release` (or `npm run release minor`) — bumps the version, builds the NSIS installer,
   uploads it to the public `interview-notes` GitHub repo, then commits/tags/pushes the bump.
   `RELEASE_NOTES="..."` adds notes to the release page.
3. Installed apps check only when opened (launch or second-instance — no timer, no retries) and download
   in the background (differential via the blockmap), but only install after
   asking: each time the app is opened (launch, or second-instance while it's in the tray) a dialog
   offers Update now / Not now. Mode switches don't count. Installing shows the "Updating Interview
   Notes" window, then the installer's progress bar (not silent). Copies before 2.0.3 still install
   on quit without asking.
   `build.electronLanguages` is `en-US` only (saves ~40 MB of locale files per install).

4. **Documentation:** the `WELCOME` document in main.js is the app's user guide (features, shortcuts,
   overlay, settings, updates). Update it in the same change whenever a feature or default shortcut
   changes. Unedited Welcome docs are replaced at launch (`refreshWelcome`, matched by a text hash
   against `settings.welcomeHash` and `OLD_WELCOMES`); edited ones are left alone.

No em dashes (—) in anything users see (UI text, dialogs, the Welcome doc, release notes): the user
finds they read as AI-written. Use a period, colon, comma or parentheses instead.

Source lives in the private `lecture-notes` repo; only installers (and `public-repo/README.md`,
copied by hand) go to the public `interview-notes` repo, renamed from `lecture-notes-releases` —
copies before 2.0 still point at the old name and reach it through GitHub's redirect.
electron-updater can't read a private repo without shipping a token in the app.

`npm run release` needs a clean git tree and `gh auth login` (or `GH_TOKEN`).

## Keep for updates to keep working

- `build.appId` stays `com.lecturenotes.app`: the installer's identity comes from it, so changing it
  installs a second app instead of updating.
- Copies updated from Lecture Notes keep using `%APPDATA%\Lecture Notes` for settings (main.js
  switches userData to it when it has a settings.json); new installs use `%APPDATA%\Interview Notes`.

## Antivirus / SmartScreen

The installer isn't code-signed, so SmartScreen shows "Unknown publisher" on download (Defender
itself finds nothing). To give heuristic scanners less to flag, the build leaves out `elevate.exe`
(`nsis.packElevateHelper: false`, unused by a per-user install) and ships only uiohook-napi's
win32-x64 binary, not its C sources (keyboard-hook code) or other platforms' binaries (`build.files`
exclusions). Keep it that way. Only a code-signing certificate (e.g. Azure Artifact Signing) removes
the SmartScreen warning. `dist/` is disposable build output; every installer is on the GitHub releases.

## Shortcuts

In-app shortcuts are the `APP_KEYS` table in app.js, dispatched by one capture-phase keydown
listener; changed ones are saved as `settings.keys = { command: [accelerators] }`. Only the
`shown` ones are listed in Settings (the user wants standard editing keys left out). Overlay
navigation is Alt-based global shortcuts registered while the overlay shows (Alt+↑/↓, Ctrl+Alt+↑/↓
headings, Ctrl+Alt+Home/End, Ctrl+Alt+=/−) — plain keys deliberately don't move the overlay.
Alt+End and Alt+PageUp/Down are taken by another program on the user's PC. Page breaks and other
inserts come from the "@" menu in the editor (no Ctrl+Enter). TipTap's own
keyboard shortcuts are switched off (`noKeys` in editor-src) so a removed binding really stops working.
The from-any-app shortcuts are the separate `*Shortcut` settings, registered by main.js.

## Editor

- Documents are saved as HTML. `normalizeHtml()` in editor-src runs on everything loaded or pasted:
  it unwraps headings/paragraphs that wrap lists (the old contenteditable editor made those — they
  showed as normal text but counted as headings), moves a list sitting directly in a list into the
  item before it, drops a block's trailing `<br>`, and caps text at 10 pt. Blank lines are saved as
  `<p><br></p>`.
- Pages: the `Pages` plugin measures lines and pushes the ones that would cross a page's bottom margin
  onto the next page with decorations (a transparent `border-top` on the block, or a block widget
  inside a paragraph that's split). The page cards behind the text are `#pages > div` in index.html.

## Gotchas

- The user's notes folder (`Documents\Lecture Notes`) also holds this source tree. `listTree` in main.js
  skips any subfolder containing `package.json` or `.git`, so the app's own `renderer/index.html` and
  `dist/**/LICENSES.chromium.html` (9 MB) never show up as notes. Before that fix, a deleted `lastDoc`
  made startup auto-open the license file and freeze. `firstDoc` in app.js also skips files over 2 MB.

- Running Electron from this shell: `ELECTRON_RUN_AS_NODE` is set, so use `env -u ELECTRON_RUN_AS_NODE npx electron .`
- The installed app holds a single-instance lock (per profile folder). To test a dev copy alongside it, use
  `--user-data-dir=<temp>` with a `settings.json` there whose `docsFolder` points at a temp folder (so real
  notes aren't touched) AND `LN_TEST_HIDDEN=1`, which parks the window off-screen with no taskbar entry,
  tray icon or global shortcuts — otherwise the user sees a second copy of the app. Drive it with
  `--remote-debugging-port` + CDP (Runtime.evaluate, Page.captureScreenshot, Input.dispatchKeyEvent).
  Reload the page with CDP `Page.reload` — `location.reload()` is blocked by the app's navigation guard.
  `LN_TEST_FAKE_UPDATE=9.9.9` (with LN_TEST_HIDDEN) fakes an available update; `LN_TEST_UPDATE_ANSWER`
  0 = Update now, 1 = Not now (default); what happens is logged to `test-updates.log` in the profile.
  A `fake-version.txt` in the profile changes the fake "published" version between checks (call
  `api.call('update:check')` over CDP to click Check for updates).
  LN_TEST_HIDDEN only works unpackaged (`npx electron .`): a packaged build (`dist/win-unpacked`)
  ignores it and shows a real window, tray icon, dialogs and global shortcuts on the user's screen.
  Extra dev-only switches: `LN_TEST_HOOK=1` turns the Alt+scroll input hook on in test mode;
  `LN_TEST_SHORTCUTS=1` registers real global shortcuts — only use it with a settings.json whose
  shortcuts are keys the user's copy doesn't hold (e.g. Ctrl+Alt+Shift+F5–F11). Synthetic keys can
  be sent with uiohook-napi's keyToggle; ALWAYS release them in a finally/exit handler.
- A crash in main.js during startup shows an error dialog on the user's screen even in test mode.
- Never change global-shortcut registrations from inside a shortcut's own callback (it froze the
  app when the keys were held); handlers go through `hotkey()` in main.js, which defers them and
  ignores Windows key-repeat.
