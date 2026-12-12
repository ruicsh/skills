---
name: coding-style
description: Enforces a terse, explicit coding style — destructuring, single-object named args, named types, no nested calls, simple returns. Always on once loaded. Use on any coding or review task. TypeScript/JavaScript rules where language-specific; other languages take the principles in local idiom.
---

# Coding style

Always on once loaded. Primary scope: TypeScript/JavaScript, with Python noted where it differs.

Other languages: apply the principles — named locals, named types, guard clauses, boundary
parsing — in local idiom. Ignore syntax-specific rules that do not translate (destructuring,
`const`, hooks, fluent chains). Escape hatch at the end governs overrides.

## Functions and returns

- Destructure on assignment, never assign field-by-field: `const { title } = data`, not
  `const title = data.title`.
- Renames and defaults are idiomatic: `const { films: filmSlugs = [] } = page`.
- Where the language has no destructuring, pull needed fields into named locals once, up top.
- Property access stays only for mutation targets (`uri.pathname = href`, `this.x = x`).
- One `args: IXArgs` parameter per function, destructured on line 1:
  `const { ref: agentRef, type } = args;`.
- Never destructure a typed signature — React components included: `props: IProps`,
  destructured on line 1. Signature destructuring survives only for tiny callbacks.
- Never nest calls `f(g(x))`. One call per statement; intermediates get names:
  `const details = toFilmDetails(country, filmdb);`.
- Fluent chains (`.filter().toSorted().map()`) and one-call callbacks
  (`.map((g) => slugify(g))`) are exempt from the no-nesting rule.
- Returns are dumb: never `await`, never nested, no branching logic.
- Precompute into named consts, then return a name, a shorthand literal, or one short call
  or fluent chain.
- Guard clauses first. Early `return;`, `return [];`, or `return false;` is the standard
  "not found / nothing to do" exit, before any real work.
- Verb-first functions (`get…`, `to…`, `build…`, `is…`, `register…`).
- Prefer named function declarations over anonymous callbacks assigned to variables.
- Framework-mandated handler shapes (a typed const-arrow like `IGetPageFn`,
  `BaseAgent.register`) follow the framework type instead.
- Small units: one exported function per file where practical.
- Functions roughly 15–40 lines; files rarely over 130 lines.

## Types and data

- No inline type definitions. Every type gets a name.
- TypeScript: `type I…` (never the `interface` keyword). Named types carry the `I` prefix
  (`IUser`). Python: dataclass/`TypedDict`.
- Parse external data once at the boundary, with runtime schema validation, into a named,
  typed const — then destructure.
- A cast is not validation: never cast unvalidated external data into a trusted type and
  destructure it downstream as if checked.
- Virtually no `any`/`Any` or `as any` sprinkled through business logic.
- Type-only imports (`import type`) for types.
- Import sorting is the formatter's/linter's job — never hand-sort imports.
- Alphabetical object/type keys (semantic convention, not formatter output) and barrel
  re-exports where lint does not already enforce them.
- Fallbacks at extraction, in order: destructuring defaults (apply on `undefined` only),
  then `??` (applies on `null` or `undefined`).
- Use `||` only when every falsy value (`0`, `""`, `false`) should fall back.
- Precompute each fallback; never mix `??` with `||`/`&&` unparenthesized (SyntaxError in
  JavaScript).
- Ternaries single and shallow, never nested.

## Collections and async

- Collections via transforms (`map`/`filter`/`find`/`flatMap`) or plain `for…of` loops —
  both idiomatic.
- `for…of` is the default sequential loop, including for IO (subject to bounded parallelism
  below).
- Short callback params (`(v) => …`, `(s) => …`) are normal in transforms.
- Never callback-only iteration like `forEach` where a transform exists.
- Almost never index loops or `while`.
- `.push(` only to accumulate inside a loop.
- Async is sequential and stepwise where order matters: `const x = await f(…);`.
  Sequential also when state is shared or rate limits apply.
- No `.then` chains (a `new Promise` wrapper is the one exception).
- Independent calls with no ordering or shared-state constraint may run with bounded
  parallelism: a limiter (`p-limit`, `mapLimit`), or `Promise.all` over a known finite,
  small set. Never blanket `Promise.all` over an unbounded or untrusted-size set.

