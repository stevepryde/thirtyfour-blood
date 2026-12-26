# Chrome DevTools Protocol (CDP) & Direct Chrome

`thirtyfour.cdp` and `thirtyfour.chrome` provide first-class Chrome DevTools Protocol access for Chromium-based browsers (Chrome, Chromium, Edge, Opera):

1. **Direct Chrome backend (default for managed Chrome/Chromium/Edge via `thirtyfour.run_managed`):** Launches the browser directly over a persistent CDP WebSocket with **zero `chromedriver`**, unlocking fast startup and Playwright-style isolated `BrowserContext`s (`driver.create_browser_context()`, `driver.new_tab_in_context(ctx)`, `driver.dispose_browser_context(ctx)`).
2. **Command bridge (`driver.cdp()` / `CdpClient`)** — sends typed or raw CDP commands over `POST /session/{id}/goog/cdp/execute` (dispatched in-process on Direct Chrome or over HTTP on `chromedriver`) with zero extra sockets.
3. **WebSocket flat-mode session (`driver.cdp_connect()` / `thirtyfour.cdp.Session`)** — attaches to the page target in flat mode (`Target.attachToTarget { flatten: true }`) for low-latency commands and live event subscriptions (works seamlessly on both Direct Chrome and `chromedriver`).

> **Portability note:** CDP is Chromium-only. Keep CDP calls behind a small helper boundary when a test suite also runs on Firefox (use [WebDriver BiDi](./bidi.md) for cross-browser events and interception).

## Curated 12 CDP Domains (`D-11`)

1. `browser` (`Browser.getVersion`, `Browser.close`, `Browser.setDownloadBehavior`, ...)
2. `dom` (`DOM.enable`, `DOM.getDocument`, `DOM.querySelector`, `DOM.describeNode`, `DOM.requestNode`, `DOM.resolveNode`, `DOM.getBoxModel`, ...)
3. `emulation` (`Emulation.setDeviceMetricsOverride`, `Emulation.setUserAgentOverride`, `Emulation.setGeolocationOverride`, `Emulation.setLocaleOverride`, `Emulation.setTimezoneOverride`, `Emulation.setEmulatedMedia`, ...)
4. `fetch` (`Fetch.enable`, `Fetch.disable`, `Fetch.continueRequest`, `Fetch.fulfillRequest`, `Fetch.failRequest`, `Fetch.requestPaused`, ...)
5. `input` (`Input.dispatchKeyEvent`, `Input.dispatchMouseEvent`, `Input.insertText`)
6. `log` (`Log.enable`, `Log.disable`, `Log.clear`, `Log.entryAdded`)
7. `network` (`Network.enable`, `Network.clearBrowserCache`, `Network.clearBrowserCookies`, `Network.emulateNetworkConditions`, `Network.setExtraHTTPHeaders`, `Network.getResponseBody`, `Network.requestWillBeSent`, ...)
8. `page` (`Page.enable`, `Page.navigate`, `Page.captureScreenshot`, `Page.printToPDF`, `Page.setLifecycleEventsEnabled`, `Page.loadEventFired`, `Page.lifecycleEvent`, ...)
9. `performance` (`Performance.enable`, `Performance.getMetrics`)
10. `runtime` (`Runtime.enable`, `Runtime.evaluate`, `Runtime.consoleAPICalled`, `Runtime.exceptionThrown`, ...)
11. `storage` (`Storage.clearDataForOrigin`, `Storage.clearCookies`; other commands such as `Storage.getCookies` and `Storage.setCookies` are available via the `send_raw` escape hatch)
12. `target` (`Target.getTargets`, `Target.attachToTarget`, `Target.detachFromTarget`, `Target.createTarget`, `Target.closeTarget`, ...)

Plus a raw escape hatch (`CdpClient.send_raw(method, params)` and `Session.send_raw(method, params)`) for any command outside the curated set. Empty params are always coerced to `{}` (`ARCH-4`), and exact CDP casing including SCREAMING acronyms (`documentURL`, `baseURL`, `outerHTML`, `printToPDF`, `setExtraHTTPHeaders`) is preserved.

## HTTP `CdpClient` Example

