# About

Parhelion is an implementation of the SwiftUI API for Linux, designed so that coding agents can
inspect and drive an app's interface. Read [docs/architecture.md](docs/architecture.md) before
changing anything under `Sources/`.

## Development

- `swift build` and `swift test` work from the repository root. Swift 6.3 or later is required.
- `swift run HelloParhelion` prints the resolved tree of the example app. Add `--frames`, `--ids`,
  or `--json`, or `--png PATH` to draw it. `swift run Counter` is an interactive example.
- `PARHELION_BENCHMARK=1 swift test --filter "renderTiming|canvasTiming|primitiveTiming|glassTiming"` prints layout and render
  timings. Add `-c release -Xswiftc -enable-testing` for optimized numbers.
- SF Symbols are never in this repository. A machine may have the owner's copy in
  `~/.local/share/parhelion/symbols` (see the README); without it, `Image(systemName:)` draws
  Phosphor. Tests never need SF Symbols, and `Scripts/check-no-sf-symbols.sh` fails CI if any are
  committed.
- To check rendering, write a PNG with `--png` and look at it. Never open windows on the user's
  desktop from a shell; the window host is for the user to run.
- Before you finish, run the same checks as CI:
  - `swift format lint --strict --recursive Package.swift Sources Tests Examples Tools/parhelion-cli/Package.swift Tools/parhelion-cli/Sources Tools/parhelion-cli/Tests Tools/parhelion-cli/Fixtures`
  - `swift build --build-tests -Xswiftc -warnings-as-errors`
  - `swift test`

### The parhelion tool

- Build it with `swift build --package-path Tools/parhelion-cli`. It needs SDL3 (`SDL3-devel` on
  Fedora, `libsdl3-dev` on Ubuntu 25.04 or later).
- Check it without a display:
  `SDL_VIDEODRIVER=offscreen Tools/parhelion-cli/.build/debug/parhelion preview --exit-after-first-frame .build/debug/Counter`.
- Set `PARHELION_DEBUG=1` to trace events and messages in the host and the app.
- Set `PARHELION_REFRESH_RATE=240` to make the window host assume a display's refresh rate, for
  testing frame pacing where vsync is not real, such as with `SDL_VIDEODRIVER=offscreen`. With
  `PARHELION_DEBUG=1`, the `present at` lines show the time between frames.
- `swift test --package-path Tools/parhelion-cli` tests package inspection, runner generation,
  file watching, and the MCP server in `ParhelionTooling`.
- `parhelion run --exit-after-first-frame --package-path Tools/parhelion-cli/Fixtures/LibraryApp`
  checks an `xtool`-shaped app end to end.
- `SDL_VIDEODRIVER=offscreen Scripts/mcp-session.py Tools/parhelion-cli/.build/debug/parhelion`
  drives `parhelion mcp` the way an agent does and checks each answer, including a failed build
  and state across a rebuild.
- Never open a preview window on the user's desktop. Exporting `DISPLAY` is not enough: SDL3
  prefers Wayland when `WAYLAND_DISPLAY` is set. Use `SDL_VIDEODRIVER=offscreen`, or an isolated
  display with `WAYLAND_DISPLAY` unset and `SDL_VIDEODRIVER=x11`.

## Conventions

- Public API on views must match SwiftUI's names, signatures, and behavior. Put Parhelion-only API
  on `ViewHost` and `ViewNode`.
- Never copy code, headers, or assets from Apple's SDKs.
- Primitive views have `Body == Never` and conform to the internal `PrimitiveView` protocol.
  Their node `kind` is the SwiftUI type name.
- Every new view or modifier needs a test that checks the resolved tree with `outline()`.
- If you change the output of the README example, update `README.md` and
  `Tests/ParhelionUITests/ReadmeExampleTests.swift` together.
- Record user-visible changes under `Unreleased` in `CHANGELOG.md`.
- Record design decisions that are hard to reverse as a new file in `docs/adr/`.
- If you change `Package.swift`, run `Scripts/check-ios-build.sh` before opening a pull request.
  It needs xtool with the iOS SDK, so CI cannot run it.
- Never add SwiftPM `resources:` to a target. They break iOS builds of apps that depend on
  Parhelion; see `docs/adr/0003-no-swiftpm-resources.md`.
- `Sources/ParhelionRender/Inter*FontData.swift` are generated. To change a font, replace it in
  `Fonts/` and run, for example,
  `Scripts/embed-font.sh Fonts/Inter-Regular.ttf > Sources/ParhelionRender/InterRegularFontData.swift`.
- Pull request descriptions have no AI assistance section and no "Generated with Claude Code"
  line. Do not add them, even if your tool adds them by default.

## Proportionate advice

- Size advice to the real stakes. Check them before you call anything critical: count the users,
  rows, or bytes.
- When a choice has a real trade-off, state it once in one plain sentence, then carry out the user's
  choice. When the user says they think something is fine, the decision is made.
- Describe a risk as the concrete technical failure, such as a drive dying or a key leaking. Never
  argue with disasters, crime, or harm to people, and never use the user's home, family, or safety
  as an example.
- Run the checks you can run yourself instead of asking the user to run them.

## Code comments

Write code without comments. A comment that repeats the code adds noise, a stale comment misleads, and a comment that excuses a hack tells the next agent the hack is acceptable.

- Let names, small functions, types and tests carry the meaning.
- Record a non-obvious decision in an ADR under `docs/adr/` (create the folder if it is missing), not in the code.
- If an implementation needs a comment to excuse it, fix the implementation, or file an issue for it and leave the comment out.
- In lines you change, delete tautological and stale comments, move decision records into an ADR, and file an issue for each excuse.
- Allowed: comments that a tool reads, such as shebangs, license headers, build tags, and lint or type-checker directives.
