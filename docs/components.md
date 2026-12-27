# Components & `component-gen`

Page-object **Components** encapsulate a UI region around a single base `WebElement`, keeping selectors private and exposing intent-driven methods.

## Core Types (`ARCH-8`, `D-7`)

- **`thirtyfour.Component` trait:** `fn base_element(c: Self) -> WebElement`
- **`thirtyfour.ElementResolverSingle`:** Lazily resolves and caches a single child `WebElement` using a first-class `QuerySpec` (selector, `ElementQueryOptions`, optional `ElementCondition` filters, and `ResolverMode.Single` or `ResolverMode.First`).
  - `resolve()?` — returns cached element or runs query.
  - `resolve_present()?` — validates cached element with `is_present()`, automatically re-querying if stale.
  - `resolve_force()?` / `invalidate()` — bypass or clear cache.
  - Convenience actions: `click()?`, `click_when_ready()?`, `clear()?`, `send_keys(keys)?`, `text()?`, `value()?`.
  - Filter attachment: `with_filter(cond)` / `with_filters(conds)`.
  - Cleanup: `ElementResolverSingle.release(move r)`.
- **`thirtyfour.ElementResolverMulti`:** Lazily resolves and caches `Vec<WebElement>` (`ResolverMode.NotEmpty` or `ResolverMode.AllowEmpty`), with `resolve()?`, `resolve_present()?`, `validate()?`, `invalidate()`, `with_filter(cond)`, and `ElementResolverMulti.release(move r)`.
- **`thirtyfour.SelectElement`:** Ready-made wrapper for HTML `<select>` elements (`select_by_value`, `select_by_index`, `select_by_visible_text`, `select_by_exact_text`, `select_by_partial_text`, `select_all`, `deselect_*`, `options`, `all_selected_options`, `first_selected_option`).

## `thirtyfour component-gen` CLI (`D-8`)

Blood `0.0.25` `@derive(...)` supports built-in compiler derives only, so `thirtyfour.cli component-gen` provides the full equivalent of Rust `thirtyfour-macros` (`#[derive(Component)]`) with identical validation rules.

### Annotating Component Structs

Mark a named-field non-generic struct with `/// @component`, designate one `WebElement` field as the base (`/// @base` or named `base`), and annotate resolver fields with `/// @by(...)`:

```blood
namespace my_app.pages

/// @component
pub struct SearchPanel {
    /// @base
    pub root: thirtyfour.WebElement,
    /// @by(testid = "search-input", single, description = "search text box")
    pub query_input: thirtyfour.ElementResolverSingle,
    /// @by(css = "button[type='submit']", first, nowait, description = "search button")
    pub submit_btn: thirtyfour.ElementResolverSingle,
    /// @by(css = "ul.results > li", allow_empty, wait(timeout_ms = 5000, interval_ms = 200), description = "result rows")
    pub results: thirtyfour.ElementResolverMulti,
    pub label: str = "Search",
}
```

### Supported `@by(...)` Selectors & Options

- **Selectors (at most 1 per field, all require a quoted string literal):**
  `id`, `tag`, `link`, `partial_link`, `css`, `xpath`, `name`, `class`, `testid`.
- **Single-resolver options:** `single` (default), `first`.
- **Multi-resolver options:** `multi`, `not_empty` (default), `allow_empty`.
- **Query options:** `ignore_errors`, `description = "..."`, `wait(timeout_ms = <u64>, interval_ms = <u64>)`, `nowait`.
- **Custom constructor escape hatch:** `custom = <fn_or_path>` (mutually exclusive with selectors and all query options; calls `<fn_or_path>(base)`).

### Validation Rules Enforced

- Named-field non-generic structs only (rejects generics, tuple structs, unit structs, enums).
- Exactly 1 base field of type `WebElement` or `thirtyfour.WebElement`.
- Rejects duplicate categories (e.g., two selectors or repeated flags), unknown options, and incomplete `wait(...)`.
- Enforces every pairwise mutual exclusion (`single` ⊥ `first`/`multi`/`custom`/`not_empty`/`allow_empty`; `not_empty` ⊥ `allow_empty`; `wait` ⊥ `nowait`; `custom` ⊥ selector and all other options).
- Enforces single vs. multi mode compatibility (`allow_empty`/`not_empty`/`multi` rejected on `ElementResolverSingle`; `single`/`first` rejected on `ElementResolverMulti`).

### Running `component-gen`

```sh
# Emit generated Blood code to stdout
thirtyfour component-gen pkg/pages/search_panel.blood

# Write generated code to a file
thirtyfour component-gen pkg/pages/search_panel.blood --out pkg/pages/search_panel_gen.blood

# CI drift check (exits 0 if up to date, 1 if stale)
thirtyfour component-gen pkg/pages/search_panel.blood --check pkg/pages/search_panel_gen.blood
```

For each `@component` struct `<Name>`, `component-gen` emits:
- `pub fn <Name>.new(base: thirtyfour.WebElement) -> <Name>` (initializing resolvers via `ElementQueryOptions` + `new_single_options` / `new_first_options` / `new_not_empty_options` / `new_allow_empty_options`, and non-resolver fields via their inline default or `std.Default.default()`)
- `pub fn <Name>.release(move c: <Name>)` (cleanly releasing every resolver field)
- `impl thirtyfour.Component for <Name>`
