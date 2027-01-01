# Architecture — Thirtyfour for Blood

## Package DAG (`ARCH-1`)

```
thirtyfour.protocol     (caps: [], deps: [regex])
thirtyfour.tls_backend  (caps: [.Fs, .Random], deps: [tls, tls.awslc]; TlsBackend = { tls.awslc.Sys, tls.awslc.Live })
       ▲
       ├── thirtyfour.cdp      (deps: [thirtyfour.protocol, http, tls, tls.awslc, thirtyfour.tls_backend])
       ├── thirtyfour.bidi     (deps: [thirtyfour.protocol, http, tls, tls.awslc, thirtyfour.tls_backend])
       ├── thirtyfour.manager  (deps: [thirtyfour.protocol, http, zip, tar, tls, tls.awslc, thirtyfour.tls_backend])
       │
       ├── thirtyfour.chrome   (deps: [thirtyfour.protocol, thirtyfour.cdp, thirtyfour.manager, http, tls, tls.awslc, thirtyfour.tls_backend])
       │
       └── thirtyfour          (deps: [protocol, cdp, bidi, manager, chrome, http, tls, tls.awslc, thirtyfour.tls_backend])
                 ▲
                 └── thirtyfour.cli  (entry: thirtyfour.cli.main)
```

No circular dependencies. Pure protocol serialization, W3C commands, capability builders, actions, error models, and regex matching live in `thirtyfour.protocol` with `caps: []` so downstream libraries and deterministic unit tests need zero I/O capabilities.

## Capability & Purity Boundaries (`ARCH-2`)

| Package | Path | Capabilities | External Deps | Responsibility |
| --- | --- | --- | --- | --- |
| `thirtyfour.protocol` | `pkg/protocol` | `[]` | `regex` | W3C WebDriver Classic wire types, commands, capabilities, actions, cookies, keys, print, errors, `StringMatch`, JS snippets, config |
| `thirtyfour.tls_backend` | `pkg/tls_backend` | `[.Fs, .Random]` | `tls`, `tls.awslc` | Workspace `tls.Tls` layer (`TlsBackend` = `{ tls.awslc.Sys, tls.awslc.Live }`). Blood 0.0.30 ships AWS-LC as pinned static archives; custom C FFI remains forbidden (`D-2`) |
| `thirtyfour.cdp` | `pkg/cdp` | `[.Fs, .Net, .Process, .Clock, .Random, .Scheduler]` | `http`, `tls`, `tls.awslc` | Typed CDP commands & events (12 curated domains), `CdpError`, `CdpIds`, HTTP `goog/cdp/execute` helpers, WebSocket `CdpSession` |
| `thirtyfour.bidi` | `pkg/bidi` | `[.Fs, .Net, .Process, .Clock, .Random, .Scheduler]` | `http`, `tls`, `tls.awslc` | Typed W3C WebDriver BiDi commands & events (11 modules), `BidiError`, `BidiIds`, WebSocket request/event multiplexer |
| `thirtyfour.manager` | `pkg/manager` | `[.Fs, .Net, .Process, .Env, .Clock, .Random, .Scheduler]` | `http`, `zip`, `tar`, `tls`, `tls.awslc` | Browser detection, driver download/extraction/cache, process lifecycle, `/status` readiness, Chromium startup retry, graceful shutdown, log ring |
| `thirtyfour.chrome` | `pkg/chrome` | `[.Fs, .Net, .Process, .Env, .Clock, .Random, .Scheduler]` | `http`, `tls`, `tls.awslc` | Direct Chrome/Chromium/Edge launcher (zero `chromedriver`), temp profile lifecycle, in-process W3C-to-CDP command dispatcher, multi-context `BrowserContext` support |
| `thirtyfour` | `pkg/thirtyfour` | `[.Fs, .Net, .Process, .Env, .Clock, .Random, .Scheduler]` | `http`, `tls`, `tls.awslc` | `WebDriverHttp` service (`Live`, `Auto`, `Managed`), `DirectRuntime`, `Managed` bundle, `Runtime`, `ManagedOptions`, `SessionHandle`, `WebDriver`, `WebElement`, `Alert`, `SwitchTo`, `ActionChain`, `ElementQuery`/`ElementWaiter`, `Component`/`SelectElement`/`ElementResolver`, `FirefoxTools`/`ChromeDevTools`, `run_browser_test`/`run_managed`/`run_managed_with` & failure artifacts |
| `thirtyfour.cli` | `pkg/cli` | `[.Fs, .Net, .Process, .Env, .Stdio, .Clock, .Random, .Scheduler]` | `tls`, `tls.awslc` | CLI tooling: `driver`, `doctor`, `probe`, `component-gen` (Blood equivalent of `thirtyfour-macros`) |

