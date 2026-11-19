# React — Ayc0's standards

Read this only when the diff touches React components/hooks (`.tsx`/`.jsx`, or a `.ts`/`.js` file that uses hooks). Complements `typescript.md`'s "Hooks, state, and effects" section — read both for React files.

## Effects vs event handlers

- If a state change is only ever caused by one specific user action, handle it directly in that action's event handler — don't set state and then add an `useEffect` that reacts to the change. An Effect re-deriving something that already happened synchronously in an event handler is extra diffing/memory for no reason.
- A function that calls a hook is itself a hook and can only run during render (or inside another hook/component) — don't extract hook-calling logic into a plain function invoked from an async function, loop, or callback outside the component tree.
- Reach for `useLayoutEffect` only when you must measure or mutate the DOM before the browser paints; default to `useEffect` otherwise.

## Memoization — don't reach for it preemptively

- Don't wrap a `useReducer`'s state/dispatch in `useMemo`/`useCallback` — React already guarantees both are stable across renders.
- Don't call back into a reducer/derivation function from inside a `useMemo` to "peek" at the current value — read the value `useReducer`/`useState` already gave you.
- Memoize an object/array literal at the point where it's constructed if it's passed as a prop or dependency and gets recreated every render — don't chase the resulting extra re-renders downstream with more effects/memos.
- Lazy-initialize expensive initial state: `useState(() => computeInitial())`, not `useState(computeInitial())`, so the computation runs once instead of every render.
- Only add `React.memo`/`useMemo`/`useCallback` after observing an actual re-render problem — wrapping everything by default adds indirection without a measured win.

## State

- When several pieces of state always change together (e.g. multiple related `Set`/boolean flags), consolidate them into one `useReducer` action so they update atomically in a single dispatch instead of several sequential `setState` calls.
- Use the functional updater (`setState(prev => ...)`) whenever the next value depends on the previous one, especially inside effects/async callbacks — avoids stale-closure bugs from capturing an old value.
- A `useRef` paired with an effect that compares "previous vs current" is the correct pattern for detecting a transition (e.g. a flag flipping from `true` to `false`) — but only for genuine edge detection, not as a substitute for computing derived state during render.

## Rendering & keys

- Don't use array index as a list `key` when the list can reorder, filter, or have items inserted/removed — use a stable id from the data.
- Keep `useEffect`/`useCallback`/`useMemo` dependency arrays exhaustive and accurate — when refactoring, remove now-unused deps and add new ones rather than leaving a stale array that silently drifts from what the callback body actually uses.
