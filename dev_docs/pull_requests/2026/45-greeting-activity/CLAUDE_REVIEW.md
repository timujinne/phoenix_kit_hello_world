# Claude review — the week of 2026-11-26 to 2026-12-05

Scope: everything that landed on `main` in that window, PR #45 and the commits around it.

- `2e1a1d6` Add the Content-Security-Policy pattern (direct to main, base of PR #45)
- PR #45 — greeting form that logs an update with `changes:` (`17d9f00`…`f16ef3e`), plus the Codex review fixes (`a7f1fc6`, merged as `c621abd`)
- `be4473a`, `38ab504` dependency upgrades (`mix.lock` only)

Method: read every changed file in context, then checked each claim about the core floor against the published `phoenix_kit` 3.5.0 package (`mix hex.package fetch phoenix_kit 3.5.0`). Also ran the full suite with core resolved at exactly 3.5.0, in a scratch worktree against its own database.

## Findings

### BUG - HIGH — `mix.lock` no longer resolved the core floor, so the suite stopped proving it

AGENTS.md ("The core floor is what the code may use") and `core_pin_conformance_test.exs` both say the lock resolves the 3.5.0 floor, "so the suite proves" every core call against it. That stopped being true when `8a22646` moved the lock to 3.8.0, just before this window. The week's `lib upgrades` / `Lib upgrades` commits moved it again, to 3.10.0. This week's code is the first to depend on core behaviour the floor might lack: `ActivityList.summarize_details/1` in `EventsLive`, the reserved `"changes"` metadata key, and the absence of `PhoenixKitWeb.CSP` that `Web.CSP` feature-detects. The Codex follow-up's "verified with the committed Hex lock" therefore verified 3.8.0, not the floor.

Verified: the 3.5.0 package has `summarize_details/1`, `Activity.changes_key/0` and `split_changes/1`, and no `PhoenixKitWeb.CSP`. With core at exactly 3.5.0, all 247 tests pass. The code was correct. What had broken was the safety net.

Fix:
- `mix.lock` re-pinned to `phoenix_kit` 3.5.0. Every other upgrade from the week stays, including `db_connection` 2.10.3 (the CVE fix). Only core's own ecosystem deps (`etcher`, `fresco`, `leaf`) step back to the versions 3.5.0 requires. `asn1_compiler`, `cbor`, `wax_` and `x509` were needed only by newer cores, so they leave the lock (`mix deps.unlock --unused`, which `mix precommit` checks).
- `pk_dep/3` takes `<APP>_FLOOR=1`, which asks for exactly the requirement's floor. `PHOENIX_KIT_FLOOR=1 mix deps.update --all` updates every other dependency and holds core at 3.5.0. Checked in the worktree.
- New test `mix.lock resolves the core floor…` in `core_pin_conformance_test.exs` fails on a lock off the floor, and its message gives the re-pin command. It is skipped under `PHOENIX_KIT_PATH`.
- AGENTS.md "Commands" documents the update procedure.

Trade-off on record: with the floor locked, the suite runs `Web.CSP` only on its no-op path. The restore path (`on_mount/4` with session nonces) asserts only when a newer core is resolved, e.g. under `PHOENIX_KIT_PATH`. This is the point of the feature-detecting design: the floor path is the one every host is guaranteed to run.

### IMPROVEMENT - MEDIUM — the tone list was kept in two places

`DemoGreeting` validates `tone` against `@tones` (`tones/0`), but `HelloLive.tone_options/0` hard-coded its own `"casual"` / `"formal"` values, and nothing called `tones/0`. If a tone were added to the schema, the form would never offer it. If a tone were removed, the form would still offer a value that `validate_inclusion/3` rejects. Fixed: the options are built from `DemoGreeting.tones/0`, and a `tone_label/1` clause supplies each translated label. A tone with no label fails the render loudly instead of displaying a raw value. New test: `the tone select offers exactly the schema's tones`.

### NITPICK — a failed greeting log dropped its reason

`log_greeting_update/3` matched `{:error, _reason}` and flashed "Check the server logs." It never wrote the reason to the logs itself, unlike `log_and_report/3` on the same page. Fixed: it now logs a `Logger.warning` with the reason.

### NITPICK — the update snippet named the wrong resource type

The copy-paste `@update_snippet` logged a greeting row with `resource_type: "hello_world"` and a `resource_uuid`. In this module, `"hello_world"` is the type for events that have no resource. `"hello_world_greeting"` is the greeting's type, and it is the one `resource_links/0` resolves. Fixed in the snippet. The live demo has no row, so it keeps `"hello_world"` without a uuid, as AGENTS.md "Data model" describes.

### NITPICK — `DemoGreeting.activity_changes/1` had no `@spec`

It was the only public function in the module without one. Added.

## Checked and fine

- **CSP helper.** `nonce/1` and `on_mount/4` call core through `Code.ensure_loaded?/1` + `function_exported?/3` + `apply/3`. They return `nil` / `{:cont, socket}` on 3.5.0 and match core 3.10's `PhoenixKitWeb.CSP` (`nonce/1`, `on_mount/4`, the `"phoenix_kit_csp_nonces"` session key). `ProjectHelloTabLive`'s `on_mount` is correct for a view embedded with `live_render`. The lint test's heuristics (heredoc blanking, `in_heex?`, the handler regex with its `only=` exclusion) behave as described, and no file in `lib/` trips them.
- **Greeting form.** The base permission is re-checked against the live scope on both events, with a `when is_binary/1` shape guard on the submitted fields. A blank greeting fails `validate_required` because the schema has no field defaults. State advances only after `Activity.log/3` succeeds. An unchanged save logs nothing. `activity_changes/1` reads `changeset.data`, so the "from" value is the value before the update. Nothing queries the database in `mount/3`.
- **Events.** `hello_world.greeting_updated` is in `@action_types`, and the sender test drives it. `summarize_details/1` returns `nil` for empty metadata, which the template's `if summary` relies on.
- **Gettext.** `mix gettext.extract --check-up-to-date` passes. No `#, fuzzy` entries, and `et` / `ru` have no empty `msgstr`.
