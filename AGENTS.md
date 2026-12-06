# Burrow (Mole-GUI)

## This project

- **What it is:** Burrow, a native SwiftUI macOS app that gives a premium GUI to the Mole cleaner CLI (github.com/tw93/Mole, GPL-3.0). Public repo, GPL-3.0.
- **Production / branches:** `main`. Users get GitHub releases; every installed Burrow updates itself from `releases/latest/download/appcast.xml` (Sparkle 2).
- **Commands:** Xcode Command Line Tools only, no Xcode: `swift build`, `scripts/bundle.sh` (builds `build/Burrow.app`: release binary + Mole + icon, ad-hoc signed). Tests: `swift test -Xswiftc -plugin-path -Xswiftc /Library/Developer/CommandLineTools/usr/lib/swift/host/plugins/testing` (since the macOS 27.2 CLT the Testing plugin is not found by default), outside the sandbox; after a sandboxed run, `rm -rf .build` first. Screenshots: `build/Burrow.app/Contents/MacOS/Burrow -startPage <page> -snapshot <file.png> [-snapshotDelay 12] [-snapshotSize 1080x700]` draws offscreen and quits (works with the screen locked); pages: overview, clean, uninstall, optimize, analyze, projects, installers, slim, history, settings.
- **Where the truth lives:** `Sources/Burrow/Engine` runs Mole (`Mole.swift`: pipes for JSON and dry-run text; `MoleSession.swift`: a pseudo-terminal for real actions, so Mole keeps its prompts, sudo and safety checks and the app answers prompts natively; `Reports.swift`: parsers). `Sources/Burrow/Design`: the design system. `Sources/Burrow/Features`: one file per page; long-lived scans and stores live in `AppModel`. `Vendor/mole`: the bundled engine (`VERSION` file): never edit it, update it as a whole.

### Safety (this runs on the owner's real Mac)

- Never run a real Mole action while testing: no `clean`, `uninstall`, `purge`, `slim`, `optimize`, `installer` without `--dry-run`, no `touchid enable/disable`, `remove`, `update`.
- In the running app, never press Clean now, Optimize, Uninstall, Remove selected, Move to Trash, Slim apps, Touch ID Turn on/off or Remove…, and never confirm a Mole prompt.
- Never write the owner's Mole config and state (`~/.config/mole`, `~/.cache/mole`, `~/Library/Logs/mole`); tests use a temporary directory.
- Quit Burrow after testing; no `Burrow.app/Contents/Resources/mole` process may remain.

### Decisions

- Design bar: dark, premium, few large elements: squircle cards lit by one hue (rim or inner glow), dot-matrix numerals, dotted meters, capsule buttons, white circular icon buttons; purposeful motion that honours Reduce Motion.
- No new package dependencies without a recorded reason.
- Release: bump `VERSION`, build, test, `scripts/dmg.sh`, zip (`ditto -c -k --keepParent build/Burrow.app Burrow.zip`), `scripts/appcast.sh`, then `gh release create v<version>` with `Burrow.dmg`, `Burrow.zip` and `appcast.xml`. A release without `appcast.xml` stalls every user on the old version. The update zip is signed with the EdDSA key in the owner's login Keychain (public key in `scripts/bundle.sh`); losing it stops updates, so an export (`generate_keys -x <file>`) is kept off this Mac. Test an update with a copy that has another bundle id and a local http appcast (`NSAllowsLocalNetworking`), never with the owner's own defaults.
- Demo: `scripts/demo-video.sh` records the `-tour` walk with `screencapture -v` (`cacheDisplay` misses SwiftUI transitions) into `build/demo.mp4` and `build/demo-raw.mov`; keep the window uncovered ~45 s. `promo/` is the 17 s HyperFrames edit: copy the raw take to `promo/assets/screen.mov`, check the cut times in `index.html`, then `npx hyperframes@0.8.214 render promo -o build/promo.mp4` (`-c gif.html` for `docs/demo.gif`: 880 px, 10 fps, Bayer dither, ~6 MB).

### Gotchas

- The `@State` macro plugin ships only with Xcode: use `@ViewState` (a typealias for `SwiftUI.State`) everywhere. Tests use Swift Testing, not XCTest.
- Nothing may animate forever behind the content: v0.2.0 idled at 20–40% CPU from a drifting background. Check idle CPU with `top -pid` after visual changes.
- Scan results live in `ResultCache` (`~/Library/Caches/uz.khan.burrow`); pages never re-scan on appear.
- Sparkle is a binary target in `Package.swift`; the package itself clones Sparkle's whole history.
