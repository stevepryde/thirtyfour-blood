# Task-Oriented Recipes

All 12 recipes below follow the `thirtyfour` Blood reliability contract: `thirtyfour.Managed` + `thirtyfour.run_managed` (Direct Chrome CDP by default for Chrome/Edge with zero `chromedriver`, automatic W3C WebDriver fallback for Firefox/Safari/BiDi/`force_webdriver: true`), `query(...)` with `By.Testid(...)` and `.desc(...)`, explicit cardinality (`.single()` / `.first()`), readiness waits (`click_when_ready()` / `wait_until()`), and guaranteed cleanup.

---

## 1. Submit A Login Form

```blood
let form: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("login-form"))
    .desc("login form")
    .single()?

form.query(thirtyfour.protocol.By.Testid("email"))
    .desc("email input")
    .single()?
    .send_keys(thirtyfour.protocol.TypingData.from_str("ada@example.test"))?

form.query(thirtyfour.protocol.By.Testid("password"))
    .desc("password input")
    .single()?
    .send_keys(thirtyfour.protocol.TypingData.from_str("correct horse battery staple"))?

form.query(thirtyfour.protocol.By.Testid("login-submit"))
    .desc("login button")
    .single()?
    .click_when_ready()?

let _ = driver
    .query(thirtyfour.protocol.By.Testid("account-heading"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Welcome, Ada"))
    .and_displayed()
    .desc("signed-in account heading")
    .single()?
```

---

## 2. Exercise A Search Flow

```blood
let form: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("catalogue-search"))
    .desc("catalogue search form")
    .single()?

form.query(thirtyfour.protocol.By.Testid("search-input"))
    .desc("catalogue search input")
    .single()?
    .send_keys(thirtyfour.protocol.TypingData.from_str("webdriver"))?

form.query(thirtyfour.protocol.By.Css("button[type='submit']"))
    .desc("catalogue search button")
    .single()?
    .click_when_ready()?

let results: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("search-results"))
    .desc("catalogue search results")
    .single()?

// `.first()` is intentional when multiple matching rows are allowed.
let _ = results
    .query(thirtyfour.protocol.By.Testid("result-title"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Thirtyfour browser automation"))
    .and_displayed()
    .desc("matching catalogue result title")
    .first()?
```

---

## 3. Interact With An HTML Modal / Dialog

For native JavaScript alerts use `driver.get_alert_text()`, `driver.accept_alert()`, and `driver.dismiss_alert()`. For in-page HTML modals:

```blood
driver
    .query(thirtyfour.protocol.By.Testid("delete-account"))
    .desc("delete account button")
    .single()?
    .click_when_ready()?

let modal: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("delete-account-modal"))
    .and_displayed()
    .desc("delete account confirmation modal")
    .single()?

let _ = modal
    .query(thirtyfour.protocol.By.Testid("modal-title"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Delete account?"))
    .desc("delete account modal title")
    .single()?

modal
    .query(thirtyfour.protocol.By.Testid("cancel-delete"))
    .desc("cancel account deletion button")
    .single()?
    .click_when_ready()?

// Use `.stale()` when the modal unmounts; use `.not_displayed()` if hidden in-place.
modal.wait_until().stale()?
```

---

## 4. Work Inside An iframe

Always restore the top-level browsing context even if an operation inside the iframe fails:

```blood
driver
    .query(thirtyfour.protocol.By.Testid("payment-frame"))
    .desc("payment iframe")
    .single()?
    .enter_frame()?

let frame_res: Result<(), thirtyfour.protocol.WebDriverError> = try {
    driver
        .query(thirtyfour.protocol.By.Testid("pay-now"))
        .desc("pay now button inside payment iframe")
        .single()?
        .click_when_ready()?
    ()
}

let restore_res: Result<(), thirtyfour.protocol.WebDriverError> = try {
    driver.enter_default_frame()?
    ()
}
match (move frame_res, move restore_res) {
    (.Ok(()), .Ok(())) => (),
    (.Ok(()), .Err(err)) => fail err,
    (.Err(err), .Ok(())) => fail err,
    (.Err(body_err), .Err(restore_err)) => fail thirtyfour.protocol.WebDriverError.FatalError {
        msg: "iframe action failed (${std.text.show(body_err)}) and restoring default frame also failed (${std.text.show(restore_err)})",
    },
}

let _ = driver
    .query(thirtyfour.protocol.By.Testid("payment-status"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Payment complete"))
    .and_displayed()
    .desc("completed payment status")
    .single()?
```

