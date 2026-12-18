---
name: coding-style-react
description: Adds personal React coding conventions on top of react-best-practices. Use for React components, hooks, JSX, state, context, testing, and feature structure.
---

# Coding style: React

Supplement `react-best-practices` (or the active React framework skill); do not replace
framework guidance or project conventions.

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

Precedence: React framework guidance and project lint/config win. This skill only adds
personal conventions where both allow a choice.
