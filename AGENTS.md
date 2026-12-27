# AGENTS.md

Guidance for AI agents working on `phoenix_kit_hello_world`.

## Overview

The PhoenixKit plugin-module template and showcase: a working example of the `PhoenixKit.Module` behaviour that a parent Phoenix app auto-discovers, kept deliberately minimal so it can be copied as the starting point for a real module. It ships four admin pages that demonstrate the most common patterns — **Overview** (module info plus a "Log demo event" button showing the canonical activity-logging pattern, a "Log moderation event" button gated on a sub-permission, and a greeting form whose save logs an update with what changed), **Events** (infinite-scroll activity feed filtered to `module: "hello_world"`), **Notifications** (sending, customizing and managing notifications), and **Components** (live showcase of core components with copy-paste snippets) — plus a reference dashboard widget and a reference project extension.

- **Depends on:** `phoenix_kit` `>= 3.13.0 and < 4.0.0` (Hex), `phoenix_live_view` `~> 1.1` and `gettext` `~> 1.0` (the module's own backend). No sibling `phoenix_kit_*` deps. `rustler` is pulled as an optional dep so MDEx's Rust NIF can build from source on OTP versions that ship no compatible precompiled NIF (the same escape hatch core carries).
- **Consumed by:** no package depends on it — it is the copy-from reference. At runtime `phoenix_kit_dashboards` discovers `phoenix_kit_widgets/0` and `phoenix_kit_projects` discovers `phoenix_kit_project_extensions/0`, both duck-typed, and core consumes `resource_links/0` and `notification_types/0`.
- **Admin surface:** parent tab `/admin/hello-world` plus four subtabs — Overview (same path), Events (`/events`), Components (`/components`), Notifications (`/notifications`). All in the `:admin_modules` sidebar group at priorities 640–644.
- **Module key** `"hello_world"`; settings prefix `hello_world_` (one key today: `hello_world_enabled`).

## What this module does NOT do

Its job is to demonstrate the minimum viable shape of a PhoenixKit module. It deliberately omits things larger modules need, so copies start lean:

- **No context module.** There is no `PhoenixKitHelloWorld.HelloWorld` business-logic context — the module is pure presentation, and the only "operations" are logging demo activity events from `HelloLive` and editing a demo greeting held in an assign. Larger modules (locations, catalogue) add one.
- **No Errors dispatcher.** Nothing returns `{:error, :something}`, so there is no atom-to-gettext `Errors` module. When a real module needs one, `phoenix_kit_locations`' `lib/phoenix_kit_locations/errors.ex` is the reference.
- **No table-backed schemas.** No DB-backed data of its own; `PhoenixKitHelloWorld.DemoGreeting` is an embedded schema with no table, there only so the update demo has a changeset. The copyable all-comments schema template (UUIDv7 PK, `use PhoenixKit.SchemaPrefix`, naming and timestamp conventions) is `lib/phoenix_kit_hello_world/schemas/example_item.ex`, guarded by `test/schema_prefix_conformance_test.exs` — copy both when adding a first schema.
- **No migrations.** A template has no business creating a table in every host that installs it, so `migration_module/0` stays at its `nil` default. See "Database & migrations".
- **No JS hooks.** `js_sources/0` is unimplemented (default `[]`); every interactive page uses a core hook. See the JS bullet under Conventions before adding one.
- **No dashboard slot and no viewer context.** `phoenix_kit_dashboard_slots/0` and `phoenix_kit_dashboard_viewer_context/2` describe a module that owns records; this one owns none, and a slot would add a sidebar sub-tab to every copy. The main module carries a comment block pointing at `phoenix_kit_projects`, the reference for both.
- **No actor helper of its own.** `HelloLive` passes core's `PhoenixKitWeb.Actor.opts(socket)` straight into `PhoenixKit.Activity.log/3`; a module whose context functions accept `opts \\ []` threads the same list through them.

Extending the template into a real module usually adds, in this order: context module → schemas (plus the migration coordinator that creates their tables) → `Errors` dispatcher. `phoenix_kit_locations` is the smallest end-to-end reference of all three.

## Commands

```bash
mix deps.get
createdb phoenix_kit_hello_world_test          # once; DB-backed tests are tagged :integration and auto-skip without it
mix test
mix precommit                # compile --warnings-as-errors + format + credo --strict + dialyzer; run before every commit
```

`phoenix_kit*` deps resolve from Hex. To run against a local checkout, export
`<APP>_PATH` (the dep's app name upper-cased plus `_PATH`); `pk_dep/3` in
`mix.exs` swaps the Hex pin for a `path:` dep at resolve time. Unset means the
Hex pin, so `mix hex.publish` is unaffected. Run `mix deps.get` with the var
exported before the first `mix test` (a stale lock aborts on the optional
`igniter` dep), and never commit a hand-edited `path:` tuple.

```bash
PHOENIX_KIT_PATH=../phoenix_kit mix deps.get && PHOENIX_KIT_PATH=../phoenix_kit mix test
```

`mix.lock` pins `phoenix_kit` at the floor of its requirement, so the suite
proves the code against the oldest core it admits. A plain
`mix deps.update --all` resolves the newest core instead; update with
`PHOENIX_KIT_FLOOR=1 mix deps.update --all`, which makes `pk_dep/3` ask for
exactly the floor (`== 3.13.0`) while every other dep moves.
`test/core_pin_conformance_test.exs` fails on a lock off the floor.

`mix test.setup` (`ecto.create`) and `mix test.reset` (`ecto.drop` + create) wrap the test database; `test_helper.exs` builds the schema on every boot.

Repo-local aliases:

- `mix quality` — `format` + `credo --strict` + `dialyzer` (applies formatting).
- `mix quality.ci` — `format --check-formatted` + `credo --strict` + `dialyzer`: it CHECKS formatting rather than applying it, so run `mix format` first.

## Conventions

- **Module key** is lowercase with underscores (`"hello_world"`) and identical in `module_key/0`, `permission_metadata/0`'s `:key`, each tab's `:permission`, and the settings prefix. Core validates the permission key against `module_key/0` at startup.
- **The core floor is what the code may use.** Every core function, component, attribute and slot called here exists at the `phoenix_kit` floor in `mix.exs`; `mix.lock` resolves that floor, so the suite proves it. Using anything newer means raising the floor in the same change — an undeclared attribute or slot crashes a host on an older core at render, not at compile.
- **Tab ids** are atoms prefixed `:admin_` and unique across every installed module (`:admin_hello_world`, `:admin_hello_world_events`, …). **URL path segments use hyphens, never underscores** (`hello-world`), and a test asserts it.
- **Never hardcode a path.** Every `href`, `navigate`, `patch` and `redirect` goes through `PhoenixKitHelloWorld.Paths`, which wraps `PhoenixKit.Utils.Routes.path/1` so the host's URL prefix and locale segment are applied. A relative path resolves differently depending on the current URL and breaks silently.
- **Routing** is `live_view:` on each tab (this module) or a `route_module/0` declaring `admin_routes/0` + `admin_locale_routes/0`; the two coexist, but never register the same path both ways. Never hand-register a plugin LiveView route in the host app's `router.ex`. See "Routing" below.
- **LiveView macro.** `hello_live.ex` and `components_live.ex` use `use PhoenixKitWeb, :live_view`, which imports core components, Gettext, layout config and HTML helpers — the recommended default. `events_live.ex`, `notifications_live.ex` and `project_hello_tab_live.ex` use `use Phoenix.LiveView` directly (as locations, sync, catalogue and newsletters do) and therefore `import` each core component explicitly. The rule is the same either way: reach for the core component, not raw HTML; only the import mechanics differ. Admin LiveViews never wrap their template in `LayoutWrapper` — core applies the admin layout inside `live_session :phoenix_kit_admin`.
- **Gettext** is the module's own backend, `PhoenixKitHelloWorld.Gettext`, with its catalogue in `priv/gettext` (`default.pot` plus `en`, `et`, `ru`). Every file adds `use Gettext, backend: PhoenixKitHelloWorld.Gettext` — **after** `use PhoenixKitWeb, :live_view` where that is used, because the later `use` decides which backend the macros call — and uses the macro form with a literal msgid (`gettext("…")`, `ngettext/3`). Never the runtime form `Gettext.gettext(Backend, "…")`: the extractor cannot see it, so the string enters no catalogue and renders in English everywhere. User-facing strings (including `page_title`, `page_subtitle`, flashes, button labels, `phx-disable-with` text and empty-state copy) are wrapped; code samples inside `<pre>` blocks and sample data are not.
  - **One sentence is one msgid**, placeholders included. A link or `<code>` span inside a sentence goes through `HelloLive`'s `<.inline>`, never translated fragments around the markup.
  - **Labels declared as data** — tab labels and the permission and sub-permission labels — carry `gettext_backend:` / `gettext_domain:` and are pinned for the extractor by `translatable_labels/0` (`dgettext_noop/2`). Add or rename one and that list changes with it; a test compares the two.
  - **Catalog strings another package renders** (widget names and settings labels, extension names and flag labels) are translated through that package's catalogue, so they stay plain strings here.
  - After adding or changing a string: `mix gettext.extract --merge`, fill the new `msgstr` in `et` and `ru` (`en` stays empty), and clear every `#, fuzzy` the merge produced. `test/phoenix_kit_hello_world_test.exs` asks the backend for every msgid in `default.pot` in both locales.
- **The admin header breadcrumb is built from four assigns and nothing else.** `page_section` (+ `page_section_path`) is the module — its admin tab label, linking to its landing page; `page_crumbs` is every level between the module and this page; `page_title` is this page only; `page_subtitle` is one optional sentence. The landing page sets only the title (the module is the title there); every sub-page carries the module as its section. A title never carries its own trail (`"Hello World — Events"`) and never a module prefix — the bar draws the separators. Rules and per-page shapes: core's `dev_docs/guides/2026-09-25-admin-header-trail.md`.
- **JS hooks ship as a prebuilt bundle declared by `js_sources/0`**, never registered from an inline `<script>`. Prefer a core hook first — core's hooks are in the host's `LiveSocket` at construction, so they work however the page is reached (`<.load_more infinite>`/`InfiniteScroll` is the one this module uses). When core has none, ship your own `priv/static/assets/<app>.js` and return `[%{app: :your_app, file: "static/assets/your_app.js", global: "YourAppHooks"}]` from `js_sources/0`; the `:phoenix_kit_js_sources` compiler folds the global into `window.PhoenixKitHooks`. The `:global` must be unique (the compiler fails on a collision) and hook names inside the bundle must be namespaced, because the final fold is last-write-wins on hook names and would silently override a core hook. An inline `<script>` in `render/1` is the broken pattern: morphdom does not execute inserted script tags, so the hook binds to nothing after `navigate/2` with no error.
- **Content-Security-Policy: the module works under a nonce-only policy** (`script-src 'self' 'nonce-…'`; core's guide is `guides/content-security-policy.md`). An inline `<style>` / `<script>` carries the page's nonce through `PhoenixKitHelloWorld.Web.CSP.nonce/1` (`<style nonce={PhoenixKitHelloWorld.Web.CSP.nonce(:style)}>`); **no inline event handlers** (`onclick=`, `onerror=` …) in markup or in HTML a bundle builds, because no nonce covers an attribute: use a `phx-` binding, or a hook / delegated listener in the module's own bundle keyed on the module's own attribute (not core's `data-pk-*`, which older cores do not listen for); a `<style>` / `<script>` a bundle creates is stamped with `window.PhoenixKitInternals.adoptStyle(el)` (guarded) before insertion; a view embedded with `live_render/3` adds `on_mount PhoenixKitHelloWorld.Web.CSP` (`ProjectHelloTabLive`). `Web.CSP` is the one deliberate exception to "the core floor is what the code may use": core's `PhoenixKitWeb.CSP` is newer than the floor, so the helper feature-detects it (`Code.ensure_loaded?/1` + `function_exported?/3` + `apply/3`) and answers `nil` / does nothing on an older core. Never call `PhoenixKitWeb.CSP` directly and never raise the floor for it. The template renders no inline tag, so `nonce/1` has no caller here; it is in place for modules copied from it. `test/csp_inline_tags_test.exs` enforces all of it; inline `style="…"` attributes are not covered yet.
- **`enabled?/0` must never raise.** It reads a DB-backed setting, so it `rescue`s any exception *and* catches `:exit` (pool checkout can exit around startup or after a test sandbox owner stops), returning `false` from every branch so callers need no startup-ordering special cases.
- **Activity logging** uses the canonical pattern below — core's never-raising `PhoenixKit.Activity.log/3`, the actor from `PhoenixKitWeb.Actor`. Never put PII in `metadata`; it is a queryable audit trail, so pass uuids and short machine-readable keys.
- **`css_sources/0` returns the OTP app atom list** (`[:phoenix_kit_hello_world]`) for any module whose templates carry Tailwind classes. Discovery is automatic at compile time: the `:phoenix_kit_css_sources` compiler scans discovered modules and writes `assets/css/_phoenix_kit_sources.css`, which the host's `app.css` imports.
- **Keep the core pin in the compound form** (`>= 3.13.0 and < 4.0.0`: patch-precise floor, open ceiling). A three-segment `~> 3.13.0` expands to `< 3.14.0` and makes `mix deps.get` unsolvable for any host running a newer core minor — breakage that lands only on consumers. `test/core_pin_conformance_test.exs` fails the build on a narrowed pin and on a committed `path:` dep.
- **No soft-delete sentinel** — the module owns no records.

### Landmines

- **A plugin route hand-written in the host router** loses the admin layout and crashes navigation with "navigate event failed because you are redirecting across live_sessions". Fix: `live_view:` on a tab, or a route module. Redeclaring `live_session :phoenix_kit_admin` in the host router does not work either (Phoenix raises on duplicate names), and `:phoenix_kit_ensure_admin` is an `on_mount` hook, not a Plug, so putting it in `pipe_through` silently does nothing.
- **Building the test schema with `Ecto.Migrator.run(TestRepo, [{0, PhoenixKit.Migration}], :up, all: true)`** goes stale in silence: once `0` sits in `schema_migrations` the inner runner never re-runs, so newly shipped core versions stop applying and tests fail against a schema nobody notices is old. Fix: `PhoenixKit.Migration.ensure_current/2`, which `test_helper.exs` already calls.
- **Integration tests hang and fail as pool timeouts that look like flakes** when the Postgres role does not exist. `config/test.exs` defaults `PGUSER` to `postgres`; on an install whose superuser role is your login name, export `PGUSER=<role>` (and `PGDATABASE`/`PGPOOL` for a shared instance).
- **Flash assertions after a click event return nothing** unless the test layout renders flashes. `PhoenixKitHelloWorld.Test.Layouts.app/1` renders them deliberately — do not simplify it away.
- **`ProjectHelloTabLive` must stay off-router-mountable**: the projects hub renders it via `live_render`, so adding a `handle_params/3` breaks the embed. `test/phoenix_kit_hello_world/project_extension_test.exs` mounts it that way.

### Routing

Two patterns, both compiled into core's `live_session :phoenix_kit_admin`:

**Tabs with `live_view:`** (what this module uses). Each tab in `admin_tabs/0` carries its own `live_view: {Module, :action}` and core generates one route per tab. Dynamic path segments are fully supported — the `path` string is spliced verbatim into the generated `live` route, so `path: "hello-world/:id/edit"` works. CRUD sub-pages that should not appear in the sidebar are extra tabs with `visible: false` and `parent:` set:

```elixir
%Tab{
  id: :admin_hello_world_edit,
  label: "Edit Hello",
  path: "hello-world/:id/edit",
  parent: :admin_hello_world,
  visible: false,
  live_view: {PhoenixKitHelloWorld.Web.HelloFormLive, :edit}
}
```

`phoenix_kit_posts` and `phoenix_kit_catalogue` are real-world references for hidden tabs with dynamic segments.

**Route module.** Use `route_module/0` when tabs are not expressive enough: many `live` routes without enumerating each as a Tab, separate localized and non-localized variants with distinct `:as` aliases, or a mix of both (`phoenix_kit_ai` is the hybrid reference). To enable it here: uncomment the routes in `lib/phoenix_kit_hello_world/routes.ex`, uncomment `route_module/0` in the main module, keep or drop `live_view:` on tabs as needed, and define each admin route in **both** `admin_locale_routes/0` (localized, `:locale` prefix) and `admin_routes/0` (non-localized), giving every route a unique `:as` name (`_localized` suffix on the localized side).

Constraints that bite:

- **`admin_routes/0` and `admin_locale_routes/0` may contain only `live` declarations.** Their quoted blocks are spliced inside Phoenix's `live_session` block, and the macro rejects controllers (`get`, `post`, …), `forward`, nested `scope` and `pipe_through` at compile time. Controllers, API endpoints, WebSocket forwards and public catch-all pages go in `generate/1` or `public_routes/1`, which splice outside any `live_session` (`phoenix_kit_sync`'s routes module is the controller/`forward` reference).
- **Catch-all public routes** (`/:slug`, `/:group/*path`) go in `public_routes/1`, never `generate/1` — `generate/1` routes are placed early and would intercept `/admin/*`.

Discovery is automatic: `use PhoenixKit.Module` persists a `@phoenix_kit_module` marker in the `.beam`, core's `ModuleDiscovery` scans beam files of deps that depend on `:phoenix_kit`, calls `route_module/0`, and compiles admin and public routes into the host router through the `phoenix_kit_routes()` macro. The host router recompiles when module deps are added or removed (a `__mix_recompile__?/0` hash comparison).

### UI & Layout Conventions

- **No page-level width cap.** The page-root `<div>` gets spacing only (`flex flex-col px-4 py-6 gap-6`). No `container`, no page-level `max-w-*`. The admin layout owns page width — capping it again produces a narrow column floating in a wide shell. A `max-w-*` scoped to a single form card is fine; a page-root cap is not.
- **One header, from `page_title`.** Set `page_title` (and optionally `page_subtitle`) in `mount/3`; the admin layout renders them in the page header. Do **not** also render an in-body `<h1>`/`<h2>` for the page — that puts two titles on screen, usually with different wording. Card titles (`<h2 class="card-title">`) inside a card are not page headers and are fine.
- **Prefer core components over hand-rolled markup.** `<.table_default>` over a raw `<table>`, `<.pagination>` / `<.load_more>` over hand-built join buttons, `<.empty_state>` over a bespoke "nothing here" panel, and the core form primitives over raw inputs. `ComponentsLive` pairs each raw daisyUI section with its core counterpart after the divider so the difference is visible.
- **Wrap user-facing strings in gettext**, including `page_title`, `page_subtitle`, flash messages, button labels and empty-state copy. Code samples inside `<pre>` blocks are not user-facing copy; leave them alone.
- **Every form that sends `phx-change` or `phx-submit` has a unique `id`.** Without one LiveView cannot recover the form after a reconnect, and the test suite warns on every render.
- **An event payload is client input.** Handlers validate a sort field, tab id, row id or list of selected ids against a server-side whitelist before using it, and re-check a permission the template already used to hide the control.

### Core form primitives

`use PhoenixKitWeb, :live_view` auto-imports `<.input>`, `<.select>`, `<.textarea>`, `<.checkbox>` and `<.simple_form>` from `PhoenixKitWeb.Components.Core.{Input, Select, Textarea, Checkbox, SimpleForm}`. Use these in every form rather than raw HTML — they handle label wiring, error rendering via `phx-feedback-for`, and daisyUI styling (including daisyUI 5's `<label class="select">` wrapper). `ComponentsLive`'s `form_helpers_section/1` demonstrates the pattern end to end. LiveViews that `use Phoenix.LiveView` directly import what they need explicitly:

```elixir
use Gettext, backend: PhoenixKitHelloWorld.Gettext

import PhoenixKitWeb.Components.Core.EmptyState, only: [empty_state: 1]
import PhoenixKitWeb.Components.Core.Icon, only: [icon: 1]
import PhoenixKitWeb.Components.Core.Pagination, only: [load_more: 1]
import PhoenixKitWeb.Components.Core.Select, only: [select: 1]
```

### daisyUI version

PhoenixKit's UI targets **daisyUI 5**, minimum **5.6.0**. The minimum is asserted in core at `PhoenixKit.Install.DaisyUI.minimum_version/0`; `mix phoenix_kit.install`, `mix phoenix_kit.update` and `mix phoenix_kit.doctor` warn when the host's vendored `assets/vendor/daisyui.js` is older. daisyUI lives in the **host app**, not in PhoenixKit — core ships themes (`phoenix_kit_daisyui5.css`) only.

daisyUI 5 removed a number of v4 class names ([upgrade guide](https://daisyui.com/docs/upgrade/)). Do not use:

| Retired (v4) | Use instead |
|---|---|
| `btn-group` | `join` + `join-item` |
| `label-text` | plain text inside `<label class="label">` |
| `input-bordered`, `select-bordered`, `textarea-bordered`, `file-input-bordered` | nothing — these elements have a border by default in v5 |

daisyUI 5 also requires the wrapper `<label class="select">` pattern around a bare `<select>`; the core `<.select>` component already does this.

### Activity logging pattern

The canonical shape for external modules (`HelloLive.log_demo_event/1`):

```elixir
defp log_demo_event(socket) do
  PhoenixKit.Activity.log(
    "hello_world",
    "hello_world.demo_event",
    PhoenixKitWeb.Actor.opts(socket) ++
      [resource_type: "hello_world", metadata: %{"source" => "showcase_button"}]
  )
end
```

- **Call `PhoenixKit.Activity.log/3` directly** — module key, action, options. It never raises: a failed insert, a raise, an exit or a throw is logged there and returned as `{:error, _}`, so no guard or rescue of your own.
- **Read the actor with `PhoenixKitWeb.Actor`** (`opts/1` for an options list, `uuid/1` for the bare uuid) — the scope first, then the bare current user — never from assigns by hand.
- **Action format** is `"resource.verb"` (`"hello_world.demo_event"`).
- **Branch on the result.** `log/3` answers `{:ok, entry}` or `{:error, reason}`; a success flash is shown only for `{:ok, _}`.
- **An action the module logs is listed in `EventsLive`'s `@action_types`**, or the Events filter cannot select it. `events_live_test.exs` drives the real senders and fails on a missing one.
- **Mode** is `"manual"` for user-triggered and `"auto"` for system or background work.
- **An update logs what changed.** `DemoGreeting.activity_changes/1` takes the public demo fields from the applied changeset and builds `%{"field" => %{"from" => old, "to" => new}}`. Pass the map under `metadata["changes"]` for core’s Activity pages to display. Skip an unchanged save.

## Architecture

A `PhoenixKit.Module` implementation, discovered from its `.beam` marker at host startup. It depends on the host PhoenixKit app for Repo, Endpoint and Settings; it has no supervision tree, no endpoint and no router of its own.

```
lib/phoenix_kit_hello_world.ex                    # PhoenixKit.Module implementation + widget/extension catalogs
lib/phoenix_kit_hello_world/
├── gettext.ex                                    # The module's own Gettext backend
├── paths.ex                                      # Path helpers over PhoenixKit.Utils.Routes.path/1
├── routes.ex                                     # Route-module scaffold (commented out by default)
├── migrations.ex                                 # All-comments migration-coordinator template (compiles to nothing)
├── demo_greeting.ex                              # Embedded schema (no table) behind the update demo
├── schemas/example_item.ex                       # All-comments schema template (compiles to nothing)
└── web/
    ├── csp.ex                                    # Feature-detecting door to core's CSP nonces (nonce/1, on_mount)
    ├── hello_live.ex                             # Overview: module info + activity-logging demo + update-with-changes demo
    ├── events_live.ex                            # Activity feed, infinite scroll
    ├── notifications_live.ex                     # Notification send / customize / manage tour
    ├── components_live.ex                        # Core-component showcase
    ├── hello_widget.ex                           # Reference dashboard widget (LiveComponent)
    └── project_hello_tab_live.ex                 # Reference project-extension tab
lib/mix/tasks/phoenix_kit_hello_world.audit_migrations.ex   # Read-only audit of installed coordinators
priv/gettext/                                     # default.pot + en, et, ru catalogues
```

Key modules:

- **`PhoenixKitHelloWorld`** — the behaviour implementation. Required callbacks (`module_key/0`, `module_name/0`, `enabled?/0`, `enable_system/0`, `disable_system/0`) plus `version/0`, `permission_metadata/0`, `admin_tabs/0`, `css_sources/0`, `notification_types/0`, `resource_links/0` (with `resolve_comment_resources/1`, the rich resolver a `resource_links/0` entry can point at), `translatable_labels/0`, `moderate_permission/0`, and the two duck-typed catalogs below. Registers five tabs: the parent plus four subtabs. Its moduledoc tables every `PhoenixKit.Module` callback at the core floor.
- **`PhoenixKitHelloWorld.Paths`** — `index/0`, `events/0`, `components/0`, `notifications/0`.
- **`Web.HelloLive`** — landing page; Scope API demonstration, the activity-logging button (base permission) and the moderation button (sub-permission), the greeting form that logs an update with before/after activity metadata (base permission), and `<.inline>` for sentences with markup inside.
- **`Web.EventsLive`** — activity feed using core's `<.load_more infinite>` and `InfiniteScroll` hook (no page-local JS), action filtering via core's `<.select>` over the module's own compile-time action list. Near-identical to `phoenix_kit_catalogue`'s events tab; this is the universal pattern.
- **`Web.NotificationsLive`** — sends plain and custom-display notifications, reads unread counts, marks seen, dismisses, and subscribes to live updates via `PhoenixKit.Notifications.Events.subscribe/1`.
- **`Web.ComponentsLive`** — showcase of core components with copy-paste snippets; `render/1` is a flat dispatch over per-section function components (see Feature notes). Ten raw daisyUI sections, then the core components: `button`, `status_badge`, `status_dot`, `accordion`, `nav_tabs`, `stat_card`, `hero_stat_card`, formatters, `simple_form` and the inputs, `form_section` + `form_actions`, `section_header` / `decimal_input` / `save_button`, `modal` (drawer placement, unsaved-input guard), `confirm_modal` and `alert_modal`, `popover_panel`, `table_default` with `search_toolbar` / `sort_header_cell` / `sort_selector` / `table_row_menu` / `toolbar_primary`, `tree_name_cell` and `row_link`, a managed table (`sortable_tbody` / `sortable_row`, drag handles, `bulk_actions_toolbar`, `column_settings_modal` over `PhoenixKitWeb.TableColumns`), bulk selection (client-owned `bulk_select_scope` and server-owned `bulk_actions_bar`), `search_picker`, `pagination` with `pagination_info` / `page_size_selector`, `empty_state`, `draggable_list`, the SVG charts, `date_nav`, and a note on when `admin_page_header` is needed. What it leaves out (TreePicker, MultilangForm, `activity_list`, `preview_card`, …) is listed on the page with what each needs.

**Data model:** none. No tables (the one embedded schema, `DemoGreeting`, lives in an assign), no PubSub topics of its own — it only subscribes to core's notification topic. It logs two resource types: `"hello_world"` (the demo events and the greeting update, no `resource_uuid`) and `"hello_world_greeting"` (the demo notifications), the latter linked by `resource_links/0`. What the Components page writes is a signed-in user's column choice: `PhoenixKitWeb.TableColumns` saves it as their `ViewPrefs` under the key `hello_world.components_demo_people` (`columns_spec/0` in `ComponentsLive`) — a per-user view preference, not module data.

**Settings keys:** `hello_world_enabled` (boolean, written through `Settings.update_boolean_setting_with_module/3` so core records which module owns the key).

**Permissions:** the base key `"hello_world"`, declared by `permission_metadata/0` and carried as `:permission` on every tab, checked with `Scope.has_module_access?(scope, "hello_world")` — it means "may enter the module". One sub-permission, declared there as `"moderate"` and stored and checked as `"hello_world.moderate"` (`PhoenixKitHelloWorld.moderate_permission/0`): an additive grant the module checks itself with `Scope.can?/2`, which also requires the base key and the module being enabled. It gates `HelloLive`'s "Log moderation event" button — hidden without the grant, and the handler checks again.

**Assigns core injects into admin LiveViews:** `@phoenix_kit_current_scope`, `@phoenix_kit_current_user`, `@current_locale`, `@url_path`. Embedded surfaces (the project tab, the widget) get none of these: they read their session or assigns.

### Reference dashboard widget

`Web.HelloWidget` plus the `phoenix_kit_widgets/0` definition in the main module are the copy-from reference for contributing widgets to `phoenix_kit_dashboards`. The contract is **duck-typed and one-way**: a zero-arity function returning plain maps, no behaviour, no `@impl`, and no dependency on the dashboards package — its Registry finds the function at runtime.

The single definition uses every field the dashboards normalizer reads: `key`, `name` / `description` / `icon`, `module_key` gating, `component`, `category`, `default_size` / `min_size` (lattice units), `refresh_interval`, three `views` each with its own `min_size`, and a `settings_schema` exercising every field type, both select-option shapes and a `context:` field. `max_size` is left out because the host ignores it. A test asserts the key set against that list.

| Assign the host passes | Meaning |
|---|---|
| `settings` | The instance's settings, with any bound `context:` field already resolved to an id |
| `view` | The selected view key, or `nil` |
| `size` | `%{w:, h:}` in lattice cells |
| `scope` | The viewer's scope |
| `context` | `%{kind => id}` for what the page is about; `%{}` on a context-free dashboard |

Rules the component follows:

- **A widget must never crash the host dashboard** — every assign is read defensively, including an absent `context` from an older host.
- **`min_size` is a recommendation.** A user may override it per instance down to 1×1, so the widget renders compact below its own declared minimum height. The component's `@min_height` and the catalog's `min_size.h` change together.
- **A `:text` setting is rich content** from the host's editor. It is rendered through core's `<.markdown>`, which sanitises; never `raw/1`.
- **The `context:` field borrows `"projects.project"`**, a kind `phoenix_kit_projects` owns, because this module owns no records. A module that owns the kind also supplies the field's `options:` and `phoenix_kit_dashboard_viewer_context/2`.
- `hello_widget_test.exs` is pure `render_component` with no DB, which is also why this widget skips the in-component `enabled?/0` guard that data-querying widgets need.

### Reference project extension

`phoenix_kit_project_extensions/0` plus `Web.ProjectHelloTabLive` are the copy-from reference for plugging a module into individual projects in the `phoenix_kit_projects` hub. Same duck-typed one-way shape as the widget catalog. The catalog entry names every field the hub's normalizer reads: `key`, `name` / `description` / `icon`, `category`, `module_key` gating, `permission`, `tabs` (each `%{key, label, icon, lv}`; a tab key is a URL segment and may not reuse one of the project page's own), `config_schema` (writes are whitelisted to these keys), `feature_flags` (with `requires`), `permission_actions`, `notification_types`, `on_enable` / `on_disable` (`{module, function}` arity-2, best-effort — failures log and never abort), `api` (an `Extensions.ApiProvider` module, `nil` here), and `default_enabled` (kept `false` so a demo tab never appears unbidden). `data_retention` is not a field a provider sets: the hub fixes it to `:keep`. A test asserts the key set.

The hub renders the tab LV with `live_render` and this session contract:

| Session key | Meaning |
|---|---|
| `project_uuid` | The project being viewed. The only required key |
| `ext_key` | The extension entry's `key` |
| `instance_key` | Which enablement row this render is; `"default"` |
| `config` | The per-project values collected by `config_schema` |
| `can_write` | Boolean the host resolved: may the viewer perform the extension's write action on this project. The tab's only write authorization |
| `current_user_uuid` | Viewer identity as a string uuid (identity only — never authorization) |
| `locale` | Gettext locale to set on mount, when present |
| `wrapper_class` | Class for the tab's outermost element; the hub passes `""` |
| `mode`, `pubsub_topic`, `frame_ref` | The hub's emit contract: `mode` is an atom — `:navigate`, `:emit` or `:popup`; a tab that never navigates or opens a dialog ignores all three |
| `host_paths` | `%{"new_task" => path}` — the hub's own pages, so a tab can link to them without naming its routes |

- **`can_write` comes from `permission_actions`.** The first action other than `:view` (here `:greet`) is the extension's write action; the hub resolves it for the viewer and passes the answer. A tab gates every mutating control *and* its handler on it, and treats anything but `true` as read-only.
- The tab LV mounts **off-router**, so it must not define `handle_params/3`, has no `@phoenix_kit_current_scope`, and sets its own Gettext locale from the session.

## Database & migrations

**None of its own.** `migration_module/0` stays at its `nil` default: a demo module that creates a table in every host that installs it is exactly the wrong example. What the template ships instead is the copyable shape.

| File | Role |
|------|------|
| `lib/phoenix_kit_hello_world/migrations.ex` | All-comments coordinator template — `current_version/0`, `up/1`, `down/1`, `migrated_version_runtime/1`, per-version `up_vN/1` steps, `COMMENT ON TABLE` version tracking, test-wrapper notes. Compiles to nothing |
| `lib/phoenix_kit_hello_world/schemas/example_item.ex` | All-comments schema template for the table that coordinator would create |
| `README.md` → "Versioned migrations" | The same material as prose, with the V2 / prefix-safety / testing sections |
| `lib/mix/tasks/phoenix_kit_hello_world.audit_migrations.ex` | Runnable audit of every installed module's coordinator against the rules below. Read-only, exits non-zero on failure |

**A module owns the DDL for its own tables.** The migrations for a module's tables live in that module's repo and ship with that module's package, never as a new `Vxxx` appended to core `phoenix_kit`'s chain. Core's chain stays about core's tables; putting module tables there couples every module's schema to a core release and bloats the core package for hosts that never install the module. Some first-party tables still sit in core's chain — that is history, not the pattern to copy. Working live references for a module-owned chain: `phoenix_kit_web_analytics` (two tables with indexes) and `phoenix_kit_boards` (single table).

Registering one is a single callback:

```elixir
@impl PhoenixKit.Module
def migration_module, do: MyModule.Migrations
```

Schemas backed by a table use UUIDv7 primary keys named `uuid` and `use PhoenixKit.SchemaPrefix`, so queries follow a host installed into a named Postgres schema.

### How a host installs and upgrades it

`mix phoenix_kit.update`, run in the host app, scans beam files for registered modules, calls `migration_module/0` on each, compares `migrated_version_runtime(prefix: prefix)` against `current_version()`, and for each module that is behind writes a migration into the host's `priv/repo/migrations/` that calls back into the coordinator:

```elixir
def up, do: MyModule.Migrations.up(prefix: "public", version: 1)
def down, do: MyModule.Migrations.down(prefix: "public", version: 0)
```

then runs `mix ecto.migrate`. The host never hand-writes migration SQL for your module, needs no install task from you, and the generated migration honours the host's `--prefix`.

### Adopting a table core already creates (extraction)

Tables born in core — because the module once lived there, or the table predates the protocol — are extracted by **adoption**, in phases:

1. The module's V1 re-asserts core's exact shape idempotently and stamps a namespaced marker. No core change, no ordering hazard.
2. The first shape-changing version (V2+) requires core's manifest generator `@excluded_exact` plus regeneration **before** the module releases.
3. Creation itself leaves core only at the next baseline squash.

Since 2026-10-25 core's migrations never create, change or drop a module's table after V223 — core's `PhoenixKit.Migrations.ModuleOwnedTables` says whose each core-created table is, and a core test fails a later version that names one. A change to a table core created for your module goes into your chain. Core's `dev_docs/plans/2026-10-25-module-table-ownership.md` tracks moving every module there.

Never write a conditional "module absent → drop" migration: it is nondeterministic and destroys data when a host merely removes a package. The full protocol with rationale is the "Adopting a table core already creates" section of `lib/phoenix_kit_hello_world/migrations.ex`; the live reference is `phoenix_kit_legal`'s `PhoenixKit.Modules.Legal.Migrations` and the consent-logs extraction report in that repo's `dev_docs/reports/`.

### Rules

- **Version steps are immutable once shipped.** A host already at V1 never re-runs V1, so editing `up_v1/1` only forks fresh installs from upgraded ones. Add `up_v2/1` plus its `apply_step/3` clauses and bump `@current_version`.
- **The version lives in a `COMMENT ON TABLE`**, not in "does the table exist" — the latter cannot distinguish "not installed" from "installed at V1", so it reports the target version for every host and core skips the delta while printing a success line.
- **Read the marker with `Integer.parse/1`, never `String.to_integer/1`.** The slot may already hold prose (core gives `phoenix_kit_consent_logs` a description) and `String.to_integer/1` raises on it. A non-numeric comment on an existing table means V1.
- **A reader that cannot determine the version must not answer 0.** Zero means "not installed here" and sends the updater off to install a schema over live data. Re-raise `ArgumentError` (invalid prefix) the way core's reader does.
- **`down(version: N)` returns to N.** Only `version: 0` drops the table. Fix this in the same change as the version marker: while the marker is inferred no host is ever handed an upgrade migration, so an always-dropping `down/1` is unreachable — repairing the marker alone arms it.
- **Check that core's chain does not already create your table** (`grep -rn "<table>" deps/phoenix_kit/lib/phoenix_kit/migrations/postgres/`). Core's migrations run first, so if it does, your `up/1` is dead code and the two DDLs drift. Your first real version then has to *reconcile* both shapes, adopting one index-naming scheme rather than creating a parallel set.
- **Ship both readers** — `migrated_version/1` (migration context) and `migrated_version_runtime/1` (Mix-task context, the one core calls).
- **Export `version_table/0`** so `mix phoenix_kit_hello_world.audit_migrations` can verify the marker really carries a version (bare number or namespaced) without hard-coding your table name.
- **Stay prefix-safe.** Pass `prefix:` to every table and index, keep index names bare on `CREATE INDEX` (Postgres rejects a qualified name there), and anchor existence checks to the target schema. Use `PhoenixKit.Migrations.Postgres.Helpers` (`qualify_table/2`, `uuid_v7_call/1`, `ensure_uuid_v7_function/1`, `validate_prefix!/1`) instead of hand-rolling those strings.
- **Table names are prefixed `phoenix_kit_<module_key>_`** so modules and the parent app cannot collide.
- **Do not assume core's chain ran first.** Call `Helpers.ensure_extension!/1` for `"pgcrypto"` *and* `Helpers.ensure_uuid_v7_function/1` before using `uuid_generate_v7()` as a column default. The function is built on pgcrypto's `gen_random_bytes` and `ensure_uuid_v7_function/1` installs no extensions, so skipping the first call creates a function that fails on the first insert.
- **Audit a live host before believing any of this works.** `mix phoenix_kit_hello_world.audit_migrations [--prefix auth]` checks every installed module's coordinator against these rules, read-only, and exits non-zero on failure. Every defect it looks for is silent when broken and invisible to a database-less test suite.
- **Test the coordinator.** `up/1` uses `Ecto.Migration` macros and cannot be called directly; wrap it in a static `use Ecto.Migration` module and run that through `Ecto.Migrator.up/4` in `test_helper.exs`, after `PhoenixKit.Migration.ensure_current/2`. Pass `:os.system_time(:microsecond)` as the version, never a fixed `0` — once `0` is in `schema_migrations` the wrapper is never invoked again and later versions silently stop applying.

## Testing

The suite owns its own database, `phoenix_kit_hello_world_test`. Unit tests always run; DB-backed tests carry the `:integration` tag and `test_helper.exs` excludes them automatically when Postgres is unreachable or the database is missing (one classified connection attempt through core's `PhoenixKit.TestSupport.PostgresPreflight`, with the repo's own credentials and transport, which prints the reason when it fails).

`test_helper.exs` builds the schema by calling `PhoenixKit.Migration.ensure_current(Repo, log: false)` — core's versioned migrations, applied on every boot with a fresh version number on purpose, so schema drift is impossible by construction. It also starts `PhoenixKit.PubSub.Manager` and `PhoenixKit.ModuleRegistry`, forces core's URL-prefix cache to `"/"` via `:persistent_term` so `Paths.*` produce URLs the test router matches (the test database is single-language and core emits no locale segment there since 2.62, so the router mounts the pages at `/admin/hello-world`, and again at `/en/admin/hello-world` as a multilingual host would serve them), and starts the test Endpoint only when the DB is available. Support modules in `test/support` are compiled by `elixirc_paths(:test)` and need no `Code.require_file/2` in the helper — requiring them as well compiles each twice and prints a "redefining module" warning per file.

`config/test.exs` wires `config :phoenix_kit, repo: PhoenixKitHelloWorld.Test.Repo`. Without that line every call through `PhoenixKit.RepoHelper` crashes with "No repository configured". It also honours `PGUSER`, `PGPASSWORD`, `PGHOST`, `PGDATABASE` (point the suite at a database the role may not `CREATE`), `PGPOOL` (bound the pool on a shared instance; the default is `schedulers_online() * 2`) and `MIX_TEST_PARTITION`.

Support modules:

| Module | Role |
|---|---|
| `Test.Repo` (`test/support/test_repo.ex`) | Ecto repo for tests |
| `DataCase` (`data_case.ex`) | Sandbox setup, auto-tags `:integration` |
| `LiveCase` (`live_case.ex`) | Thin wrapper over `Phoenix.LiveViewTest` with router and endpoint wiring, on a shared sandbox — rows the test writes are visible to the LiveView. `fake_scope/1` builds a scope, `put_test_scope/2` seeds it into the session, `user_fixture/1` inserts a real user for anything with a foreign key to `phoenix_kit_users` (notifications) |
| `Test.Hooks` (`hooks.ex`) | `on_mount :assign_scope` — replicates core's admin `live_session` by mirroring the session scope onto `:phoenix_kit_current_scope` / `:phoenix_kit_current_user` |
| `Test.Endpoint` / `Test.Router` / `Test.Layouts` | Minimal Phoenix plumbing so LiveViews render under `Phoenix.LiveViewTest.live/2`. `Test.Layouts.app/1` renders flashes, which flash assertions depend on |
| `ActivityLogAssertions` | `assert_activity_logged/2` and `refute_activity_logged/2`, querying `phoenix_kit_activities` directly with action / actor_uuid / metadata-subset matching |

Conformance tests worth knowing about: `test/phoenix_kit_hello_world_test.exs` (behaviour callbacks, tab shape, path helpers, `version/0` against `Mix.Project.config()[:version]`), `test/core_pin_conformance_test.exs` (the `:phoenix_kit` requirement), `test/schema_prefix_conformance_test.exs` (scans `lib/` and fails when a table-backed schema omits `use PhoenixKit.SchemaPrefix`), and `test/phoenix_kit_hello_world/project_extension_test.exs` (the extension catalog, and the tab LV mounted off-router with the hub's session).

Two things the suite needs set up by hand, both shown in `hello_live_test.exs`: a `Scope.can?/2` check only passes with the module registered (`PhoenixKit.ModuleRegistry.register/1`) and enabled (`enable_system/0`), and a notification is only created for a recipient that is a real user row. A test that seeds a notification to prove a `handle_info` clause writes the row with the Repo, because `PhoenixKit.Activity.log/3` broadcasts to the subscribed LiveView and would make every clause pass.

Known noise: `Cache settings unavailable` warnings where a test writes a setting (no settings cache runs in the suite), and `ComponentsLive` tests take about two seconds each — the page renders core components that read settings uncached.

```bash
mix test                                          # all tests (:integration excluded without a DB)
mix test test/phoenix_kit_hello_world_test.exs    # module behaviour only
mix test test/phoenix_kit_hello_world/web         # LiveView smoke tests only
for i in $(seq 1 10); do mix test; done           # stability check — catches sandbox / activity-log flakes
```

## Feature notes

| Feature | Constraint | Guide |
|---|---|---|
| Section decomposition in `ComponentsLive` | A section that reads LiveView state declares an `attr` for each value it reads; sections stay in the same module as `render/1`, and no section renders a page header (the admin layout owns it) | [`dev_docs/guides/section-decomposition.md`](dev_docs/guides/section-decomposition.md) |
| The `AGENTS.md` skeleton every module follows | Eleven headings in a fixed order, all present; Conventions before Architecture; rules and pointers here, paragraph-length feature narrative in `dev_docs/guides/`; no chronology; the Versioning and Pull-requests blocks byte-identical across repos | [`dev_docs/guides/agents-md-skeleton.md`](dev_docs/guides/agents-md-skeleton.md) |

Everything else is documented in `@moduledoc`s and in `README.md`, which is the long-form module-authoring guide this repo exists to carry.

## Versioning & releases

SemVer. The version is single-sourced in `mix.exs` (`@version`); `version/0`
reads it at compile time and the behaviour test asserts against
`Mix.Project.config()[:version]`, so nothing else needs bumping.

Release procedure (the steps the maintainer runs):

1. Bump `@version` in `mix.exs`; add a `CHANGELOG.md` entry headed `## x.y.z - YYYY-MM-DD`.
2. `mix precommit` clean.
3. Commit (`"Bump version to x.y.z"`) and push; verify the push landed.
4. `mix hex.publish`.
5. Tag, matching the form of the newest existing tag (`git tag --sort=-creatordate | head -1` shows it), and push the tag.
6. GitHub release via `gh release create` if the repo does those (`gh release list` shows whether it does).

Tags are immutable pointers: never tag before the commit is pushed and the
publish has succeeded.

## Pull requests & commits

- Commit messages start with an action verb (`Add`, `Update`, `Fix`, `Remove`, `Merge`).
- Version bumps and CHANGELOG entries land with the release commit on upstream, not in feature PRs.
- **Review files** (same rule as `phoenix_kit` core). Where a review goes depends on what was reviewed:

  | What was reviewed | Where the review goes |
  |---|---|
  | One pull request | `dev_docs/pull_requests/{year}/{pr_number}-{slug}/{AGENT}_REVIEW.md` |
  | A release (everything since the last release, before the next) | `dev_docs/release_reviews/{version}/{AGENT}_REVIEW.md` |
  | Anything else (direct commits, a batch of merges, a topic, a week) | `dev_docs/reviews/{YYYY-MM-DD}-{topic}/{AGENT}_REVIEW.md` |

- ⚠️ **`dev_docs/pull_requests/` holds pull requests only.** Every folder in it starts with a real PR number. A review of anything that is not one PR goes to `release_reviews/` or `reviews/`. A review of several PRs at once writes one file per PR there and its summary in `reviews/`.
- **Only `pull_requests/` has a `{year}/` level.** `release_reviews/` is by version (`1.2.0`, no `v`), `reviews/` by the day of the review and a topic (`2026-11-05-direct-commits`).
- **A release review is filed under the version it is for**, not under a date. The folder is made when the first review is written, and is used by every agent reviewing that release.
- **Each agent writes its own file** (`CLAUDE_REVIEW.md`, `CODEX_REVIEW.md`, `GEMINI_REVIEW.md`, …) and never edits another agent's. A second review of the same thing by the same agent is a new section in its own file, or a file with the date in its name (`CODEX_REVIEW_2026-11-21.md`). `FOLLOW_UP.md` beside the reviews records how each finding was resolved.
- **A review is written to its file, not only said in the chat.** A review that fixed things names the commits.
- **Severities:** `BUG - CRITICAL/HIGH/MEDIUM`, `IMPROVEMENT - HIGH/MEDIUM`, `NITPICK`.

## TODOs

None. The README's JavaScript section teaches prebuilt bundles declared by `js_sources/0`, which was the one deferred item.
