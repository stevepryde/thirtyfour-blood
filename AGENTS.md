# Agent Instructions — Thirtyfour for Blood

Thirtyfour for Blood is a full port of the Rust [thirtyfour](https://github.com/stevepryde/thirtyfour) (`v0.38.3`) W3C WebDriver, CDP, WebDriver BiDi, driver-manager, testing, and component-tooling ecosystem to [Blood `0.0.29`](https://github.com/anomalyco/blood).

## Non-Negotiable Invariants

1. **Blood-first, zero custom C FFI (`D-2`):** All HTTP, WebSockets, JSON, regex, ZIP/TAR/GZIP archive extraction, process supervision, and CLI tooling use Blood `0.0.29`'s `std` and first-party `.Blood` packages (`http`, `regex`, `zip`, `tar`, `tls`, `tls.awslc`). Never introduce custom C FFI. `allow_ffi: true` is allowed **only** on Blood's shipped `tls.awslc` / `crypto.awslc` edges and on local path deps that transitively reach `thirtyfour.tls_backend` (so Blood can compile the AWS-LC shim). Do not add any other FFI package.
2. **Workspace TLS backend is AWS-LC (`D-17`):** HTTPS/WSS callers `needs { tls.Tls }`. Blood 0.0.29 ships `tls.awslc` (statically linked, SHA-256-pinned AWS-LC archives; TLS 1.3 client+server; Linux and macOS). Provide `thirtyfour.tls_backend.TlsBackend` once at every `main` / `test` root next to `std.sys.Host`. The layer is one line in `pkg/tls_backend/backend.blood` (`pub layer TlsBackend = { tls.awslc.Sys, tls.awslc.Live }`). Packages that `provide TlsBackend` must also `Dep { name: "tls.awslc", allow_ffi: true, caps: [.Fs, .Random] }` (Blood only lets `main`/`test` provide a C service from a direct FFI dep; `tls.awslc` caps are unchanged in 0.0.29). If `crypto.Crypto` is needed, use `crypto.awslc` with `Dep { name: "crypto.awslc", allow_ffi: true, caps: [.Random] }` (0.0.29 requires `.Random` on that edge). Do not nest `TlsBackend` inside `thirtyfour.Managed` (handles are per-`provide` block). AWS-LC does not support `RsaPssPss*`.
3. **Strict Capability Isolation (`ARCH-1`, `ARCH-2`):**
   - `thirtyfour.protocol` (`pkg/protocol`) has `caps: []` (zero I/O, zero network, zero clock, zero filesystem). It owns all wire types, W3C commands, capabilities, errors, actions, cookies, keys, print params, `StringMatch`, JS snippets, and config.
   - `thirtyfour.tls_backend` (`pkg/tls_backend`) owns the workspace `tls.Tls` layer (`TlsBackend` = `{ tls.awslc.Sys, tls.awslc.Live }`). HTTP/WS callers `needs { tls.Tls }` and roots `provide` this layer once. Package caps are `[.Fs, .Random]`.
   - `thirtyfour.cdp` (`pkg/cdp`) owns typed Chrome DevTools Protocol commands/events (12 curated domains + raw escape hatch), HTTP `goog/cdp/execute` bridge helpers, and WebSocket flat-mode `CdpSession` (`caps: [.Fs, .Net, .Process, .Clock, .Random, .Scheduler]`).
   - `thirtyfour.bidi` (`pkg/bidi`) owns typed W3C WebDriver BiDi commands/events (11 modules + raw escape hatch) and WebSocket request/event multiplexer (`caps: [.Fs, .Net, .Process, .Clock, .Random, .Scheduler]`).
   - `thirtyfour.manager` (`pkg/manager`) owns browser version detection, Chrome for Testing / geckodriver / msedgedriver archive download/extraction/cache, process spawning, `/status` readiness, Chromium startup retry, graceful shutdown, and process log ring capture.
   - `thirtyfour.chrome` (`pkg/chrome`) owns direct Chrome/Chromium/Edge launching (zero `chromedriver`), temporary `--user-data-dir` lifecycle, in-process W3C-to-CDP command translation, element/shadow-root CDP registry, and Playwright-style `BrowserContext` isolation.
   - `thirtyfour` (`pkg/thirtyfour`) owns `SessionHandle`, `Runtime`, pluggable `WebDriverHttp` service (`Live`, `Auto` routing `direct://` in-process and `http(s)://` over HTTP, plus mock layers), `WebDriver`, `WebElement`, `Alert`, `SwitchTo`, `ActionChain`, `ElementQuery`/`ElementPoller`/`ElementWaiter`, `Component`/`SelectElement`/`ElementResolver`, `FirefoxTools`/`ChromeDevTools`, `run_browser_test`, `run_managed`, and `FailureArtifactCollector`.
   - `thirtyfour.cli` (`pkg/cli`) owns the `thirtyfour` CLI (`driver`, `doctor`, `probe`, and `component-gen` — the Blood equivalent of `thirtyfour-macros` `#[derive(Component)]`).
4. **Explicit Resource Ownership (`ARCH-3`):** `WebDriver`, `CdpSession`, `BiDi`, `ManagedProcess` / `DriverLease`, and WebSocket transports own live resources. Always provide explicit cleanup (`WebDriver.quit(move driver)`, `WebDriver.leak(move driver)`, `CdpSession.close(move session)`, `BiDi.close(move bidi)`, `DriverLease.release(move lease)`). Never silently swallow cleanup errors.
5. **Wire-Shape Fidelity (`ARCH-4`):**
   - W3C WebDriver Classic uses exact W3C element reference key `"element-6066-11e4-a52e-4f735466cecf"` and shadow root key `"shadow-6066-11e4-a52e-4f735466cecf"`, and `{"value": ...}` envelopes.
   - CDP wire field names preserve exact CDP casing including SCREAMING acronyms (`documentURL`, `baseURL`, `requestURL`, `outerHTML`, `printToPDF`, `setBlockedURLs`, `setExtraHTTPHeaders`).
   - CDP commands with empty params serialize as JSON object `{}`, never `null`.
   - Closed protocol string enums provide a forward-compatible `Unknown(str)` variant.
6. **Localhost HTTP/WS Opt-In (`ARCH-5`):** Blood's `http.ClientFetchConfig` and `http.WsDialConfig` default to blocking cleartext HTTP and private IPs. Local/WebDriver transport layers explicitly set `allow_http: true` / `allow_insecure: true` and `allow_private_ips: true` while keeping download clients (`thirtyfour.manager`) HTTPS-only by default.
7. **Reliable AI-Friendly Defaults (`AI-AUTO-*`, `AI-RUN-*`, `AI-ART-*`):**
   - Prefer `WebDriver.managed(...)`, polling `query(...)` with `.desc(...)` and deliberate cardinality (`single()` / `first()`), stable `By.Testid(...)` selectors, `run_browser_test(...)` cleanup guarantees, and bounded UTF-8-safe `FailureArtifactCollector` reports that never dump screenshot bytes/base64.

## Verification Commands

Run from the repository root (`/Users/steve/Projects/thirtyfour-blood`):

```sh
blood pkg fetch                                 # Fetch locked .Blood packages on a fresh checkout
blood check                                     # Type-check & ownership verify workspace
blood lint thirtyfour.protocol thirtyfour.tls_backend thirtyfour.cdp thirtyfour.bidi thirtyfour.manager thirtyfour.chrome thirtyfour thirtyfour.cli
blood test                                      # Run all unit/mock tests across workspace
blood test thirtyfour.protocol                  # Run a single package's tests
BLOOD_NO_VERDICT_CACHE=1 blood test <pkg>       # Bypass verdict cache when debugging
blood build thirtyfour.cli.main -o out/thirtyfour
```

## Blood `0.0.29` Engineering Discipline

- Prefer `blood guide <topic>` and `blood map --sig` over guessing stdlib or `http`/`zip`/`tar`/`regex` signatures.
- Keep modules cohesive (split before ~600 LoC where distinct concerns emerge).
- Follow Blood `0.0.29` idioms: `pub`/`priv` visibility, dot paths (no `::`), `let` mutable by default, `mut`/`move` at call sites, `.len()` method, `@derive(Copy)` only on <= 64-byte value structs, `get_view`/`at_view` to avoid hidden clones, `defer`/`errdefer` for cleanup.
- Never commit `.blood/`, `.local/`, or `out/`.
