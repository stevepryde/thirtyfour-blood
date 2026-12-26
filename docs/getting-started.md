# Getting Started

This guide walks through installing Blood `0.0.22`, declaring `thirtyfour` in your workspace and package manifests, and running your first managed browser test.

## Prerequisites

1. **Blood `0.0.22` toolchain:**
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.22/tools/install/install.sh
   sh install.sh
   export PATH="$HOME/.blood/bin:$PATH"
   blood --version
   ```
2. **A local browser:** Install Google Chrome (default), Firefox, or Microsoft Edge. `thirtyfour.manager` automatically detects your browser version and downloads a matching driver binary (`chromedriver`, `geckodriver`, or `msedgedriver`) into the local cache on first run.

## Workspace & Package Configuration

In your `workspace.blood`, include the three capability grants required by Blood's first-party `http` package:

```blood
Workspace {
    toolchain: "0.0.22"
    members: ["pkg/*"]
    grants: [
        Grant { via: ["http", "schedule"], caps: [.Clock] }
        Grant { via: ["http", "tls"], caps: [.Fs] }
        Grant { via: ["http", "tls.io"], caps: [.Fs, .Net] }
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
    provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks } {
        provide { thirtyfour.WebDriverHttp.Live } {
            let caps = thirtyfour.protocol.DesiredCapabilities.chrome()
            caps.set_headless()
            let raw_caps: thirtyfour.protocol.Capabilities = caps.into_capabilities()

            let res = thirtyfour.run_browser_test(
                || -> Result<thirtyfour.WebDriver, thirtyfour.protocol.WebDriverError> {
                    try thirtyfour.WebDriver.managed_live(raw_caps)
                },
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
}
```

### What Happened

1. `provide { std.sys.Host, std.tasks.Tasks = std.tasks.PoolTasks }` wires Blood's host services and task pool; `provide { thirtyfour.WebDriverHttp.Live }` selects the live HTTP transport (tests can swap in an in-memory mock layer instead).
2. `thirtyfour.WebDriver.managed_live(raw_caps)` detects Chrome, downloads and caches a matching `chromedriver`, spawns it, waits for `/status`, and opens a session.
3. `driver.query(...).desc(...).single()?` polls until exactly one matching element appears (failing with a descriptive diagnostic if 0 or >1 match).
4. `thirtyfour.run_browser_test(...)` unconditionally runs `WebDriver.quit(move driver)` on both success and failure, preserving both body and cleanup errors in `BrowserTestError.BodyAndCleanup`.

## Next Steps

- Read the [AI/LLM Quickstart](./ai-quickstart.md) and [Reliable AI-Generated Tests](./reliable-tests.md) checklist.
- Copy a starting point from [Task-Oriented Recipes](./recipes.md).
- Inspect your local setup with `thirtyfour doctor`.
