# @kopandante/biome-config

Shared Biome configuration for **all Next.js projects**. One source of truth for the house
lint/format standard plus enforcement of the project conventions:

- **`noAlert: warn`** — no `alert`/`confirm`/`prompt`; use a shadcn Dialog / Sonner toast.
  (Ships at `warn` for fleet migration; promote to `error` once the fleet is clean.)
- **`noRestrictedElements: warn`** — no native `<button>/<input>/<select>/<textarea>/<dialog>`;
  use the shadcn primitives. (`components/ui/**` is exempted — that is where the primitives live.)
- House base: tab indent, double quotes, `recommended` + curated a11y/perf/suspicious warns,
  CSS untouched by Biome (both linter and formatter disabled — CSS is governed by design-lint
  and the content-guard hook, not this package).

> **Hardcoded colors** are intentionally **not** enforced via Biome here: Biome has no color rule
> applicable to this stack (`noHexColors` is CSS-only and this config disables CSS linting;
> 2.5's `noReactNativeLiteralColors` is React-Native-only), and the GritQL plugin layer did not
> emit diagnostics for string-content matches when evaluated on 2.4 (not re-verified on 2.5).
> Colors are enforced globally by the `content-guard` hook in `~/.claude` (covers every editor
> write, every repo). This package is the **linter** layer; the hook is the **global** layer.

## Adopt in an existing project

```sh
bun add -D github:kopandante/biome-config   # or the npm name once published
```

Then make the project's `biome.json` extend it (local keys override the shared ones):

```json
{
	"$schema": "https://biomejs.dev/schemas/2.5.10/schema.json",
	"extends": ["@kopandante/biome-config/biome.json"]
}
```

Project-specific overrides go as extra keys next to `extends` (no trailing comma after the last
key — a trailing comma is a hard config error and Biome exits without linting). Match the
`$schema` version to your installed `@biomejs/biome` (install `^2.5` for the URL above; a 2.4.x
binary will print a schema-mismatch info line on every run until they match).

`extends` merges least-relevant-first, so anything the project sets wins over the shared base.

> **Planned follow-up:** `linter.rules.recommended` is deprecated in Biome 2.5 in favor of
> `rules.preset` and will be removed in Biome 3. `preset` is a hard config error on 2.4.x
> binaries, so this package keeps `recommended` while any fleet client still runs 2.4.
> Once the whole fleet is on >=2.5, migrate this config with `biome migrate`.

## New projects

Every new Next.js project must start with the two lines above (`bun add -D` + `extends`).
Do not copy the rules inline — extend, so the standard stays in one place and cannot drift.

## Versioning

Bump `version` on any rule change; consumers pick it up on `bun update`. A rule that would turn
existing code red ships at `warn` first (migration), then is promoted to `error` once the fleet is clean.
