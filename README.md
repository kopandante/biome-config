# @kopandante/biome-config

Shared Biome configuration for **all Next.js projects**. One source of truth for the house
lint/format standard plus enforcement of the project conventions:

- **`noAlert: warn`** — no `alert`/`confirm`/`prompt`; use a shadcn Dialog / Sonner toast.
  (Ships at `warn` for fleet migration; promote to `error` once the fleet is clean.)
- **`noRestrictedElements: warn`** — no native `<button>/<input>/<select>/<textarea>/<dialog>`;
  use the shadcn primitives. (`components/ui/**` is exempted — that is where the primitives live.)
- House base: tab indent, double quotes, `recommended` + curated a11y/perf/suspicious warns,
  CSS neither linted nor formatted (both disabled; Biome still parses `.css`, so CSS syntax
  errors surface — style governance lives in design-lint and the content-guard hook). Note:
  explicit-path CSS commands (`biome format x.css`) now exit 1 "No files were processed" —
  pass `--no-errors-on-unmatched` in per-file tooling like lint-staged.

> **Hardcoded colors** are intentionally **not** enforced via Biome here: no Biome color rule
> applies to this TS/JSX stack, and string-content matching via GritQL plugins was evaluated
> and rejected (on 2.4). Colors are enforced globally by the `content-guard` hook in `~/.claude`
> (covers every editor write, every repo). This package is the **linter** layer; the hook is the
> **global** layer.

## Adopt in an existing project

```sh
bun add -D github:kopandante/biome-config   # or the npm name once published
```

Then make the project's `biome.json` extend it (local keys override the shared ones):

```json
{
	"$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
	"extends": ["@kopandante/biome-config/biome.json"]
}
```

The vendored `$schema` path always matches the installed `@biomejs/biome`, so it never drifts;
a versioned URL (`https://biomejs.dev/schemas/<version>/schema.json`) works too when it matches
your binary. Project overrides are extra keys next to `extends`; `extends` merges
least-relevant-first, so anything the project sets wins over the shared base. Rule *groups*
deep-merge, but re-declaring a single rule replaces its **entire** options object — to extend
a rule that carries options (e.g. add an element to `noRestrictedElements`), copy the base's
full options and add yours; a partial re-declaration silently drops the base's restrictions.

> **Keep `biome.json` strict JSON.** Verified on 2.5.10: a `//` comment inside `biome.json`
> makes Biome silently stop applying the config (no error — rules and `extends` just stop
> firing), and a trailing comma is a hard config error. Comments are only safe in `biome.jsonc`.

> **Planned follow-up** (tracked in [kopandante/todo#160](https://github.com/kopandante/todo/issues/160)):
> `linter.rules.recommended` is deprecated in Biome 2.5 in favor of `rules.preset` and will be
> removed in Biome 3. `preset` is a hard config error on 2.4.x binaries, so this package keeps
> `recommended` while any fleet client still runs 2.4.

## New projects

Every new Next.js project must start with the two lines above (`bun add -D` + `extends`).
Do not copy the rules inline — extend, so the standard stays in one place and cannot drift.

## Versioning

Bump `version` on any rule change — but know the channel: `github:` installs resolve to the
default-branch HEAD and **ignore the version field entirely** (no semver fence). Consumer repos
pin an immutable commit SHA in their lockfile; `bun install` honors the pin, `bun update`
re-resolves to HEAD. A config release therefore reaches a consumer only via an explicit re-pin
(or its next `bun update`) — roll out breaking config changes (like the future `preset`
migration) only when every consumer's binary can accept them, because one straggler's
`bun update` pulls HEAD with no version gate. A rule that would turn existing code red ships
at `warn` first (migration), then is promoted to `error` once the fleet is clean.
