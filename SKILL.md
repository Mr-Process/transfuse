---
name: blood-quick-card
description: A one-screen Blood language card for editors and coding agents: the everyday syntax choices and the standard-library signatures most code needs. Derived from the repo's own skills/blood/SKILL.md at commit acb1244a.
---

# Blood quick card

Source: `skills/blood/SKILL.md` and `skills/blood/references/` in https://github.com/anomalyco/blood at commit `acb1244a`. Use the repo's full skill when working on the compiler; this card is the short version for everyday `.blood` edits.

## Write this, not that

| Write | Not |
|---|---|
| `let i: u64 = 0`; `i += 1` | `let mut` |
| `s.len()`, `v.len()`, `m.len()` | `s.len` |
| `.Some(x)`, `.None`, `.Ok(x)`, `.Err(e)` | `Option.Some { value: x }` |
| `f()?`, `f() catch { E { .. } => v }`, `f() ?? v` | `match (try f())` |
| `f(mut x)`, `f(move x)` | `f(x)` for `mut`/`move` |
| `fn f(x: T) -> U needs { S } fails { E }` | `needs`/`fails` before `-> U` |
| `if x is .Some(v)`, `let .Some(v) = x else { return }` | 2-arm `match` |
| `std.u64.MAX`, `fail .BadInput` | `u64::MAX`, `fail MyError.BadInput` |
| `'\n'`, `x + 1`, `[]`, `Vec.filled(n, 0)`, `Map.new()` | `10u8`, `[0; n]` for `Vec` |
| `x.to_u64()`, `"hi $name"`, `s.push(t)` | `as`, `"$u.age"`, `+` on `str` |
| `get_view` / `get_cloned` (`get` fails, `[i]` traps) | `v.get(i)?` |

## Finish gate

1. `blood check`
2. `blood test`
3. `blood lint`
4. `blood build` for a binary

## Before writing a helper

- `blood pkg search <keyword>` (offline catalog)
- `blood map --sig 'std.*<keyword>*'`

Pre-alpha: no back-compat before 1.0; `std.crypto`, BLAKE3 in `std.hash`, and crypto/TLS packages are unaudited.
