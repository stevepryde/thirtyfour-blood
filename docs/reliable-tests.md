# Reliable AI-Generated Tests

Use this checklist when asking a coding agent to write or review `thirtyfour` automation in Blood `0.0.27`. It is intentionally compact enough to paste into project-level agent instructions:

```text
- Use thirtyfour.Managed + thirtyfour.run_managed(...) (or run_managed_with)
  for local browsers (Direct Chrome CDP by default for Chrome/Chromium/Edge;
  automatic WebDriverManager fallback for Firefox, Safari, BiDi, or
  force_webdriver). Use thirtyfour.with_managed_runtime(...) when managing
  multiple drivers or when sessions might be leaked. Use WebDriver.new(...)
  or WebDriver.builder(...) only when connecting to an externally managed
  remote Selenium or Grid endpoint.
- Use driver.query(...) / elem.query(...) for normal lookup. Use find() /
  find_all() only for intentional one-shot lookups.
- End unique queries with .single(), and add .desc(...) to important queries.
- Prefer By.Testid(...) or another stable app-owned selector. Avoid generated
  classes, fragile DOM-position chains, and XPath when stable CSS works.
- Never use a fixed sleep for page readiness. Wait with query(),
  click_when_ready(), or wait_until().
- Scope queries through a container element; use Component structs (and
  `thirtyfour component-gen`) for repeated UI areas, calling `.release()` on
  every resolver/component.
- Prefer thirtyfour.run_browser_test(...) in tests; otherwise explicitly
  consume the linear WebDriver via WebDriver.quit(move driver).
- On failure, capture bounded diagnostics before cleanup with
  FailureArtifactCollector (with `defer collector.release()`) rather than
  dumping unbounded page source or raw screenshot bytes.
- Do not share one WebDriver session across independent concurrent flows.
  Share a WebDriverManager to launch separate sessions for parallel tests.
- Keep Chromium-only CDP (`thirtyfour.cdp`) and cross-browser BiDi
  (`thirtyfour.bidi`) behind small boundaries, opt BiDi in via
  `caps.enable_bidi()`, and always close/detach linear WebSocket sessions.
```

## Linear `WebDriver` Ownership (`ARCH-3`, `D-4`)

In Blood `0.0.27`, `WebDriver` is declared `pub linear struct WebDriver`. The compiler rejects any code path that drops a `WebDriver` without explicitly consuming it through one of:

- `thirtyfour.run_managed(caps, test_fn)` / `run_managed_with(caps, options, test_fn)` — recommended default for managed local browser tests (Direct Chrome by default for Chrome/Chromium/Edge).
- `thirtyfour.with_managed_runtime(op)` — fallible `ARCH-3` cleanup boundary for multi-driver or potentially leaking scopes, unconditionally calling `Runtime.shutdown(move rt)` and preserving both body and cleanup failures (`DirectRuntime.Live`'s `drop_direct_registry` is a panic/drop last-resort fallback only).
- `thirtyfour.run_browser_test(setup_fn, test_fn)` — guaranteed cleanup for externally managed (`WebDriver.new`) or custom setup functions.
- `WebDriver.run_and_quit(move driver, op)` — guaranteed cleanup for an already-created driver.
- `WebDriver.quit(move driver)` — sends `DELETE /session/{id}`, waits for temporary Chromium/Edge profile cleanup, releases the `DriverLease`, and shuts down any owned `WebDriverManager`.
- `WebDriver.leak(move driver)` — intentionally leaves the remote session open while still releasing local driver lease handles.

Similarly, `thirtyfour.cdp.Session` and `thirtyfour.bidi.Session` are linear structs that must be consumed via `Session.detach(move s)` / `Session.close(move s)` / `Session.abort(move s)`, and shared-cache types (`ElementResolverSingle`, `ElementResolverMulti`, `FailureArtifactCollector`, `StatusSink`, `DriverLogSink`) expose explicit `.release()` methods suitable for `defer`.

## `BrowserTestError` Precedence Table (`AI-RUN-001..004`)

`run_browser_test` guarantees `WebDriver.quit(move driver)` runs after the test body finishes and never discards the original body error when cleanup also fails:

| Setup (`setup_fn`) | Test body (`test_fn`) | Cleanup (`WebDriver.quit`) | Return value |
| --- | --- | --- | --- |
| Fails (`Err(e)`) | Not executed | Not executed | `Err(BrowserTestError.Setup(e))` |
| Succeeds | Succeeds (`Ok(v)`) | Succeeds | `Ok(v)` |
| Succeeds | Fails (`Err(b)`) | Succeeds | `Err(BrowserTestError.Body(b))` |
| Succeeds | Succeeds (`Ok(_)`) | Fails (`Err(c)`) | `Err(BrowserTestError.Cleanup(c))` |
| Succeeds | Fails (`Err(b)`) | Fails (`Err(c)`) | `Err(BrowserTestError.BodyAndCleanup { body: b, cleanup: c })` |

Inspect either error cleanly with `BrowserTestError.body_error(err)` and `BrowserTestError.cleanup_error(err)`.

## Bounded Failure Diagnostics (`AI-ART-001..004`)

`FailureArtifactCollector.new(driver)` captures six artifacts independently (each is `Artifact.Captured(T)`, `Artifact.Unavailable(ArtifactUnavailable)`, or `Artifact.Disabled`):

- `url` — current page URL
- `title` — document title
- `screenshot` — PNG bytes (`format_report()` prints byte length only, never raw PNG bytes or base64, and redacts raw HTTP error bodies on capture failure)
- `source` — UTF-8-safe middle-truncated page HTML excerpt (default 64 KiB cap)
- `browser_logs` — newest bounded browser console logs (default 200 entries, 4 KiB/entry, 64 KiB total)
- `driver_process_logs` — newest bounded stdout/stderr lines from the managed driver subprocess (when launched via `WebDriverManager` with `StdioMode.Tracing`)

> **Privacy note:** URLs, HTML excerpts, screenshots, and console logs can contain secrets or PII. Disable unneeded fields in `FailureArtifactConfig` and redact before uploading CI artifacts.
