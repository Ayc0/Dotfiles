# CSS / Less / CSS Modules — Ayc0's standards

Read this only when the diff touches `.css`/`.module.css`/`.less` files.

## Reuse & naming

- Don't redefine a custom property if an equivalent already exists in a shared file — import/reuse it.
- Rename a variable when its name no longer matches its domain (e.g. after a module move) — don't leave stale naming.
- In CSS Modules, name classes for what they represent, not BEM-style modifier suffixes (`.isEmpty`, not `.isListEmpty`) — module scoping already namespaces for you.

## Question unnecessary complexity

- Push back on an added class/wrapper/rule that doesn't visibly change anything — don't accept CSS additions without understanding what they're for.
- Be skeptical of new lint rules that add verbosity without solving a demonstrated problem (e.g. forcing an explicit `&` prefix that doesn't change output). Raise for discussion, don't enforce blindly.
