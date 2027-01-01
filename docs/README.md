# Thirtyfour for Blood — Documentation

**Thirtyfour for Blood** is a complete Blood (`0.0.30`) port of [stevepryde/thirtyfour](https://github.com/stevepryde/thirtyfour) (`v0.38.3`) with AWS-LC TLS, strict capability isolation, explicit linear resource ownership, auto-managed local drivers, 12 curated CDP domains, and 11 W3C WebDriver BiDi modules.

## Guides

### Getting Started & AI Automation
- [Getting Started](./getting-started.md) — Blood `0.0.30` setup, `package.blood` dependencies and `grants`, and your first managed browser test.
- [AI/LLM Quickstart](./ai-quickstart.md) — Compact source of truth for AI coding agents writing `thirtyfour` Blood automation.
- [Reliable AI-Generated Tests](./reliable-tests.md) — Copyable agent review checklist, linear `WebDriver` ownership, and `BrowserTestError` 2×2 error precedence.
- [Task-Oriented Recipes](./recipes.md) — All 12 copyable Blood recipes: login, search, modal/dialog, iframes, shadow DOM, file upload, screenshot-on-failure, table/list assertions, browser/driver logs, CDP cache/network, BiDi event subscription, and isolated `BrowserContext`s.

### Core Features
- [Element Queries & Waiting](./queries-and-waiting.md) — `ElementQuery`, `ElementWaiter`, `ElementPollerConfig`, `StringMatch`, and query absence vs. element staleness.
- [Components & `component-gen`](./components.md) — `Component`, `SelectElement`, `ElementResolverSingle` / `ElementResolverMulti`, and the `thirtyfour component-gen` CLI.
- [WebDriver Manager & CLI](./manager.md) — `WebDriverManager`, mirrors, offline mode, startup recovery, graceful shutdown, and `thirtyfour driver` / `doctor` / `probe` CLI commands.

### Browser Protocols
- [Chrome DevTools Protocol (CDP)](./cdp.md) — HTTP `CdpClient`, WebSocket flat-mode `thirtyfour.cdp.Session`, all 12 curated domains, and `WebElement` CDP bridges.
- [W3C WebDriver BiDi](./bidi.md) — WebSocket multiplexed `thirtyfour.bidi.Session`, all 11 modules (63 commands, 24 events), and refcounted subscriptions.

### Migration & AI Discovery
- [Migration Guide](./migration-guide.md) — Translating Rust `thirtyfour`, Selenium, and Playwright to Blood `thirtyfour` (including linear ownership and `D-13` element-config sync).
- [`llms.txt`](./llms.txt) — Concise AI/LLM index of the library and guides.
- [`llms-full.txt`](./llms-full.txt) — Full pasteable AI/LLM guide and reliability contract.

## Runnable Examples

All 7 example packages live under [`examples/`](../examples/) and are checked and linted in CI:
- `examples/basic_wikipedia` — `thirtyfour.run_managed` (Direct Chrome by default, zero `chromedriver`), scoped queries, `click_when_ready`.
- `examples/queries_and_waits` — `.or()`, `.nowait()`, `.wait()`, `.not_exists()`, `.wait_until_gone()`, `ElementWaiter`, `SelectElement`, custom poller.
- `examples/components` — Page-object `Component` structs with `ElementResolverSingle` / `ElementResolverMulti` and `/// @component` annotations.
- `examples/cdp_devtools` — HTTP `CdpClient`, `Network.emulateNetworkConditions`, `WebElement` CDP ID bridges, and WebSocket `thirtyfour.cdp.Session` events.
- `examples/direct_chrome_contexts` — Playwright-style isolated `BrowserContext`s and live WebSocket CDP events on default Direct Chrome.
- `examples/bidi_events` — `enable_bidi()` (auto-routes to `chromedriver`), `browsingContext`, `log.entryAdded`, and `network.beforeRequestSent` interception.
- `examples/remote_and_options` — Opt-in `ManagedOptions.default().with_force_webdriver(true)` with `DriverLogSink`/`StatusSink`, external Selenium `WebDriver.new`, Chrome/Firefox capabilities & preferences, `FailureArtifactCollector`, and shadow DOM.
