# Code
Follow YAGNI principles, and prefer one-liner solutions

# Commits
- Never add yourself as a co-author in any commits
- If you are commiting on behalf of the user, prefer to not add a body to the
  commit message. A title is more than enough unless explicitly asked by the
  user

# Tools - NEVER GREP/SHELL-FIND a large dependency tree
NEVER shell-grep (`grep -r`, `rg`, `find ... -name '*'`, `grep -rln`, `awk`)
walks over dependency trees unless EXPLICITLY REQUIRED

This includes:
- Python: `packages/*/src` is fine; **avoid** grep across `node_modules`,
  `__pycache__`, `.venv`, `dist`, `build`, the entire monorepo.
- JS/TS: **avoid** grep across `node_modules`, `dist`, `build`, `.next`,
  `coverage`.
- General: `rg -r` / `grep -r` on a path containing any of the above, including
  as a parent directory

# Builds

Never do `npm run build` without a --noEmit. Cleaning up this trash is a full
time work if performed.
