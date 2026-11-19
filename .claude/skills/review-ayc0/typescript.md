# TypeScript / React — Ayc0's standards

Read this only when the diff touches `.ts`/`.tsx`/`.js`/`.jsx` files.

## Comments

- File-level headers use `//`, never JSDoc (`/** */`). JSDoc is for exported functions/variables/types/props only.
- Keep comments slim and to the point — one short line, not a multi-line explanation. If it doesn't fit on one line, it's saying too much; cut it down to the one non-obvious fact worth keeping.

## Props & component structure

- Define a top-level `{ComponentName}Props` interface; don't inline the prop type in the signature.
  ```tsx
  interface ItemCardProps { item?: Item }
  export const ItemCard = ({ item }: ItemCardProps) => { ... };
  ```
- Combining prop types: prefer `extends` over `&` — faster for the type checker, reads cleaner. Prefer a named `XxxProps` type over `React.ComponentProps<typeof X>` when one exists.
  ```tsx
  // prefer
  interface FormSelectProps extends SelectProps { label: string }
  // avoid
  ({ label, ...rest }: { label: string } & React.ComponentProps<typeof Select>) => ...
  ```
- Don't pass a prop equal to its own default (e.g. `padding="md"` on a component already defaulting to `"md"`) — noise.
- If a component accepts a props-bag type (`PaddingProps`), `extends` it for granular props (`paddingX`) instead of inventing bespoke ones (`gridPaddingX`).
- Name state/booleans/constants for *why*, not implementation trivia — `hasUserInteractedWithName` not `isDirtyName`. Disambiguate constants that collide with an existing export (`ONE_MINUTE_IN_SECONDS` vs `utils/time`'s `ONE_MINUTE`).
- Spread props first, never last, so explicit props win — applies to any spread, not just `...rest`.
  ```tsx
  // prefer
  <Pill {...sharedPillProps} placement="above" onClick={onExpand} />
  // avoid
  <Pill placement="above" onClick={onExpand} {...sharedPillProps} />
  ```
- Name a callback prop by what it *is*, not by the fact that it's a function:
  - It's an action the parent performs on request (create/save/submit/delete/fetch/...) → no `on*` prefix, name it after the verb: `createDraftPullRequest`, `saveDraft`.
  - It's a side-effect notification the component fires after something happened (often optional, fire-and-forget) → prefix with `on*`: `onDraftPullRequestCreated`, `onClose`.
  ```tsx
  interface FooProps {
      createDraftPullRequest: (input: Input) => Promise<Result>; // action, caller awaits the result
      onDraftPullRequestCreated?: (url: string) => Promise<void>; // side-effect notification, optional
  }
  ```

## Type safety

- Never use `as` — fix the underlying logic (narrow earlier, add a type guard) instead of asserting past the checker.
- Use `!` only when you hold information TS structurally can't infer (e.g. right after a runtime check it can't narrow through) — not as a shortcut past an unread type error.
- Use `import type { Foo }` for type-only imports — required under `isolatedModules`, lets the bundler elide them.
- Prefer `satisfies` over `as` when validating an object literal against a type — keeps the literal's narrower inferred type instead of widening it.
  ```tsx
  const config = { mode: 'dark' } satisfies Config; // mode stays 'dark', not Config
  ```
- Prefer `??` over `||` for defaults whenever the left side can legitimately be `0`/`''`/`false`.
- Exported functions/consts need explicit return/element types — surfaces breaking changes at the definition site, required under `--isolatedDeclarations`.

## Hooks, state, and effects

