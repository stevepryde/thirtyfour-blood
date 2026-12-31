# AI/LLM Quickstart

Use this page as the compact source of truth when writing or reviewing `thirtyfour` browser automation in Blood `0.0.29`. It collects the reliable defaults in one place and links to deeper guides when needed.

## Minimal Setup

Declare `thirtyfour`, `thirtyfour.protocol`, `tls`, and `thirtyfour.tls_backend` in `package.blood`, provide `std.sys.Host`, `thirtyfour.tls_backend.TlsBackend`, `std.tasks.PoolTasks`, and `thirtyfour.Managed` once at the root, and launch local browsers via `thirtyfour.run_managed(caps, ...)` (which launches Chrome/Chromium/Edge directly via CDP with zero `chromedriver`, and automatically routes Firefox, Safari, BiDi, `debuggerAddress`, or `ManagedOptions.default().with_force_webdriver(true)` through `thirtyfour.manager`). Use `WebDriver.new(server_url, caps)` or `WebDriver.builder(server_url, caps)` only when an external Selenium or Grid service owns the driver lifecycle.

## Starter Test

```blood
namespace my_app.tests

pub fn saves_profile_settings() -> Result<(), thirtyfour.BrowserTestError<thirtyfour.protocol.WebDriverError>>
    needs { thirtyfour.DirectRuntime, thirtyfour.WebDriverHttp, std.sys.Env, std.sys.Fs, std.sys.Process, std.sys.Net, std.sys.Clock, std.sys.Poll, std.sys.Random, std.sys.TlsRoots, std.sys.Dns, std.sys.Stdio, tls.Tls } {
    let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
    caps.set_headless()
    let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

    thirtyfour.run_managed(
        raw_caps,
        |mut driver: thirtyfour.WebDriver| -> Result<(), thirtyfour.protocol.WebDriverError> {
            let collector: thirtyfour.FailureArtifactCollector =
                thirtyfour.FailureArtifactCollector.new(driver)
            defer collector.release()

            let res: Result<(), thirtyfour.protocol.WebDriverError> = try {
                driver.goto("https://example.test/settings")?

                let form: thirtyfour.WebElement = driver
                    .query(thirtyfour.protocol.By.Testid("profile-settings"))
                    .desc("profile settings form")
                    .single()?

                form.query(thirtyfour.protocol.By.Testid("display-name"))
                    .desc("display name input")
                    .single()?
                    .send_keys(thirtyfour.protocol.TypingData.from_str("Ada"))?

                let save_btn: thirtyfour.WebElement = form
                    .query(thirtyfour.protocol.By.Testid("save-profile"))
                    .desc("save profile button")
                    .single()?
                save_btn.click_when_ready()?

                // Assert the user-visible outcome; polling replaces fixed sleeps.
                let _ = driver
                    .query(thirtyfour.protocol.By.Testid("settings-status"))
                    .with_text(thirtyfour.protocol.StringMatch.exact("Saved"))
                    .and_displayed()
                    .desc("saved settings status")
                    .single()?
                ()
            }

            if res.is_err() {
                let artifacts: thirtyfour.FailureArtifacts =
                    collector.capture_with_driver(driver)
                std.sys.Stdio.eprintln(artifacts.format_report())
            }
            res
        },
    )
}
```

## Six Crisp Rules For Generated Automation

1. **Prefer `By.Testid(...)` first**, then stable semantic `By.Css(...)`. Match visible text only when copy is under test; use `By.XPath(...)` only when CSS cannot express the target.
2. **Use `query(...)` for normal lookup**, `.single()` when uniqueness is a page contract (or `.first()` when picking from many), and `.desc(...)` on important user-facing elements. Reserve `find()` / `find_all()` for intentional one-shot lookups.
3. **Never use fixed sleeps for page readiness.** Poll for observable state with `query(...)`, `click_when_ready()`, or `elem.wait_until()`.
4. **Scope queries through containers or `Component` structs**, and assert a user-visible outcome rather than only checking that a click returned.
5. **Respect linear ownership via `run_managed(...)` / `run_browser_test(...)`.** `WebDriver` is a `linear struct`: always consume it through `run_managed(...)`, `run_managed_with(...)`, `run_browser_test(...)`, or explicit `WebDriver.quit(move driver)`. Never share one session across independent concurrent flows (use `driver.create_browser_context()` + `driver.new_tab_in_context(ctx)` for fast cookie/storage isolation on Direct Chrome, or separate sessions per task).
6. **Capture bounded failure diagnostics before cleanup.** Attach `FailureArtifactCollector.new(driver)` (with `defer collector.release()`), call `collector.capture_with_driver(driver)` on failure, and print `artifacts.format_report()` (which reports PNG byte count only — never raw bytes or base64).

Apply the copyable [Reliable AI-Generated Tests](./reliable-tests.md) checklist as a review gate before accepting generated tests.

## Deeper Documentation

- [Reliable AI-Generated Tests](./reliable-tests.md)
- [Task-Oriented Recipes](./recipes.md)
- [Element Queries & Waiting](./queries-and-waiting.md)
- [Components & `component-gen`](./components.md)
- [WebDriver Manager & CLI](./manager.md)
- [Chrome DevTools Protocol (CDP)](./cdp.md)
- [W3C WebDriver BiDi](./bidi.md)
- [Migration Guide](./migration-guide.md)