## Ownership & Lifecycle (`ARCH-3`)

- `WebDriver` owns session state (`SessionHandle`), optional managed `DriverLease` / owned `WebDriverManager`, and optional Direct Chrome `Runtime` handle & `DriverLogSink`.
- `Runtime` is a `linear struct` owning active in-process `thirtyfour.chrome.DirectSession`s; `Runtime.shutdown(move rt)` closes every remaining session and propagates all combined cleanup errors.
- `WebDriver.quit(move driver)` sends `DELETE /session/{id}` (or closes the in-process `DirectSession` on Direct Chrome), releases any managed driver lease or runtime handle cleanly (waiting for temporary profile cleanup on Chromium/Edge before shutdown), and propagates errors.
- `WebDriver.leak(move driver)` drops the handle without sending `DELETE /session/{id}` or closing the Direct Chrome session in `Runtime` (matching Rust `thirtyfour::WebDriver::leak`).
- `run_browser_test`, `run_managed`, and `run_managed_with` own session creation, test body execution, and guaranteed `WebDriver.quit`, preserving both body and cleanup failures (`BrowserTestError.BodyAndCleanup`).

## Wire-Shape Fidelity (`ARCH-4`)

1. **WebDriver Classic:**
   - Element reference JSON key: `"element-6066-11e4-a52e-4f735466cecf"` (with legacy `"ELEMENT"` fallback on decode).
   - Shadow root JSON key: `"shadow-6066-11e4-a52e-4f735466cecf"`.
   - Response envelope: `{"value": ...}` and W3C error payload `{"value": {"error": "...", "message": "...", "stacktrace": "...", "data": ...}}`.
   - `By.Testid(id)` translates to CSS selector `[data-testid="..."]` with safe CSS string escaping.
2. **CDP:**
   - Empty command params ALWAYS serialize as `{}`, never `null`.
   - Exact CDP field names preserved, including SCREAMING acronyms (`documentURL`, `baseURL`, `requestURL`, `outerHTML`, `printToPDF`, `setBlockedURLs`, `setExtraHTTPHeaders`, `backendNodeId`, `objectId`).
   - Closed protocol string enums include `Unknown(str)` for forward compatibility.
3. **BiDi:**
   - Command envelope: `{"id": u64, "method": "module.command", "params": {...}}`.
   - Response envelopes: `{"type": "success", "id": u64, "result": {...}}` and `{"type": "error", "id": u64?, "error": "...", "message": "...", "stacktrace": "..."}`.
   - Event envelope: `{"type": "event", "method": "module.event", "params": {...}}`.

## Transport Service Abstraction (`ARCH-5`)

