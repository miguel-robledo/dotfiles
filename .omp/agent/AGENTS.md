# Global working notes

Default working preferences. Hard boundaries and mandatory operating rules live
in `RULES.md`; project-specific `AGENTS.md` files may specialize these defaults
but must not weaken those rules.

## Verification

- Validate web UI and running app behavior in the browser (`browser` prelude).
  Never substitute HTTP APIs, curl, source reading, or unit tests for a browser
  check when the user asked for one.
- If the browser path is blocked, raise it as a blocker. Do not silently switch
  to another method.
- Browser tabs attach to the persistent Chromium at `http://127.0.0.1:9222`
  (profile `~/.omp/chromium-profile`, service `omp-chromium`). If the endpoint
  is down, run `systemctl --user start omp-chromium` and retry.

## Working style

- Prefer Bun over npm when both are practical.
- Fix the shared root cause rather than patching one call site.
- Keep changes inside the requested scope; name anything you deliberately skip.
