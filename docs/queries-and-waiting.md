# Element Queries & Waiting

`thirtyfour` splits waiting into two complementary tools:

- **`ElementQuery`** (`driver.query(by)` / `elem.query(by)`) — polls until matching elements **appear** (or **disappear**) with optional fallback selectors, filters, descriptions, and cardinality checks.
- **`ElementWaiter`** (`elem.wait_until()`) — polls until an element **you already have** reaches a target state (displayed, clickable, stale, matching text/attribute/property/CSS value, etc.).

## Selectors (`thirtyfour.protocol.By`)

| Constructor | Wire strategy |
| --- | --- |
| `By.Testid("submit-btn")` | CSS `[data-testid="submit-btn"]` (auto-escaped) |
| `By.Css("form button[type='submit']")` | `css selector` |
| `By.Id("search-form")` | CSS `[id="search-form"]` (auto-escaped) |
| `By.Name("email")` | CSS `[name="email"]` (auto-escaped) |
| `By.ClassName("primary")` | CSS `.primary` |
| `By.Tag("h1")` | `css selector` (CSS `h1`) |
| `By.LinkText("Sign in")` | `link text` |
| `By.PartialLinkText("Docs")` | `partial link text` |
| `By.XPath(".//tr[td='Total']")` | `xpath` |

> Prefer `By.Testid(...)` and stable semantic `By.Css(...)`. Reserve `driver.find(by)` and `driver.find_all(by)` for deliberate one-shot lookups without polling.

## Polling Policies (`ElementPollerConfig`)

Configure the default poller on `WebDriver` via `driver.set_poller(poller)` or `WebDriver.builder(...).poller(poller)`, or override per-query / per-waiter:

```blood
// Default: 20s timeout, 500ms interval
ElementPollerConfig.default()

// Explicit fixed-interval polling
ElementPollerConfig.TimeoutWithInterval { timeout_ms: 10_000u64, interval_ms: 200u64 }

// Exponential backoff
ElementPollerConfig.TimeoutWithIntervalAndBackoff {
    timeout_ms: 15_000u64,
    interval_ms: 100u64,
    factor: 1.5,
}

// Fixed retry count
ElementPollerConfig.NumTriesWithInterval { num_tries: 5u32, interval_ms: 250u64 }

// Immediate one-shot check (no polling)
ElementPollerConfig.NoWait
```

Per-query shorthands: `.wait(timeout_ms, interval_ms)`, `.nowait()`, `.with_poller(cfg)`.

## `ElementQuery` Builders, Branches & Filters

- **Descriptions:** `.desc("checkout submit button")` embeds a human-readable label into `NoSuchElement` and `Timeout` errors.
- **Fallback branches:** `.or(By.Css(...))` adds another selector branch. Subsequent filters attach to the most recently added branch.
- **Built-in boolean filters:** `.and_enabled()`, `.and_not_enabled()`, `.and_selected()`, `.and_not_selected()`, `.and_displayed()`, `.and_not_displayed()`, `.and_clickable()`, `.and_not_clickable()`.
- **String-matcher filters:** `.with_text(m)` / `.without_text(m)`, `.with_id(m)`, `.with_class(m)`, `.with_tag(m)`, `.with_value(m)`, `.with_attribute(name, m)`, `.with_attributes(pairs)`, `.with_property(name, m)`, `.with_css_property(name, m)` (plus `without_*` counterparts).
- **Inline custom predicates (`D-6`):** `query.first_where(|el| ...)` and `query.all_where(|el| ...)` evaluate inline closures on each poll tick.
- **Error tolerance:** `.ignore_errors(true)` treats transient filter errors (such as stale elements mid-re-render) as non-matches during polling.

### Retrievers & Cardinality

| Method | Behavior |
| --- | --- |
| `.single()?` | Requires **exact count == 1**; fails with `NoSuchElement` (with count diagnostic) if 0 or >1 match. |
| `.first()?` / `.first_opt()?` | Returns the first matching element from the first matching branch. |
| `.any()?` / `.any_required()?` | Collects deduplicated matches across **all** `.or()` branches. |
| `.all_from_selector()?` / `.all_from_selector_required()?` | Returns all matches from the first branch that matches. |
| `.exists()?` | Polls until at least one element matches; returns `bool`. |
| `.not_exists()?` | Polls until **zero** elements match across all branches and filters; returns `bool`. |
| `.wait_until_gone()?` | Polls until **zero** elements match; fails with `WebDriverError.Timeout` if still present. |

## `StringMatch`

```blood
thirtyfour.protocol.StringMatch.exact("Saved")
thirtyfour.protocol.StringMatch.contains("error").case_insensitive()
thirtyfour.protocol.StringMatch.word("active")
thirtyfour.protocol.StringMatch.regex("^Order #[0-9]+$")
thirtyfour.protocol.StringMatch.not(thirtyfour.protocol.StringMatch.exact("Loading..."))
```

## `ElementWaiter`

Call `elem.wait_until()` (or `driver.wait_for(elem)` to synchronize with an updated driver poller per `D-13`):

- `.displayed()?` / `.not_displayed()?`
- `.enabled()?` / `.not_enabled()?`
- `.selected()?` / `.not_selected()?`
- `.clickable()?` / `.not_clickable()?`
- `.stale()?`
- `.has_text(m)?` / `.lacks_text(m)?`, `.has_class(m)?`, `.has_attribute(name, m)?`, `.has_property(name, m)?`, `.has_value(m)?`, `.has_css_property(name, m)?`
- `.condition(|el| ...)` for custom inline predicates.

## Query Absence vs. Element Staleness (`AI-INT-005`)

- **`query.not_exists()` / `query.wait_until_gone()`** evaluate **current** DOM matches across every `.or()` branch and filter on each poll tick without retaining historical matches. Use these to verify that *no matching UI* exists (for example, a loading spinner or toast disappeared, even if it was re-rendered or never existed).
- **`elem.wait_until().stale()`** waits for a **specific DOM node handle** you already captured to detach from the document. Use `.stale()` after clicking a button that unmounts a modal or triggers a full page navigation.
