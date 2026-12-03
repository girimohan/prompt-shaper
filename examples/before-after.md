# Before / after examples

These show the kind of output `/prompt-shaper:shape` aims for. Paths marked `(found)` are
ones the shaper located in the project; `(guess)` means it could not confirm them.

---

## 1. Vague bug report

**Before**

```
login is broken again pls fix, it worked yesterday
```

**After**

```markdown
**Goal:** Users can log in again.
**Type:** bug

**Context**
- Where: `src/auth/login.ts` (found), `src/pages/Login.tsx` (found)
- Now: login fails; worked yesterday, so a recent change is the likely cause

**Task**
1. Reproduce the failure and capture the exact error.
2. Check commits since yesterday touching `src/auth/`.
3. Fix the root cause.

**Done when**
- [ ] Logging in with a valid test account succeeds
- [ ] Existing auth tests pass

**Assumptions:** "broken" means login fails for every user, not one account.
```

Questions:
1. What do you see when it fails — an error message, a blank page, or a redirect loop?

> Reply **go** to run this brief, edit it, or answer the questions first.

---

## 2. Rambling feature idea

**Before**

```
i want something like a dark mode thing for the app, like users can toggle it maybe
in settings, and it should remember it, oh and also the charts look bad in dark so
handle that too i guess
```

**After**

```markdown
**Goal:** Users can switch between light and dark themes, and their choice persists.
**Type:** feature

**Context**
- Where: settings page `src/pages/Settings.tsx` (found); charts in `src/components/charts/` (found)

**Task**
1. Add a light/dark toggle to the Settings page.
2. Persist the choice across reloads.
3. Make charts readable in dark mode (axis, grid and label colours).

**Constraints**
- Use the existing styling approach; no new UI library.

**Done when**
- [ ] Toggling switches the whole app's theme immediately
- [ ] Reloading keeps the chosen theme
- [ ] Charts are legible in both themes

**Out of scope:** redesigning charts beyond colour fixes.
**Assumptions:** persist in localStorage; default to the OS preference on first visit.
```

> Reply **go** to run this brief, edit it, or answer the questions first.

---

## 3. Several tasks at once

**Before**

```
add tests for the payment module, also rename utils to helpers everywhere and update readme
```

**After** — split into three briefs, with an order:

> Suggested order: **2 → 1 → 3** (rename first so new tests use the final names; README last).

```markdown
### 1
**Goal:** The payment module has unit tests for its public functions.
**Where:** `src/payment/` (found)
**Done when:** - [ ] new tests pass with the project's test command
**Out of scope:** changing payment logic (report bugs found, don't fix them)

### 2
**Goal:** `utils` is renamed to `helpers` across the codebase with no behaviour change.
**Constraints:** update all imports; no other edits
**Done when:** - [ ] build and existing tests pass - [ ] `grep -r "utils"` finds no stale imports

### 3
**Goal:** README reflects the rename and mentions the new tests.
```
