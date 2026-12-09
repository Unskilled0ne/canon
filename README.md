> **Moved.** This guard is now `canon` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# canon

**One value per query parameter — HTTP parameter pollution proven blocked both ways in CI.**

HTTP never defined what `?role=user&role=admin` means, so different code picks
different occurrences. A security filter may inspect the **first** value while the
handler (or a downstream service) uses the **last** — and an attacker lives in
that gap: the filter sees `user` and allows the request, the app acts as `admin`.
`canon` demonstrates the differential, then shows that requiring exactly one value
per parameter removes it — on every push.

```
first_value_unsafe("role=user&role=admin", "role")  ─► "user"   (what the filter checks)
last_value_unsafe( "role=user&role=admin", "role")   ─► "admin"  (what the handler uses)
    → filter allows "user", app runs as "admin"                  → PRIVILEGE BYPASS (the risk)

get_param_safe("role=user&role=admin", "role")        ─► DuplicateParam  → BLOCKED
get_param_safe("role=user", "role")                   ─► "user"          → OK
```

## How it works

[`canon.py`](canon.py):

- **`get_param_safe(query, key)`** — parses the query and raises `DuplicateParam`
  if the key appears more than once; otherwise returns the single value (or
  `None`). Used at **both** the check and the use, so they can never disagree —
  either both see one value, or both reject.
- **`first_value_unsafe` / `last_value_unsafe`** — pick the first/last occurrence,
  included only to demonstrate the parsing differential in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_hpp.sh
```

Expected tail:

```
 canon parameter pollution: 8 passed, 0 failed
```

## Layout

```
canon.py            get_param_safe (reject duplicates) + first/last_value_unsafe (the demo)
tests/test_canon.py the two-way proof (first/last differential bypasses a filter, then duplicates rejected)
tests/run_hpp.sh    runs it in a pinned Python image
.github/workflows/  CI: the parameter-pollution proof + shellcheck
```

## Limits (what this does and does not prove)

- **The real cause is two parsers disagreeing — unify them.** Rejecting
  duplicates is the robust fix; if you must accept repeats (genuine multi-value
  fields), define the semantics once and use the *same* parsing everywhere,
  including any WAF or proxy in front, which may split parameters differently.
- **Pollution happens in more than the query string.** The same differential
  arises across the query vs the body, across `;` vs `&` separators, and in
  headers; apply one canonical parse per input and validate the value you will
  actually use.
- **Validate the value, not just its uniqueness.** Uniqueness stops the
  differential; still allowlist the value itself (e.g. role ∈ known set) — see the
  companion `stencil` mass-assignment and `warrant` authorization repos.
- **`*_unsafe` helpers are a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).
