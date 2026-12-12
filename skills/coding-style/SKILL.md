---
name: coding-style
description: Enforces a terse, explicit coding style — destructuring, single-object named args, named types, no nested calls, simple returns. Always on once loaded. Use on any coding or review task; TypeScript examples where language-specific.
---

# Coding style

Always on once loaded. Applies to any language; examples use TypeScript where idiom differs. Escape hatch at end governs overrides.

- Destructure on assignment, never assign field-by-field: `const { title } = data`, not `const title = data.title`. Renames and defaults are idiomatic: `const { films: filmSlugs = [] } = page`. Where the language has no destructuring, pull needed fields into named locals once, up top. Property access stays only for mutation targets (`uri.pathname = href`, `this.x = x`).
- One `args: IXArgs` parameter per function, destructured on line 1: `const { ref: agentRef, type } = args;`. Never destructure a typed signature — React components included: `props: IProps`, destructured on line 1. Signature destructuring survives only for tiny callbacks.
- Never nest calls `f(g(x))`. One call per statement, intermediates get names: `const details = toFilmDetails(country, filmdb);`. Fluent chains (`.filter().toSorted().map()`) and one-call callbacks (`.map((g) => slugify(g))`) are exempt.
- No inline type definitions. Every type gets a name: `type I…` in TypeScript (never the `interface` keyword), dataclass/`TypedDict` in Python.
- Returns are dumb: never `await`, never nested, no branching logic. Precompute into named consts, then return a name, a shorthand literal, or one short call or fluent chain.
- Guard clauses first. Early `return;`, `return [];`, or `return false;` is the standard "not found / nothing to do" exit, before any real work.
- File names follow language convention (kebab-case TypeScript/JavaScript, snake_case Python/Lua); verb-first functions (`get…`, `to…`, `build…`, `is…`, `register…`); named types carry the language's type prefix (`IUser` in TypeScript). `SCREAMING_SNAKE_CASE` only for env/config keys.
- Small units: one exported function per file where practical, functions roughly 15–40 lines, files rarely over 130 lines.
- Prefer immutable bindings (`const`, `final`, readonly). Rebind (`let`) only for loop accumulators. No `var`.
- Collections via transforms (`map`/`filter`/`find`/`flatMap`) or plain `for…of` loops — both idiomatic; `for…of` is the default sequential loop, including for IO. Short callback params (`(v) => …`, `(s) => …`) are normal in transforms.
- Never callback-only iteration like `forEach` where a transform exists; almost never index loops or `while`. `.push(` only to accumulate inside a loop.
- Async is sequential and stepwise: `const x = await f(…);`. No `.then` chains (a `new Promise` wrapper is the one exception), no unbounded parallelism like blanket `Promise.all`. Bounded parallelism via a limiter (`p-limit`, `mapLimit`) is allowed only when sequential is demonstrably too slow.
- Prefer named function declarations over anonymous callbacks assigned to variables. Framework-mandated handler shapes (a typed const-arrow like `IGetPageFn`, `BaseAgent.register`) follow the framework type instead.
- Fallbacks at extraction, in order: destructuring defaults (apply on `undefined` only), then `??` (applies on `null` or `undefined`). Use `||` only when every falsy value (`0`, `""`, `false`) should fall back. Precompute each fallback; never mix `??` with `||`/`&&` unparenthesized (SyntaxError in JavaScript). Ternaries single and shallow, never nested.
- Parse or cast external data once at the boundary into a named, typed const, then destructure. Virtually no `any`/`Any` or `as any` sprinkled through business logic.
- Type-only imports (`import type`) for types. Import sorting is eslint/prettier's job — never hand-sort. Alphabetical object/type keys (semantic convention, not formatter output) and barrel re-exports where lint does not already enforce them.
- Config through a singleton: `config.get("key")`, keys camelCase, env names `UPPER_SNAKE`. No scattered `process.env`/`os.environ` outside entrypoints and config. Never log config values or secrets, only keys.
- Errors: `throw new Error("…")` (or the language equivalent) at IO boundaries, with messages naming the missing thing and its key: ``throw new Error(`Can't find iso_3166_1 for country: ${country}`)``. `catch` reports to the central sink, then returns a sentinel. No empty catches, no swallowed errors.
- Log through the project's `log` singleton (`log.info/warn/error`), not ad-hoc `print`/`console` in library code.
- Comments sparse and why-only, roughly 1% of lines. No JSDoc/docstring filler. Never restate the next line.
- Tests colocated with source (`<module>.test.ts`, `test_<module>.py`) and laid out arrange / act / assert, with a single blank line between sections: arrange inputs as named consts, act is the single call under test (`const actual = f(…)`), assert against a named `expected` (`expect(actual).toStrictEqual(expected)`). Never inline computations in assertions. `describe` is the short module/function name (`describe("env-file")`); `it` is a behaviour phrase.
- Layout: apps/entries orchestrate and do IO; packages/modules hold types, config, services, helpers, and schema.
- Formatting follows the project's formatter for the language (Prettier, Ruff, StyLua, gofmt). With no config, use that formatter's defaults as-is — double-quotes/semicolons for TypeScript; tabs are a project choice, not Prettier's default — and never hand-format.
- Review: flag violations of these rules as style findings, naming the rule broken.

## React

- Components are named function declarations taking `props: IProps`, destructured on line 1: `export function Foo(props: IProps) { const { film } = props; … }`. Default export only where the framework requires it (routes/pages).
- Handlers inside a component body are const arrows capturing props/state (`const onSelect = () => { … }`). Exempt from the named-declaration preference.
- Precompute values and handlers as named consts above the `return`. Inside JSX, `{cond && <X />}`, a short ternary, and `{items.map((item) => <X key={item.id} />)}` with dumb elements are allowed. One-level utility calls (`clsx`, `t`, style arrays) are exempt from no-nesting when their arguments are dumb or precomputed.
- Custom hooks live in `hooks/use-<name>.ts`, take a single `args` object destructured on line 1. Single primitive parameter is fine when an object adds nothing (`useIsBreakpoint(breakpoint)`).
- Layout is folder-per-feature with colocated helpers, tests, and styles. Top-level buckets hold shared pieces (components, hooks, context/store, types); a feature folder owns its Context too. `index.tsx` is a folder entry point only; component files named after the component (kebab-case). Named exports; inline `style` only for dynamic values.
- Keep state/logic specific to one component inside it. State/logic shared across components moves to a central Context — feature-level by default, global only when truly app-wide — instead of prop drilling through pass-through components. Consumers read via a hook.
- Tests keep AAA layout: arrange props/fixtures as named consts, act is `render(…)` or a user-event interaction, assert is screen queries / `expect(…)`. Snapshot assertions are exempt from the named-`expected` rule.

Escape hatch: project config/lint, language conventions, and explicit instructions override this skill. Framework types that mandate a handler shape, `args` shape, or type form (including `interface`/declaration merging) win over the function-declaration, `args`, and named-type rules.
