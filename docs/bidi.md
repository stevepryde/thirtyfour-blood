# W3C WebDriver BiDi

`thirtyfour.bidi` implements the cross-browser **W3C WebDriver BiDi** protocol over a multiplexed WebSocket (`http.WsConn`), supporting both Chromium (chromedriver ≥ 115) and Firefox (geckodriver ≥ 0.31).

## Opting In To BiDi

Request BiDi negotiation before creating the session by calling `caps.enable_bidi()` (sets `"webSocketUrl": true`), then connect via `driver.bidi_connect()`:

```blood
let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
caps.set_headless()
caps.enable_bidi()
let driver: thirtyfour.WebDriver =
    thirtyfour.WebDriver.managed_live(caps.into_capabilities())?
let bidi: thirtyfour.bidi.Session = driver.bidi_connect()?
```

`thirtyfour.bidi.Session` is a **linear struct**; always consume it with `bidi.close()` or `bidi.abort()` before quitting `driver`.

## Complete 11-Module Surface (63 Commands, 24 Events) (`D-11`)

| Module | Representative commands & events |
| --- | --- |
| `session` | `session.status`, `session.subscribe`, `session.unsubscribe`, `session.end` |
| `browser` | `browser.close`, `browser.createUserContext`, `browser.getUserContexts`, `browser.removeUserContext`, `browser.getClientWindows`, `browser.setClientWindowState`, `browser.setDownloadBehavior` |
| `browsingContext` | `getTree`, `navigate`, `reload`, `create`, `close`, `activate`, `captureScreenshot`, `setViewport`, `traverseHistory`, `handleUserPrompt`, `locateNodes`, `print`, `setBypassCSP` + 14 lifecycle/navigation/prompt events |
| `emulation` | `setForcedColorsModeThemeOverride`, `setGeolocationOverride`, `setLocaleOverride`, `setNetworkConditions`, `setScreenSettingsOverride`, `setScreenOrientationOverride`, `setUserAgentOverride`, `setScriptingEnabled`, `setTimezoneOverride` |
| `input` | `performActions`, `releaseActions`, `setFiles` + `input.fileDialogOpened` |
| `log` | `log.entryAdded` (event-only module) |
| `network` | `addIntercept`, `removeIntercept`, `continueRequest`, `continueResponse`, `continueWithAuth`, `failRequest`, `provideResponse`, `setCacheBehavior`, `setExtraHeaders`, `addDataCollector`, `removeDataCollector`, `getData`, `disownData` + 5 network events (`beforeRequestSent`, `responseStarted`, `responseCompleted`, `fetchError`, `authRequired`) |
| `permissions` | `permissions.setPermission` |
| `script` | `evaluate`, `callFunction`, `getRealms`, `disown`, `addPreloadScript`, `removePreloadScript` + `script.message`, `script.realmCreated`, `script.realmDestroyed` |
| `storage` | `storage.getCookies`, `storage.setCookie`, `storage.deleteCookies` |
| `webExtension` | `webExtension.install`, `webExtension.uninstall` |

Plus `Session.send_raw(method, params)` for arbitrary BiDi commands.

## Refcounted Subscriptions & FIFO Event Buffering (`D-9`)

- `bidi.subscribe(event_method)?` increments a local reference count and sends `session.subscribe` on the wire only on the `0 -> 1` transition, retaining the returned `subscription` ID.
- `bidi.unsubscribe(event_method)?` decrements the reference count and sends `session.unsubscribe` (by subscription ID when present) only on `1 -> 0`.
- `bidi.next_event(timeout_ms)?` and `bidi.next_event_for(method, timeout_ms)?` drain buffered unsolicited events first; any non-matching events received while waiting for a command response or a specific event method remain buffered in FIFO order.

## Network Interception Example

```blood
let ctx: thirtyfour.bidi.BrowsingContextId = bidi.browsing_context_top_level()?
let added: thirtyfour.bidi.AddInterceptResult = bidi.network_add_intercept(
    thirtyfour.bidi.NetworkAddIntercept {
        phases: [.BeforeRequestSent],
        contexts: [ctx.clone()],
    },
)?
bidi.subscribe(thirtyfour.bidi.BeforeRequestSent.method())?

let body_res: Result<(), thirtyfour.bidi.Error> = try {
    // Trigger navigation asynchronously so the BiDi WebSocket stays free to receive
    // and continue the blocked `network.beforeRequestSent` event.
    let target_url: str = "https://example.com"
    try {
        let _ = driver.execute(
            "setTimeout(function(u){ window.location.href = u; }, 20, arguments[0]);",
            [thirtyfour.protocol.val_str(target_url)],
        )?
    } catch {
        err => fail thirtyfour.bidi.Error.new(
            "browsingContext.navigate",
            "unknown error",
            std.text.show(err),
            .None,
        ),
    }
    let deadline_ns: u64 = std.u64.saturating_add(std.sys.Clock.now(), 5_000_000_000u64)
    let matched: bool = false
    loop {
        let now_ns: u64 = std.sys.Clock.now()
        if now_ns >= deadline_ns {
            break
        }
        let rem_ms: u64 = (deadline_ns - now_ns) / 1_000_000u64
        let wait_ms: u64 = if rem_ms == 0u64 { 1u64 } else { rem_ms }
        match bidi.next_event_for(thirtyfour.bidi.BeforeRequestSent.method(), wait_ms)? {
            .Some(raw) => {
                let ev: thirtyfour.bidi.BeforeRequestSent =
                    thirtyfour.bidi.BeforeRequestSent.from_json(raw.params)?
                if ev.is_blocked {
                    bidi.network_continue_request(thirtyfour.bidi.NetworkContinueRequest {
                        request: ev.request.id,
                    })?
                }
                if ev.request.url == target_url || ev.request.url == "${target_url}/" {
                    matched = true
                    break
                }
            },
            .None => break,
        }
    }
    if !matched {
        fail thirtyfour.bidi.Error.new(
            thirtyfour.bidi.BeforeRequestSent.method(),
            "timeout",
            "timed out waiting for network.beforeRequestSent for $target_url",
            .None,
        )
    }
    ()
}
let unsub_res: Result<(), thirtyfour.bidi.Error> = try {
    bidi.unsubscribe(thirtyfour.bidi.BeforeRequestSent.method())?
    ()
}
let remove_res: Result<(), thirtyfour.bidi.Error> = try {
    bidi.network_remove_intercept(added.intercept)?
    ()
}
// Propagate body, unsubscribe, and intercept-removal failures without dropping any error.
```

See [`examples/bidi_events/main.blood`](../examples/bidi_events/main.blood) for a complete runnable program.
