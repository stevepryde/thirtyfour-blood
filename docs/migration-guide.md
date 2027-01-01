# Migration Guide (Rust `thirtyfour`, Selenium, & Playwright → Blood `thirtyfour`)

This guide maps familiar concepts from Rust `thirtyfour`, Selenium, and Playwright to Blood `0.0.30`'s `thirtyfour` API, calling out Blood-specific ownership and architectural differences explicitly.

## 1. From Rust `thirtyfour` (`v0.38.3`)

| Rust `thirtyfour` | Blood `thirtyfour` | Notes |
| --- | --- | --- |
| `#[tokio::main]` + `.await?` | `provide { std.sys.Host, thirtyfour.tls_backend.TlsBackend, std.tasks.Tasks = std.tasks.PoolTasks, thirtyfour.Managed }` + `?` | Direct-style effects (`needs { ... } fails { ... }`); Blood 0.0.30 requires a `tls.Tls` layer at `main`/`test` (`TlsBackend` = AWS-LC) |
| `WebDriver::managed(caps).await?` | `thirtyfour.run_managed(caps, \|mut driver\| => ...)` | Defaults to Direct Chrome CDP (zero `chromedriver`) for Chrome/Edge; auto-routes Firefox/Safari/BiDi/`force_webdriver: true` to `thirtyfour.manager` |
| `driver.quit().await?` | `thirtyfour.WebDriver.quit(move driver)?` | `WebDriver` is a `linear struct` (`ARCH-3`, `D-4`); compiler enforces explicit `quit`, `leak`, `run_managed`, or `run_browser_test` |
| `By::Testid("x")` / `By::Css("...")` | `thirtyfour.protocol.By.Testid("x")` / `By.Css("...")` | Dot paths instead of `::` |
| `elem.send_keys("abc").await?` | `elem.send_keys(TypingData.from_str("abc"))?` or `elem.send_keys_str("abc")?` | Explicit `TypingData` or `send_keys_str` helper |
| `query.and_filter(\|el\| ...)` | Built-in `ElementCondition` filters or inline `query.first_where(\|el\| ...)` / `query.all_where(\|el\| ...)` | Blood `0.0.30` closures are second-class (`D-6`) |
| `#[derive(Component)]` (`thirtyfour-macros`) | `/// @component` + `thirtyfour component-gen` CLI | Identical selector & mutual-exclusion validation rules (`D-8`) |
| `ElementResolver<WebElement>` / `ElementResolver<Vec<WebElement>>` | `ElementResolverSingle` / `ElementResolverMulti` | Descriptor-driven `QuerySpec` + explicit `.release()` (`D-7`) |
| `driver.set_config(...)` mutates `Arc<Mutex<...>>` | `driver.set_config(...)` updates newly created handles; sync pre-existing elements via `D-13` helpers | See `D-13` section below |
| Cargo features (`manager`, `cdp-events`, `bidi`) | Separate Blood packages (`thirtyfour.manager`, `thirtyfour.chrome`, `thirtyfour.cdp`, `thirtyfour.bidi`) | Package-level capability isolation (`D-1`) |
| `driver.bidi().await?` + `StreamExt::next` | `driver.bidi_connect()?` + `bidi.subscribe(...)` + `bidi.next_event_for(...)` + `bidi.close()` | Linear `Session` with FIFO event buffer (`D-9`) |

### Linear Ownership (`D-4`)

Blood 0.0.30 `http` no longer re-attaches `Authorization`, `Proxy-Authorization`, or `Cookie` after a cross-origin redirect that stripped them (`strip_sensitive_cross_origin`). Remote WebDriver clients that followed HTTPS redirects with `Client.Bearer` / default Authorization headers must send those headers on the post-redirect request themselves if the new origin still needs them.

Unlike Rust's `Drop` (which cannot run async cleanup reliably), Blood's `WebDriver`, `thirtyfour.cdp.Session`, and `thirtyfour.bidi.Session` are `linear struct` types. Every control-flow path must consume them explicitly (`WebDriver.quit(move driver)`, `WebDriver.leak(move driver)`, `run_browser_test`, `Session.detach(move s)`, `Session.close(move s)`). Shared-cache helpers (`ElementResolverSingle`, `ElementResolverMulti`, `FailureArtifactCollector`, `StatusSink`, `DriverLogSink`) provide `.release()` for deterministic `defer` cleanup.