---

## 5. Query A Shadow DOM Root

```blood
let host: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("account-menu-host"))
    .desc("account menu shadow host")
    .single()?
let root: thirtyfour.WebElement = host.get_shadow_root()?

root.query(thirtyfour.protocol.By.Testid("open-account-menu"))
    .desc("open account menu button")
    .single()?
    .click_when_ready()?

let _ = root
    .query(thirtyfour.protocol.By.Testid("account-menu"))
    .and_displayed()
    .desc("opened account menu")
    .single()?
```

---

## 6. Upload A File

Use `driver.set_file_input_files(input, [...])` (works identically on both Direct Chrome CDP and W3C WebDriver, never automating OS file pickers):

```blood
let input: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("avatar-file"))
    .desc("avatar file input")
    .single()?
driver.set_file_input_files(input, ["/absolute/path/to/avatar.png"])?

driver
    .query(thirtyfour.protocol.By.Testid("upload-avatar"))
    .desc("upload avatar button")
    .single()?
    .click_when_ready()?

let _ = driver
    .query(thirtyfour.protocol.By.Testid("avatar-status"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Upload complete"))
    .and_displayed()
    .desc("completed avatar upload status")
    .single()?
```

---

## 7. Capture A Screenshot & Bounded Report On Failure

```blood
let collector: thirtyfour.FailureArtifactCollector =
    thirtyfour.FailureArtifactCollector.new(driver)
defer collector.release()

let res: Result<(), thirtyfour.protocol.WebDriverError> = try {
    driver.goto("https://example.test/checkout")?
    let _ = driver
        .query(thirtyfour.protocol.By.Testid("order-confirmation"))
        .with_text(thirtyfour.protocol.StringMatch.exact("Order received"))
        .and_displayed()
        .desc("completed order confirmation")
        .single()?
    ()
}

if res.is_err() {
    let artifacts: thirtyfour.FailureArtifacts = collector.capture_with_driver(driver)
    std.sys.Stdio.eprintln(artifacts.format_report())
    if artifacts.screenshot is .Captured(png_bytes) {
        let _ = try std.sys.Fs.write_atomic("checkout-failure.png", png_bytes.view_of())
    }
}
res?
```

---

## 8. Assert A Table Or List Row

```blood
let table: thirtyfour.WebElement = driver
    .query(thirtyfour.protocol.By.Testid("orders-table"))
    .desc("orders table")
    .single()?

let order_row: thirtyfour.WebElement = table
    .query(thirtyfour.protocol.By.Css("tbody tr[data-order-id='1234']"))
    .desc("row for order 1234")
    .single()?

let _ = order_row
    .query(thirtyfour.protocol.By.Testid("order-status"))
    .with_text(thirtyfour.protocol.StringMatch.exact("Shipped"))
    .and_displayed()
    .desc("shipped status for order 1234")
    .single()?
```

---

## 9. Read Browser And Managed Driver Logs

On Direct Chrome, `driver.browser_log()?` drains CDP `Log.entryAdded` entries and `driver.drain_driver_logs()` drains browser stderr automatically. To opt into classic `chromedriver` with a custom `DriverLogSink` on `WebDriverManager.builder()`:

```blood
let log_sink: thirtyfour.manager.DriverLogSink = thirtyfour.manager.DriverLogSink.new(512u64)
defer log_sink.release()

let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
caps.set_headless()
caps.set_browser_log_level(.All)
let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

let builder = thirtyfour.manager.WebDriverManager.builder()
    .log_sink(log_sink.share())
let options = thirtyfour.ManagedOptions.default()
    .with_force_webdriver(true)
    .with_manager_builder(move builder)

let res: Result<(), thirtyfour.BrowserTestError<thirtyfour.protocol.WebDriverError>> =
    thirtyfour.run_managed_with(
        raw_caps,
        move options,
        |mut driver: thirtyfour.WebDriver| -> Result<(), thirtyfour.protocol.WebDriverError> {
            try {
                driver.goto("data:text/html,<script>console.error('checkout%20failed')</script>")?
                let entries: Vec<thirtyfour.protocol.BrowserLogEntry> = driver.browser_log()?
                driver.drain_driver_logs()
                let driver_lines: Vec<thirtyfour.manager.DriverLogLine> = log_sink.snapshot()
                let _ = (entries.len(), driver_lines.len())
                ()
            }
        },
    )
res?
```

