# Getting Started

This guide walks through installing Blood `0.0.27`, declaring `thirtyfour` in your workspace and package manifests, and running your first managed browser test.

## Prerequisites

1. **Blood `0.0.27` toolchain:**
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.27/tools/install/install.sh
   BLOOD_VERSION=0.0.27 sh install.sh
   export PATH="$HOME/.blood/bin:$PATH"
   blood --version
   ```
2. **A local browser:** Install Google Chrome (default), Chromium, Microsoft Edge, or Firefox.
   - **Chrome, Chromium, and Edge** run directly over Chrome DevTools Protocol (`thirtyfour.chrome`) by default via `thirtyfour.run_managed(...)` — **zero `chromedriver` or `msedgedriver` download required**, faster startup, and Playwright-style `BrowserContext` isolation.
   - **Firefox, Safari, W3C BiDi (`caps.enable_bidi()`), `debuggerAddress`, and explicit `ManagedOptions.default().with_force_webdriver(true)`** automatically route through `thirtyfour.manager` (auto-downloading and caching `geckodriver` / `chromedriver` / `msedgedriver` as needed).
   - **Remote Selenium / Grid URLs** are externally managed (not owned by `thirtyfour.manager`) — connect to them with `WebDriver.new(server_url, caps)` or `WebDriver.builder(server_url, caps)`.

## Workspace & Package Configuration

In your `workspace.blood`, include the Blood `0.0.27` `http` grants (`source:` is required on every root `Grant`). Do **not** add `Grant { via: ["http", "tls"], ... }`: packages that name `tls.Tls` or provide `tls.Unaudited` / `thirtyfour.DefaultTls` must take a direct `Dep { name: "tls", source: .Blood, caps: [.Fs] }` instead.

```blood
Workspace {
    toolchain: "0.0.27"
    members: ["pkg/*"]
    grants: [
        Grant { source: .Blood, via: ["http", "schedule"], caps: [.Clock] }
        Grant { source: .Blood, via: ["http", "tls.io"], caps: [.Fs, .Net] }
    ]
}
```

In your `package.blood`, depend on `thirtyfour` and `thirtyfour.protocol` (and optionally `thirtyfour.cdp`, `thirtyfour.bidi`, or `thirtyfour.manager` when using those APIs directly):

```blood
Package {
    name: "my_app.e2e"
    entry: "my_app.e2e.main"
    caps: [.Fs, .Net, .Process, .Env, .Stdio, .Clock, .Random, .Scheduler]
    deps: [
        Dep {
            name: "thirtyfour"
            source: .Path { path: "../thirtyfour-blood/pkg/thirtyfour" }
            caps: [.Fs, .Net, .Process, .Env, .Clock, .Random, .Scheduler]
        }
        Dep {
            name: "thirtyfour.protocol"
            source: .Path { path: "../thirtyfour-blood/pkg/protocol" }
        }
    ]
}
```

> **Capability isolation (`ARCH-1`, `ARCH-2`):** Pure protocol logic (`thirtyfour.protocol`) requires `caps: []`. Only packages performing browser I/O need OS capabilities.

## Your First Managed Browser Test

```blood
namespace my_app.e2e

pub fn main() -> u8 {
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, thirtyfour.Managed } {
        let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
        caps.set_headless()
        let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

        let res = thirtyfour.run_managed(
            raw_caps,
            |mut driver: thirtyfour.WebDriver| -> Result<str, thirtyfour.protocol.WebDriverError> {
                try {
                    driver.goto("https://example.com")?
                    let heading: thirtyfour.WebElement = driver
                        .query(thirtyfour.protocol.By.Tag("h1"))
                        .desc("page heading")
                        .single()?
                    heading.text()?
                }
            },
        )

        match move res {
            .Ok(text) => {
                let _ = try std.sys.Stdio.write_out(std.bytes.of_str("Heading: $text\n").view_of())
                0u8
            },
            .Err(err) => {
                std.sys.Stdio.eprintln("test failed: ${std.text.show(err)}")
                1u8
            },
        }
    }
}
```

### What Happened

1. `provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks, thirtyfour.Managed }` wires Blood's host services, task pool, and `thirtyfour.Managed` (`DirectRuntime.Live` + `WebDriverHttp.Managed` + `thirtyfour.DefaultTls`), routing `direct://` in-process over CDP and `http(s)://` over `http.ClientFetch`. Blood `0.0.27` has no default TLS layer; `DefaultTls` currently provides `tls.Unaudited` (see [TLS backend](#tls-backend)).
2. `thirtyfour.run_managed(raw_caps, ...)` detects Chrome and launches it directly via `thirtyfour.chrome` (zero `chromedriver`). Pass `ManagedOptions.default().with_force_webdriver(true)` to `thirtyfour.run_managed_with(...)` if you want classic `chromedriver` instead.
3. `driver.query(...).desc(...).single()?` polls until exactly one matching element appears (failing with a descriptive diagnostic if 0 or >1 match).
4. `thirtyfour.run_managed(...)` unconditionally runs `WebDriver.quit(move driver)` on both success and failure, preserving both body and cleanup errors in `BrowserTestError.BodyAndCleanup`.

## TLS backend

Blood `0.0.27` moved TLS onto an explicit `tls.Tls` capability. `http.ClientFetch`, `http.WsConn`, and `http.Socket` now `needs { tls.Tls }`, and there is no default layer on `std.sys.Host`.

Provide the backend **once** at `main` / `test` (or via `thirtyfour.Managed`):

| Entry | How TLS is provided |
| --- | --- |
| `thirtyfour.Managed` | Includes `thirtyfour.DefaultTls` |
| CLI / custom `main` | `provide { ..., thirtyfour.DefaultTls }` or `tls.Unaudited` |
| Package tests without `thirtyfour` | `provide { ..., tls.Unaudited }` |

`thirtyfour.DefaultTls` is the one-line switch. Blood `0.0.27` does **not** ship `tls.awslc` (that backend is a draft in [anomalyco/blood#12067](https://github.com/anomalyco/blood/pull/12067)). `tls.openssl` exists but is Linux-only and requires `allow_ffi: true`, which this workspace forbids (`D-2`). Until AWS-LC lands, `DefaultTls` is `{ tls.Unaudited }` (pure Blood, Linux + macOS).

Thread `needs { tls.Tls }` through helpers; do not wrap individual helpers in their own `provide { tls.Unaudited }` (handles are scoped per `provide` block).

Silent Blood `0.0.27` HTTP change that matters for WebDriver clients: cross-origin redirects no longer re-attach sensitive headers such as `Authorization` after they are stripped.

## Next Steps

- Read the [AI/LLM Quickstart](./ai-quickstart.md) and [Reliable AI-Generated Tests](./reliable-tests.md) checklist.
- Copy a starting point from [Task-Oriented Recipes](./recipes.md).
- Inspect your local setup with `thirtyfour doctor`.
