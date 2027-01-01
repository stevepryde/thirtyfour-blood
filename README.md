# Thirtyfour for Blood

> **Using Rust?** See the original Rust crate at [stevepryde/thirtyfour](https://github.com/stevepryde/thirtyfour).

**Thirtyfour** — a complete W3C WebDriver Classic, Chrome DevTools Protocol (CDP), W3C WebDriver BiDi, auto-managed browser driver, testing, and component-automation library and CLI toolkit ported to [Blood `0.0.30`](https://github.com/anomalyco/blood).

Ported from [stevepryde/thirtyfour](https://github.com/stevepryde/thirtyfour) (`v0.38.3`) with **Blood-first-party packages (zero custom C FFI; TLS via Blood's shipped AWS-LC `tls.awslc`)**, strict package-level capability isolation, and explicit linear resource ownership.

## Why is it called "thirtyfour" ?

Thirty-four (34) is the atomic number for the Selenium chemical element (Se) ⚛️ — a nod to [Selenium](https://www.selenium.dev/), the popular WebDriver browser automation framework.

> **Working with an AI coding agent?** See [`AGENTS.md`](AGENTS.md), [`docs/ai-quickstart.md`](docs/ai-quickstart.md), [`docs/reliable-tests.md`](docs/reliable-tests.md), [`docs/llms.txt`](docs/llms.txt), and [`docs/llms-full.txt`](docs/llms-full.txt).

## Quick Example

```blood
namespace demo

pub fn main() -> u8 {
    provide { std.sys.Host, thirtyfour.tls_backend.TlsBackend, std.tasks.Tasks = std.tasks.PoolTasks, thirtyfour.Managed } {
        let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
        caps.set_headless()
        let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

        // Launches Chrome directly via CDP by default (zero chromedriver!).
        // Firefox, Safari, BiDi (`enable_bidi()`), `debuggerAddress`, and
        // `ManagedOptions.default().with_force_webdriver(true)` route to W3C WebDriver automatically.
        let res = thirtyfour.run_managed(
            raw_caps,
            |mut driver: thirtyfour.WebDriver| -> Result<str, thirtyfour.protocol.WebDriverError> {
                try {
                    driver.goto("https://wikipedia.org")?
                    let form = driver
                        .query(thirtyfour.protocol.By.Id("search-form"))
                        .desc("Wikipedia search form")
                        .single()?
                    form.query(thirtyfour.protocol.By.Css("input[id='searchInput']"))
                        .desc("search input")
                        .single()?
                        .send_keys(thirtyfour.protocol.TypingData.from_str("Selenium"))?
                    form.query(thirtyfour.protocol.By.Css("button[type='submit']"))
                        .desc("search submit button")
                        .single()?
                        .click_when_ready()?
                    driver
                        .query(thirtyfour.protocol.By.ClassName("firstHeading"))
                        .with_text(thirtyfour.protocol.StringMatch.contains("Selenium"))
                        .and_displayed()
                        .desc("article heading")
                        .single()?
                        .text()?
                }
            },
        )
        match move res {
            .Ok(_) => 0u8,
            .Err(err) => {
                std.sys.Stdio.eprintln("failed: ${std.text.show(err)}")
                1u8
            },
        }
    }
}
```

## Workspace Packages

| Package | Path | Capabilities | Purpose |
| --- | --- | --- | --- |
| `thirtyfour.protocol` | `pkg/protocol` | `[]` (pure) | W3C commands, capabilities (Chrome, Chromium, Firefox, Edge, Safari, Opera, IE), actions, keys, cookies, print, errors, `StringMatch` |
| `thirtyfour.tls_backend` | `pkg/tls_backend` | `[.Fs, .Random]` | Workspace `tls.Tls` layer (`TlsBackend` = `{ tls.awslc.Sys, tls.awslc.Live }`). Provide it once at `main`/`test`. |
| `thirtyfour.cdp` | `pkg/cdp` | Net/FS/Clock | Typed Chrome DevTools Protocol (12 curated domains) + HTTP & WebSocket flat-mode `Session` |
| `thirtyfour.bidi` | `pkg/bidi` | Net/FS/Clock | Typed W3C WebDriver BiDi (11 modules, 63 commands, 24 events) + WebSocket event multiplexer |
| `thirtyfour.manager` | `pkg/manager` | Net/FS/Process/Env | Auto-download, cache, spawn, `/status` readiness, startup-retry, and graceful shutdown for `chromedriver` / `geckodriver` / `msedgedriver` |
| `thirtyfour.chrome` | `pkg/chrome` | Net/FS/Process/Env | Default direct Chrome/Chromium/Edge CDP backend (zero `chromedriver`), temp profile lifecycle, in-process W3C-to-CDP dispatcher, Playwright-style `BrowserContext` isolation |
| `thirtyfour` | `pkg/thirtyfour` | Full client | Pluggable `WebDriverHttp` (`Live`, `Auto`, `Managed`), `Runtime`, `ManagedOptions`, linear `WebDriver`, `WebElement`, `Alert`, `SwitchTo`, `ActionChain`, `ElementQuery`, `ElementWaiter`, `Component`/`SelectElement`/`ElementResolver`, `CdpClient`, `FirefoxTools`, `ChromeDevTools`, `run_managed`, `run_managed_with`, `run_browser_test`, `FailureArtifactCollector` |
| `thirtyfour.cli` | `pkg/cli` | CLI | `thirtyfour` binary: `component-gen`, `doctor`, `driver`, `probe`, `version`, `help` |

## TLS backend (Blood 0.0.30 / AWS-LC)

Blood requires a `tls.Tls` layer: `http.ClientFetch`, `http.WsConn`, and related HTTPS/WSS entry points `needs { tls.Tls }`. Provide the workspace layer **once** at `main` / `test`:

```blood
provide { std.sys.Host, thirtyfour.tls_backend.TlsBackend, std.tasks.Tasks = std.tasks.PoolTasks, thirtyfour.Managed } {
    // ...
}
```

`thirtyfour.tls_backend.TlsBackend` is `{ tls.awslc.Sys, tls.awslc.Live }` — Blood 0.0.30's first-party AWS-LC backend (statically linked, SHA-256-pinned archives; TLS 1.3 client and server; Linux and macOS). `tls.awslc` is Blood-shipped native code (`allow_ffi: true`, `caps: [.Fs, .Random]` on that edge and on local path deps that reach it); custom C FFI remains forbidden (`D-2`). AWS-LC does not support `RsaPssPss*` signature schemes (this workspace never requests them). If `crypto.Crypto` is needed, use `crypto.awslc` with `caps: [.Random]`.

`TlsBackend` scopes connection handles per `provide` block — do not wrap individual HTTP helpers in a fresh `tls.awslc.Live` (typechecks, then fails at runtime). Do not nest `TlsBackend` inside `thirtyfour.Managed`. `http.ClientTls` and `tls.UnauditedStore` were removed in 0.0.27.

Silent HTTP change that matters to a WebDriver client: when `strip_sensitive_cross_origin` strips `Authorization`, `Proxy-Authorization`, or `Cookie` on a **cross-origin** redirect, `Client.Bearer` / `Client.DefaultHeader` no longer re-attach those headers on follow-up hops.

## CLI Usage

Build and run the `thirtyfour` CLI binary:

```sh
blood build thirtyfour.cli.main -o out/thirtyfour

./out/thirtyfour version
./out/thirtyfour doctor --json
./out/thirtyfour driver cache-dir
./out/thirtyfour driver list --json
./out/thirtyfour driver install chrome --version match-local
./out/thirtyfour driver clean --browser chrome
./out/thirtyfour probe http://127.0.0.1:9515 --json
./out/thirtyfour component-gen examples/components/main.blood
```

## Runnable Examples

All 7 example packages under [`examples/`](examples/) are workspace members checked and linted with zero findings:

- [`examples/basic_wikipedia`](examples/basic_wikipedia/main.blood) — `thirtyfour.run_managed` (Direct Chrome by default, zero `chromedriver`), scoped queries, `click_when_ready`.
- [`examples/queries_and_waits`](examples/queries_and_waits/main.blood) — `.or()`, `.nowait()`, `.wait()`, `.not_exists()`, `.wait_until_gone()`, `ElementWaiter`, `SelectElement`, custom poller.
- [`examples/components`](examples/components/main.blood) — `Component` structs with `ElementResolverSingle`/`Multi` and `/// @component` / `/// @by(...)` annotations.
- [`examples/cdp_devtools`](examples/cdp_devtools/main.blood) — HTTP `CdpClient`, `Network.emulateNetworkConditions`, `WebElement` CDP ID bridges, and WebSocket `thirtyfour.cdp.Session` events.
- [`examples/direct_chrome_contexts`](examples/direct_chrome_contexts/main.blood) — Playwright-style isolated `BrowserContext`s (`create_browser_context`, `new_tab_in_context`, `dispose_browser_context`) and live WebSocket CDP console events on default Direct Chrome.
- [`examples/bidi_events`](examples/bidi_events/main.blood) — `enable_bidi()` (auto-routes to `chromedriver`), `browsingContext`, `log.entryAdded`, and `network.beforeRequestSent` interception.
- [`examples/remote_and_options`](examples/remote_and_options/main.blood) — Opt-in `ManagedOptions.default().with_force_webdriver(true)` with `DriverLogSink`/`StatusSink`, external Selenium `WebDriver.new`, Chrome/Firefox options & preferences, `FailureArtifactCollector`, and shadow DOM.

## Documentation

- [Documentation Index](docs/README.md)
- [Getting Started](docs/getting-started.md)
- [AI/LLM Quickstart](docs/ai-quickstart.md)
- [Reliable AI-Generated Tests](docs/reliable-tests.md)
- [Task-Oriented Recipes (12 Recipes)](docs/recipes.md)
- [Element Queries & Waiting](docs/queries-and-waiting.md)
- [Components & `component-gen`](docs/components.md)
- [WebDriver Manager & CLI](docs/manager.md)
- [Chrome DevTools Protocol (CDP)](docs/cdp.md)
- [W3C WebDriver BiDi](docs/bidi.md)
- [Migration Guide (Rust / Selenium / Playwright)](docs/migration-guide.md)

## Verification

```sh
blood pkg fetch
blood check
blood lint thirtyfour.protocol thirtyfour.tls_backend thirtyfour.cdp thirtyfour.bidi thirtyfour.manager thirtyfour.chrome thirtyfour thirtyfour.cli
blood test
blood build thirtyfour.cli.main -o out/thirtyfour
```

## License

Dual-licensed under either the [MIT License](LICENSE-MIT) or [Apache License, Version 2.0](LICENSE-APACHE). See [`LICENSE`](LICENSE).