## Errors, config, and logging

- Throw at IO boundaries: `throw new Error("…")` (or the language equivalent), with the
  message naming the missing thing and its key:
  ``throw new Error(`Can't find iso_3166_1 for country: ${country}`)``.
- Chain the underlying cause where the language supports it
  (`throw new Error(msg, { cause })`), so debugging keeps the original failure.
- `catch` reports to the central sink, then propagates the error.
- Return a typed sentinel from `catch` only when the caller contract requires checking it
  on every path. No empty catches, no swallowed errors.
- Config through a singleton: `config.get("key")`, keys camelCase, env names `UPPER_SNAKE`.
- No scattered `process.env`/`os.environ` outside entrypoints and config.
- Never log config values or secrets, only keys.
- Log through the project's `log` singleton (`log.info/warn/error`), not ad-hoc
  `print`/`console` in library code.

## Bindings, naming, comments, tests, layout

- Prefer immutable bindings (`const`, `final`, readonly). Rebind (`let`) only for loop
  accumulators. No `var`.
- File names follow language convention (kebab-case TypeScript/JavaScript, snake_case
  Python/Lua).
- `SCREAMING_SNAKE_CASE` only for env/config keys.
- Comments sparse and why-only, roughly 1% of lines. No JSDoc/docstring filler. Never
  restate the next line.
- Formatting follows the project's formatter for the language (Prettier, Ruff, StyLua,
  gofmt). With no config, use that formatter's defaults as-is — double-quotes/semicolons
  for TypeScript; tabs are a project choice, not Prettier's default — and never hand-format.
- Layout: apps/entries orchestrate and do IO; packages/modules hold types, config,
  services, helpers, and schema.
- Tests colocated with source (`<module>.test.ts`, `test_<module>.py`).
- Test layout is arrange / act / assert, with a single blank line between sections.
- Arrange inputs as named consts; act is the single call under test (`const actual = f(…)`).
- Assert against a named `expected` (`expect(actual).toStrictEqual(expected)`). Never inline
  computations in assertions.
- `describe` is the short module/function name (`describe("env-file")`); `it` is a behaviour
  phrase.
- Review: flag violations of these rules as style findings, naming the rule broken.

## React

- Components are named function declarations taking `props: IProps`, destructured on
  line 1: `export function Foo(props: IProps) { const { film } = props; … }`.
- Default export only where the framework requires it (routes/pages).
- Handlers inside a component body are const arrows capturing props/state
  (`const onSelect = () => { … }`). Exempt from the named-declaration preference.
- Precompute values and handlers as named consts above the `return`.
- Inside JSX, `{cond && <X />}`, a short ternary, and
  `{items.map((item) => <X key={item.id} />)}` with dumb elements are allowed.
- One-level utility calls (`clsx`, `t`, style arrays) are exempt from no-nesting when
  their arguments are dumb or precomputed.
- Custom hooks live in `hooks/use-<name>.ts`, take a single `args` object destructured on
  line 1.
- Single primitive parameter is fine for a hook when an object adds nothing
  (`useIsBreakpoint(breakpoint)`).
- Layout is folder-per-feature with colocated helpers, tests, and styles.
- Top-level buckets hold shared pieces (components, hooks, context/store, types); a feature
  folder owns its Context too.
- `index.tsx` is a folder entry point only; component files named after the component
  (kebab-case). Named exports; inline `style` only for dynamic values.
- Keep state/logic specific to one component inside it.
- State/logic shared across components moves to a central Context — feature-level by
  default, global only when truly app-wide — instead of prop drilling through pass-through
  components. Consumers read via a hook.
- Tests keep AAA layout: arrange props/fixtures as named consts, act is `render(…)` or a
  user-event interaction, assert is screen queries / `expect(…)`.
- Snapshot assertions are exempt from the named-`expected` rule.

Escape hatch: project config/lint, language conventions, and explicit instructions override
this skill. Framework types that mandate a handler shape, `args` shape, or type form
(including `interface`/declaration merging) win over the function-declaration, `args`, and
named-type rules.
