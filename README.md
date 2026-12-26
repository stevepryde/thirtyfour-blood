# Thirtyfour for Blood

**Thirtyfour** — a complete W3C WebDriver Classic, Chrome DevTools Protocol (CDP), W3C WebDriver BiDi, auto-managed browser driver, testing, and component-automation library and CLI toolkit ported to [Blood `0.0.22`](https://github.com/anomalyco/blood).

Ported from [stevepryde/thirtyfour](https://github.com/stevepryde/thirtyfour) (`v0.38.3`) with 100% pure Blood (zero custom C FFI) and strict capability isolation.

> **Working with an AI coding agent?** See [`AGENTS.md`](AGENTS.md), [`docs/ai-quickstart.md`](docs/ai-quickstart.md), and [`docs/llms.txt`](docs/llms.txt).

## Packages

| Package | Path | Capabilities | Purpose |
| --- | --- | --- | --- |
| `thirtyfour.protocol` | `pkg/protocol` | `[]` (pure) | W3C commands, capabilities (Chrome, Firefox, Edge, Safari, Opera, IE), actions, keys, cookies, print, errors, `StringMatch` |
| `thirtyfour.cdp` | `pkg/cdp` | Net/FS/Clock | Typed Chrome DevTools Protocol (12 curated domains) + HTTP & WebSocket event `CdpSession` |
| `thirtyfour.bidi` | `pkg/bidi` | Net/FS/Clock | Typed W3C WebDriver BiDi (11 modules) + WebSocket event multiplexer |
| `thirtyfour.manager` | `pkg/manager` | Net/FS/Process/Env | Auto-download, cache, spawn, health-check, startup-retry, and graceful shutdown for `chromedriver` / `geckodriver` / `msedgedriver` |
| `thirtyfour` | `pkg/thirtyfour` | Full client | `WebDriver`, `WebElement`, `Alert`, `SwitchTo`, `ActionChain`, `ElementQuery`, `ElementWaiter`, `Component`/`SelectElement`/`ElementResolver`, `FirefoxTools`, `ChromeDevTools`, `run_browser_test`, `FailureArtifactCollector` |
| `thirtyfour.cli` | `pkg/cli` | CLI | `thirtyfour` binary: `driver`, `doctor`, `probe`, `component-gen` (Blood equivalent of `thirtyfour-macros`) |

## Quick Verification

```sh
blood check
blood lint thirtyfour.protocol thirtyfour.cdp thirtyfour.bidi thirtyfour.manager thirtyfour thirtyfour.cli
blood test
```

## License

Dual-licensed under either the [MIT License](LICENSE-MIT) or [Apache License, Version 2.0](LICENSE-APACHE). See [`LICENSE`](LICENSE).
