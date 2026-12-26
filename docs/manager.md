# WebDriver Manager & CLI

`thirtyfour.manager` automatically detects your installed local browser, resolves a matching WebDriver release, downloads and extracts the archive in pure Blood (`http`, `zip`, `tar`, `std.compress.gzip`), publishes it atomically into a local cache, spawns the driver subprocess, verifies `/status` readiness, and performs graceful shutdown.

## Plug-And-Play Managed Sessions

For most tests, call `thirtyfour.WebDriver.managed_live(caps)`:

```blood
let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
caps.set_headless()
let driver: thirtyfour.WebDriver =
    thirtyfour.WebDriver.managed_live(caps.into_capabilities())?
// ...
thirtyfour.WebDriver.quit(move driver)?
```

## Customizing `WebDriverManager`

Build a shared `WebDriverManager` to reuse one live driver process across multiple sessions (or configure mirrors, version strategy, timeouts, and observability sinks):

```blood
let status_sink = thirtyfour.manager.StatusSink.new(256u64)
defer status_sink.release()
let log_sink = thirtyfour.manager.DriverLogSink.new(2048u64)
defer log_sink.release()

let mgr: thirtyfour.manager.WebDriverManager = thirtyfour.manager.WebDriverManager.builder()
    .match_local()                                // default: MatchLocalBrowser (.latest(), .exact("..."), .from_caps())
    .cache_dir("/var/cache/thirtyfour/drivers")   // optional cache override
    .host("127.0.0.1")
    .ready_timeout_ms(30_000u64)
    .shutdown_timeout_ms(10_000u64)
    .status_sink(status_sink.share())
    .log_sink(log_sink.share())
    .build()

// Acquire sessions via WebDriver.managed_with_manager(mgr, caps, config)
// When finished, cleanly shut down all managed drivers:
mgr.shutdown_all()?
```

## Version Strategies

- `DriverVersion.MatchLocalBrowser` (`.match_local()`, default): probes the local Chrome, Firefox, or Edge binary (`--version` on POSIX, PE ProductVersion on Windows) and picks a compatible driver (using Chrome for Testing metadata for Chrome, the embedded geckodriver compatibility table for Firefox, or Microsoft Edge WebDriver feeds for Edge).
- `DriverVersion.Latest` (`.latest()`): fetches the latest stable driver release (or newest cached driver when offline).
- `DriverVersion.Exact { version }` (`.exact("126.0.6478.126")`): pins an exact version (or major version for Chrome/Edge).
- `DriverVersion.FromCapabilities` (`.from_caps()`): reads `browserVersion` from the requested capabilities.

## Corporate Mirrors & Offline Mode

- **Mirrors (`MirrorConfig`):** Override `chrome_metadata_mirror(...)`, `geckodriver_metadata_mirror(...)`, `geckodriver_downloads_mirror(...)`, and `edge_downloads_mirror(...)` on `WebDriverManagerBuilder`. Downloads enforce HTTPS by default (`D-10`) and validate every extracted version segment against path traversal.
- **Offline mode (`.offline()`):** Never opens network sockets. Resolves only from valid, executable cached binaries under `<cache_dir>/<driver>/<version>/<platform>/<exe>` and fails with `Error.Offline` if none match.

## Startup Recovery & Graceful Shutdown (`ARCH-7`)

- **Driver readiness retry:** If a newly spawned Chromium or Edge driver times out on `/status`, the manager reaps the process and retries once automatically.
- **Session creation retry:** Transient Selenium HTTP 500 or Chromium missing `DevToolsActivePort` errors are retried once during session creation.
- **Graceful shutdown:** On `WebDriver.quit(move driver)`, the lease waits within `shutdown_timeout_ms` (default 10 s) for temporary Chromium/Edge profile directory cleanup and clean driver exit before force-killing and reaping.

## `thirtyfour` CLI Reference (`thirtyfour.cli`)

Build the standalone CLI binary from the workspace root:

```sh
blood build thirtyfour.cli.main -o out/thirtyfour
```

### Commands

```sh
# Diagnose host platform, installed browsers, and cached drivers
./out/thirtyfour doctor [--cache-dir DIR] [--json]

# Inspect or manage the local driver cache
./out/thirtyfour driver cache-dir [--cache-dir DIR]
./out/thirtyfour driver list [--cache-dir DIR] [--json]
./out/thirtyfour driver install <chrome|firefox|edge> [--version latest|match-local|<exact>] [--cache-dir DIR] [--offline]
./out/thirtyfour driver clean [--browser chrome|firefox|edge] [--cache-dir DIR]

# Probe GET <url>/status on a running WebDriver server (exit 0 if ready=true, 1 otherwise)
./out/thirtyfour probe http://127.0.0.1:9515 [--timeout-ms 5000] [--json]

# Generate Blood Component code from /// @component structs
./out/thirtyfour component-gen path/to/components.blood [--out path/to/gen.blood | --check path/to/gen.blood]

# Version and help
./out/thirtyfour version
./out/thirtyfour --help
```

`driver clean` only removes the known browser subdirectories (`chromedriver`, `geckodriver`, `msedgedriver`) inside a validated absolute, non-symlinked `<cache-dir>`, preserving `.lock` files (for cross-process exclusion) and leaving unrelated files untouched.