### Pre-Existing `WebElement` Config Sync (`D-13`)

In Blood `0.0.30`, `Shared<T>` is strictly linear. Storing a shared mutex inside `SessionHandle` would force every `WebElement` and `Vec<WebElement>` to be linear. Instead, `SessionHandle` is a plain value type:

- Calling `driver.set_config(cfg)` or `driver.set_poller(poller)` automatically applies to all **newly returned** handles and elements from `driver`.
- For **pre-existing** `WebElement` values captured before updating `driver`'s config, use the explicit sync helpers:
  - `driver.sync_element(elem)`
  - `driver.query_from(elem, by)`
  - `driver.wait_for(elem)`
  - `elem.with_config(cfg)` / `elem.with_poller(poller)`
  - `elem.query_with(by, cfg)` / `elem.wait_until_with(cfg)`

## 2. From Selenium WebDriver

| Selenium | Blood `thirtyfour` |
| --- | --- |
| `new ChromeDriver()` / WebDriverManager | `thirtyfour.run_managed(DesiredCapabilities.chrome().into_capabilities(), ...)` |
| Force `chromedriver` instead of Direct Chrome | `thirtyfour.run_managed_with(caps, ManagedOptions.default().with_force_webdriver(true), ...)` |
| `new RemoteWebDriver(url, opts)` | `thirtyfour.WebDriver.new(url, caps)?` or `WebDriver.builder(url, caps).connect()?` |
| `driver.findElement(...)` + `WebDriverWait` | `driver.query(By.Testid("...")).desc("...").single()?` |
| `ExpectedConditions.elementToBeClickable` + `.click()` | `elem.click_when_ready()?` or `elem.wait_until().clickable()?; elem.click()?` |
| `ExpectedConditions.stalenessOf(el)` | `elem.wait_until().stale()?` |
| `ExpectedConditions.invisibilityOfElementLocated` | `driver.query(by).wait_until_gone()?` or `elem.wait_until().not_displayed()?` |
| `new Select(elem)` | `thirtyfour.SelectElement.new(elem)?` |
| `new Actions(driver)` | `driver.action_chain()` |
| `driver.switchTo().frame(el)` / `.defaultContent()` | `iframe.enter_frame()?` / `driver.enter_default_frame()?` |

## 3. From Playwright

| Playwright | Blood `thirtyfour` |
| --- | --- |
| `browser.newContext()` / `context.newPage()` | `driver.create_browser_context()?` + `driver.new_tab_in_context(ctx)?` + `driver.dispose_browser_context(ctx)?` (Direct Chrome) |
| `page.getByTestId('save')` | `driver.query(By.Testid("save")).desc("save button").single()?` |
| `locator.first()` | `driver.query(by).first()?` |
| `locator.click()` (auto-waits) | `driver.query(by).single()?.click_when_ready()?` |
| `await expect(locator).toBeVisible()` | `driver.query(by).and_displayed().single()?` |
| `await expect(locator).toHaveText('Saved')` | `driver.query(by).with_text(StringMatch.exact("Saved")).and_displayed().single()?` |
| `await expect(locator).toBeHidden()` / detached | `driver.query(by).wait_until_gone()?` or `elem.wait_until().stale()?` |
| `page.frameLocator(...)` | `iframe.enter_frame()?` ... `driver.enter_default_frame()?` |
| `page.route(...)` (network intercept) | BiDi `network_add_intercept` + `network_continue_request` (cross-browser) or CDP `Fetch.enable` (Chromium) |

### APIs That Do Not Exist (Do Not Invent)

- There is no selector-taking `driver.click(selector)` or `driver.fill(selector, text)` API (`AI-INT-001`): always query explicitly (`driver.query(...).desc(...).single()?`) then act (`click_when_ready()`, `send_keys(...)`).
- There is no automatic frame-restore RAII guard: always capture the inner result and call `driver.enter_default_frame()?`.
- There is no implicit async `Drop` on `WebDriver`: always use `run_managed(...)`, `run_browser_test(...)`, or explicit `WebDriver.quit(move driver)?`.