---

## 10. Clear Browser Cache & Throttle Network With CDP (Chromium)

```blood
let cdp: thirtyfour.CdpClient = driver.cdp()
cdp.network_clear_browser_cache()?
let ver: thirtyfour.cdp.VersionInfo = cdp.browser_get_version()?

let slow_3g = thirtyfour.cdp.NetworkConditions {
    offline: false,
    latency: 150u32,
    download_throughput: 50_000i32,
    upload_throughput: 25_000i32,
    connection_type: .Some(.Cellular3G),
}
provide { thirtyfour.CdpHttpTransport(driver.handle()) } {
    try {
        let _ = thirtyfour.cdp.NetworkEmulateNetworkConditions.from_conditions(slow_3g).send()?
    } catch {
        err => fail err.to_webdriver_error(),
    }
}
```

---

## 11. Subscribe To A Cross-Browser BiDi Event

```blood
let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
caps.set_headless()
caps.enable_bidi()
let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

let res: Result<(), thirtyfour.BrowserTestError<thirtyfour.protocol.WebDriverError>> =
    thirtyfour.run_managed(
        raw_caps,
        |mut driver: thirtyfour.WebDriver| -> Result<(), thirtyfour.protocol.WebDriverError> {
            // `enable_bidi()` auto-routes `run_managed` to managed `chromedriver` and
            // guarantees `WebDriver.quit(move driver)` runs even if `bidi_connect()` fails.
            let bidi: thirtyfour.bidi.Session = try {
                driver.bidi_connect()?
            } catch {
                err => return .Err(err),
            }
            let op_res: Result<(), thirtyfour.bidi.Error> = try {
                let ctx: thirtyfour.bidi.BrowsingContextId = bidi.browsing_context_top_level()?
                bidi.subscribe(thirtyfour.bidi.LogEntryAdded.method())?
                let _ = bidi.browsing_context_navigate(
                    ctx,
                    "data:text/html,<script>console.log('bidi%20event');</script>",
                    .Some(.Complete),
                )?
                match bidi.next_event_for(thirtyfour.bidi.LogEntryAdded.method(), 5_000u64)? {
                    .Some(raw) => {
                        let entry: thirtyfour.bidi.LogEntryAdded =
                            thirtyfour.bidi.LogEntryAdded.from_json(raw.params)?
                        let _ = entry.text
                    },
                    .None => fail thirtyfour.bidi.Error.new(
                        thirtyfour.bidi.LogEntryAdded.method(),
                        "timeout",
                        "timed out waiting for log.entryAdded event",
                        .None,
                    ),
                }
                bidi.unsubscribe(thirtyfour.bidi.LogEntryAdded.method())?
                ()
            }
            bidi.close()
            match move op_res {
                .Ok(()) => .Ok(()),
                .Err(err) => .Err(err.to_webdriver_error()),
            }
        },
    )
res?
```

---

## 12. Isolate Multi-Tenant Sessions With Direct Chrome `BrowserContext`s

On default Direct Chrome sessions (`thirtyfour.run_managed`), create separate Playwright-style `BrowserContext`s for isolated cookies and storage inside a single browser instance:

```blood
let default_tab: thirtyfour.protocol.WindowHandle = driver.window()?
let ctx_a: thirtyfour.cdp.BrowserContextId = driver.create_browser_context()?
let ctx_b: thirtyfour.cdp.BrowserContextId = driver.create_browser_context()?

let tab_a: thirtyfour.protocol.WindowHandle = driver.new_tab_in_context(ctx_a)?
let tab_b: thirtyfour.protocol.WindowHandle = driver.new_tab_in_context(ctx_b)?

driver.switch_to_window(tab_a)?
driver.goto("https://example.test")?
driver.add_cookie(thirtyfour.protocol.Cookie.new("session_user", "alice"))?

driver.switch_to_window(tab_b)?
driver.goto("https://example.test")?
driver.add_cookie(thirtyfour.protocol.Cookie.new("session_user", "bob"))?

driver.switch_to_window(default_tab)?
driver.dispose_browser_context(ctx_a)?
driver.dispose_browser_context(ctx_b)?
```