```blood
let cdp: thirtyfour.CdpClient = driver.cdp()
let ver: thirtyfour.cdp.VersionInfo = cdp.browser_get_version()?
cdp.network_clear_browser_cache()?
let raw: std.json.Value = cdp.send_raw("Browser.getVersion", thirtyfour.protocol.obj_empty())?
```

You can also invoke any typed CDP command struct over HTTP by providing `thirtyfour.CdpHttpTransport(driver.handle())`:

```blood
provide { thirtyfour.CdpHttpTransport(driver.handle()) } {
    try {
        let _ = thirtyfour.cdp.NetworkEmulateNetworkConditions
            .from_conditions(thirtyfour.cdp.NetworkConditions {
                offline: false,
                latency: 100u32,
                download_throughput: 250_000i32,
                upload_throughput: 100_000i32,
                connection_type: .Some(.Cellular4G),
            })
            .send()?
    } catch {
        err => fail err.to_webdriver_error(),
    }
}
```

## `WebElement` CDP Bridges

Bridge any WebDriver `WebElement` into CDP object/DOM handles cleanly (temporary `window` stash keys are always deleted, even on error):

```blood
let elem: thirtyfour.WebElement = driver.query(thirtyfour.protocol.By.Tag("h1")).single()?
let remote_id: thirtyfour.cdp.RemoteObjectId = elem.cdp_remote_object_id()?
let backend_id: thirtyfour.cdp.BackendNodeId = elem.cdp_backend_node_id()?
```

## WebSocket `thirtyfour.cdp.Session` & Events

`thirtyfour.cdp.Session` is a **linear struct** owning a live `http.WsConn`. Any events arriving while waiting for a command response are buffered in FIFO order (`D-9`) so subscribers never miss events. Always consume the session with `ws.detach()?`, `ws.close()`, or `ws.abort()`.

```blood
let ws: thirtyfour.cdp.Session = driver.cdp_connect()?
let res: Result<(), thirtyfour.cdp.Error> = try {
    ws.network_enable()? // idempotent until network_disable()
    let _ = ws.page_navigate(thirtyfour.cdp.PageNavigate { url: "https://example.com" })?
    match ws.next_event_for(thirtyfour.cdp.NetworkRequestWillBeSent.method(), 5_000u64)? {
        .Some(raw) => {
            let ev = thirtyfour.cdp.NetworkRequestWillBeSent.from_json(raw.params)?
            let _ = ev.document_url
        },
        .None => fail thirtyfour.cdp.Error.new(
            thirtyfour.cdp.NetworkRequestWillBeSent.method(),
            -32000i32,
            "timed out waiting for Network.requestWillBeSent event",
            .None,
        ),
    }
    ()
}
let detach_res: Result<(), thirtyfour.cdp.Error> = try { ws.detach()? }
match (move res, move detach_res) {
    (.Ok(()), .Ok(())) => (),
    (.Ok(()), .Err(detach_err)) => fail detach_err.to_webdriver_error(),
    (.Err(body_err), .Ok(())) => fail body_err.to_webdriver_error(),
    (.Err(body_err), .Err(detach_err)) => fail thirtyfour.protocol.WebDriverError.FatalError {
        msg: "CDP session failed (${std.text.show(body_err)}) and detach also failed (${std.text.show(detach_err)})",
    },
}
```

## Isolated `BrowserContext`s (Direct Chrome)

On default Direct Chrome sessions (`driver.is_direct_chrome() == true`), you can create Playwright-style isolated browser contexts with separate cookies, storage, and caches inside a single Chrome process:

```blood
let ctx: thirtyfour.cdp.BrowserContextId = driver.create_browser_context()?
let tab: thirtyfour.protocol.WindowHandle = driver.new_tab_in_context(ctx)?
driver.switch_to_window(tab)?
driver.goto("https://example.com")?
driver.add_cookie(thirtyfour.protocol.Cookie.new("tenant", "alpha"))?
// ...
driver.dispose_browser_context(ctx)?
```

See [`examples/cdp_devtools/main.blood`](../examples/cdp_devtools/main.blood) and [`examples/direct_chrome_contexts/main.blood`](../examples/direct_chrome_contexts/main.blood) for complete runnable programs.