`thirtyfour` defines a `service WebDriverHttp` with a single effectful operation `send(req: WireRequest) -> WireResponse fails { WebDriverError }`, plus `service DirectRuntime` exposing the shared `Runtime` handle.
- `layer WebDriverHttp.Live` uses Blood's `http.ClientFetch` configured with `allow_http: true, allow_private_ips: true` for WebDriver loopback/LAN endpoints (and explicitly rejects `direct://` URLs with guidance to use `WebDriverHttp.Auto(rt)` or `thirtyfour.Managed` + `thirtyfour.run_managed`).
- `layer WebDriverHttp.Auto(rt)` routes `direct://...` URLs in-process directly to `thirtyfour.chrome.DirectSession` over a single persistent CDP WebSocket (zero `chromedriver`, zero local HTTP round-trips) and routes `http(s)://...` URLs through `http.ClientFetch`.
- `bundle Managed = { DirectRuntime.Live, WebDriverHttp.Managed }` provides an automatic scoped `Runtime` and hybrid `WebDriverHttp` transport for `thirtyfour.run_managed(...)` and `thirtyfour.run_managed_with(...)`.
- Managed local Chrome/Chromium/Edge sessions default to Direct Chrome CDP when no BiDi (`webSocketUrl`), `debuggerAddress`, or `ManagedOptions.force_webdriver: true` opt-in is requested; Firefox, Safari, BiDi, `debuggerAddress`, remote URLs, and `force_webdriver: true` automatically use W3C WebDriver (`chromedriver`/`geckodriver`/`msedgedriver`/remote server).
- `layer WebDriverHttp.Mock` (in tests) records outgoing requests and replays scripted responses deterministically without opening sockets.
- `thirtyfour.manager` download HTTP calls use HTTPS-enforced `http.ClientFetchConfig` (private IPs blocked unless explicitly configured for test endpoints).
- Blood 0.0.30 requires `needs { tls.Tls }` on `http.ClientFetch`, `http.WsConn`, and related HTTPS/WSS paths. Roots `provide { thirtyfour.tls_backend.TlsBackend }` once next to `std.sys.Host` (`D-17`). `TlsBackend` is `{ tls.awslc.Sys, tls.awslc.Live }` and scopes handles per `provide` block — do not wrap individual helpers or nest it inside `Managed`.
- Silent HTTP change: when `strip_sensitive_cross_origin` strips `Authorization`, `Proxy-Authorization`, or `Cookie` on a cross-origin redirect, `Client.Bearer` / `Client.DefaultHeader` no longer re-attach those headers on follow-up hops.

## Concurrency & Polling (`ARCH-6`)

- `ElementQuery` and `ElementWaiter` poll using `std.sys.Clock` (`monotonic_ns`) and `std.tasks.sleep` (or injected clock/sleeper in tests), supporting `NoWait`, `TimeoutWithInterval`, `TimeoutWithIntervalAndBackoff`, and `NumTriesWithInterval`.
- WebSocket transports (`CdpSession` and `BiDi`) use `http.WsConn` with bounded timeouts and clean request-ID correlation; incoming events arriving while awaiting a command response are buffered in FIFO order so no events are lost.

## Startup Retry & Graceful Shutdown (`ARCH-7`)

- `thirtyfour.manager` restarts Chrome/Chromium and Edge drivers once if `/status` readiness times out, reaping the failed process before retrying.
- Session creation retries once on transient Selenium HTTP 500 or Chromium missing `DevToolsActivePort` startup errors.
- Graceful shutdown waits up to `shutdown_timeout` (default 10 s) for temporary profile directory removal and clean driver exit before force-killing and reaping.

## Component Tooling (`ARCH-8`)

- `thirtyfour` provides runtime `Component` trait, `SelectElement`, and `ElementResolverSingle` / `ElementResolverMulti` with lazy resolution, caching, `resolve()`, `resolve_present()`, and `invalidate()`.
- `thirtyfour.cli component-gen` provides the compile-time codegen equivalent of Rust `thirtyfour-macros` (`#[derive(Component)]`), enforcing the exact same selector & option validation rules (`single`/`first`, `not_empty`/`allow_empty`, `wait`/`nowait`, `custom`, `description`, `ignore_errors`, single base element).

## Testing Strategy (`ARCH-9`)

- Every package includes fast deterministic unit tests (`blood test <pkg>`).
- `thirtyfour` includes deterministic mock-HTTP tests covering Classic WebDriver, `WebElement`, `ActionChain`, `Alert`, `SwitchTo`, `ElementQuery` (including `.or()`, `.not_exists()`, `.wait_until_gone()`, `.nowait()`), `ElementWaiter`, `SelectElement`, `ElementResolver`, `run_browser_test` (all error/cleanup matrix cases), and `FailureArtifactCollector`.
- End-to-end integration tests exercise real local Chrome via default Direct Chrome CDP (`thirtyfour.run_managed`), isolated `BrowserContext`s, opt-in W3C WebDriver (`ManagedOptions.default().with_force_webdriver(true)`), and `thirtyfour.chrome` / `thirtyfour.manager`, verifying Classic WebDriver, Queries, Actions, Components, Failure Artifacts, CDP (HTTP + WebSocket events), and BiDi!
