---
name: coding-style-angular
description: Adds personal Angular coding conventions on top of angular-developer. Use for Angular components, services, templates, routing, forms, RxJS, testing, and feature structure.
---

# Coding style: Angular

Supplement `angular-developer`; do not replace its framework guidance or project
conventions.

- Use standalone components. Declare template dependencies in `imports`; for non-trivial
  templates keep TypeScript and HTML in separate files (`templateUrl`).
- Use built-in control flow: `@if`, `@for`, `@switch`.
- Inject dependencies into private readonly fields:
  `private readonly service = inject(Service);`.
- Use `signal()` for state, `computed()` for derivation, and `input()`, `output()`, or
  `model()` for component contracts.
- Use `effect()` sparingly for required side effects. Clean subscriptions with
  `takeUntilDestroyed()` or `DestroyRef.onDestroy()`.
- Use `@Injectable({ providedIn: "root" })` for application services and keep RxJS
  observable flows in their service layer.
- Use typed Signal Forms for new Angular 22+ forms. Reuse shared field controls.
- Keep component-local state in the component or colocated store. Do not duplicate state
  across parent and child components.
- Declare host classes and attributes in component `host` metadata.
- Order class methods consistently: constructor, public/protected, private.
- Extract stateless methods into named functions in colocated `*-utils.ts` files.
- Use feature folders. Place shared pieces in a shared folder and public exports in a
  colocated `index.ts` barrel.
- Keep transport types in API or transport code. Convert them to domain types before
  feature code consumes them.
- Use intent-based names. Component selectors use `app-*`; directive selectors use
  `appCamelCase`.
- Parse external configuration and API data once at the boundary. Throw named errors for
  missing or invalid required values.
- Cache request-independent reference/configuration lookups with
  `shareReplay({ bufferSize: 1, refCount: false })` only where an explicit invalidation or
  expiry path exists; never cache user, permission, or session data.
- Colocate Vitest `*.spec.ts` files. Use AAA with named `actual` and `expected` values.
- Use behavior phrases for `it(...)`; use `describe("ShortModuleName")`.

Precedence: Angular framework guidance and project lint/config win. This skill only adds
personal conventions where both allow a choice.
