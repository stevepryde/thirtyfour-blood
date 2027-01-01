# AI-Friendly Browser Automation (Blood Port Contract)

This specification carries forward the full reliability contract of upstream `thirtyfour`'s `specs/ai-friendly-browser-automation.md` into Blood `0.0.30`.

## Core Requirements

- **AI-AUTO-001..007:** Entry-level examples managing a local browser use `WebDriver.managed(...)`, explicitly call `WebDriver.quit(move driver)`, propagate errors, use polling `driver.query(...)` / `elem.query(...)` with `.desc(...)` and explicit `.single()` / `.first()` cardinality, and describe `find()` / `find_all()` as deliberate one-shot operations.
- **AI-SEL-001..004:** Prefer app-owned `By.Testid(...)` first, then stable semantic `By.Css(...)`, visible text only when copy is under test, and `By.XPath(...)` only when CSS cannot express the target.
- **AI-RUN-001..004:** `run_browser_test` owns session setup, test body, and guaranteed `WebDriver.quit` cleanup. Setup, body, cleanup, and simultaneous body+cleanup failures are distinct variants of `BrowserTestError` (`Setup`, `Body`, `Cleanup`, `BodyAndCleanup`), never discarding the body error when cleanup also fails.
- **AI-ART-001..004:** `FailureArtifactCollector` captures best-effort current URL, page title, screenshot PNG bytes, page source, browser logs, and managed-driver process logs. Each field fails independently without blocking others. Source and log text enforce configurable UTF-8-safe byte/entry bounds (keeping newest log entries), and formatted text reports display screenshot byte length only — never raw bytes or base64 data.
- **AI-INT-001..005:** Canonical interactions remain explicit (described query -> cardinality -> readiness -> action -> visible outcome). No selector-taking generic click-and-type API. Query absence (`not_exists()` -> `bool`, `wait_until_gone()` -> fails on timeout) evaluates current matches across every `.or()` branch and filter without retaining historical matches, distinct from concrete-element `stale()`.