- Return a teardown function from any `useEffect` that registers a subscription/listener/timer — missing cleanup leaks memory and can double-fire handlers across remounts.
- Don't mirror computable data into a separate `useState`/Context — derived state is an anti-pattern.
- `usePrevious` gives "value at previous render", not "first value ever" — use a ref or lazy `useState` initializer to capture-once.
- For foreseeable hook error states (e.g. used outside its Provider), fail gracefully (log + safe fallback) rather than throwing at runtime.
- Call a hook directly where its data is needed instead of prop-drilling or Context-wrapping it — cheap hooks (react-query, etc.) are idiomatic to call from multiple places. Exception: pass as a prop only at legacy/cross-package boundaries that can't call the hook themselves.
- Don't validate inputs on every keystroke from the start — apply `:user-invalid`: surface validation after first blur/interaction, and force it on submit.

## API / data fetching

- Never use `isFetching` for user-facing loading UI (flickers on background refetches) — use `isLoading`.
- Don't redeclare a type that already exists elsewhere — import the canonical one.
- Name endpoint/query/mutation exports after what they do, not stale copy-paste naming.
- Guard optional values before template-string interpolation so the string can't silently contain `"undefined"`.
- Don't optional-chain (`?.`) a value the surrounding logic/type already guarantees is non-null.

## Formatting

- Blank line before and after a grouped block (chained `if`s, a function, any logically distinct section) to separate it from surrounding code.
  ```tsx
  // prefer
  if (target.type !== 'node') {
      return;
  }

  const node = nodesMap.get(target.nodeId);
  ```

## Misc JS idioms

- No nested ternaries — use early returns, in a top-level helper or an in-component `useMemo` named after the value (a single-level ternary is fine). Don't ask to move such a `useMemo` to module scope.
  ```tsx
  // avoid
  const label = canExpand ? hasVisible ? `View all ${n}` : `View ${n}` : undefined;
  // prefer
  const getLabel = (canExpand: boolean, hasVisible: boolean, n: number): string | undefined => {
      if (!canExpand) return undefined;
      if (hasVisible) return `View all ${n}`;
      return `View ${n}`;
  };
  ```
- Prefer `ts-pattern`'s `match` over a ternary/`switch` on an enum/union with >1 case. Use `.exhaustive()`, not `.otherwise()` — the latter silently swallows new members added later. Pass `.exhaustive(() => <default>)` for a graceful fallback if an untyped value slips through.
  ```tsx
  const label = match(source)
      .with(Source.CSV, () => 'CSV import')
      .with(P.union(Source.API, Source.SCHEDULED), () => 'Manual import')
      .exhaustive(() => 'Manual import');
  ```
- Use `Number.isNaN`, never global `isNaN` — and check whether a null/zero check was actually intended.
- Prefer one typed `.reduce<{ a: T[]; b: T[] }>(...)` over two manual push-and-cast partitions.
- No barrel files (`index.ts` re-exporting `*`) in packages — use explicit named exports in `package.json`.
- Use native `Set` methods (`a.union(b)`, `.difference`, `.intersection`) instead of spreading into `new Set([...a, ...b])` — check `tsconfig`'s `lib` supports it (ES2024+).
- Under `--isolatedDeclarations`, every exported `const`/function needs an explicit type (an untyped `new Map()` infers fine unexported, then errors once exported). Never patch with `: any`; for an empty placeholder collection shared across differently-typed call sites, use `Map<KeyType, never>`/`Set<never>` — bivariant checking lets it satisfy any expected `Map<KeyType, X>`/`Set<X>`.

## Packages & project structure

- Adding a `workspace:*` dependency also needs a matching `{ "path": "..." }` entry in that package's `tsconfig.json` `references` (alphabetical) — `yarn workspace ... add` doesn't do this for you, so it silently breaks typecheck/build.

## Testing

- Put shared `jest.doMock(...)` in the Jest setup file, not scattered per-file — import-order-dependent mocking is fragile.
- Don't duplicate setup the test infrastructure already provides.
- For type-level tests on non-trivial generics, verify the expected type was actually derived step-by-step, not assumed — a 2-variant case can coincidentally pass a wrong mental model.
- Use `toBeVisible()` for positive presence checks; reserve `toBeInTheDocument()` for the negated form (`.not.toBeInTheDocument()`).
