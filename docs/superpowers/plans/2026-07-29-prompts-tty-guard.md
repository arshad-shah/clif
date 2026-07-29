# clif 1.4.1 — TTY guard for text/confirm/number Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make `text`, `confirm` and `number` reject with `PromptError("not-a-tty")` when stdin is not a TTY, instead of rendering a prompt and hanging forever.

**Architecture:** The guard function `requireTTY()` already exists in `packages/clif/src/prompts/prompts.ts:66` and is already called by `password()` and by the shared select/multiselect helper. Three public prompts simply never call it. The fix is to add the call at the top of each, before any output is written, and to cover all six prompts with regression tests.

**Tech Stack:** TypeScript, vitest, pnpm workspaces, changesets, tsup.

## Global Constraints

- Package: `@arshad-shah/clif`, currently `1.4.0` at `packages/clif`.
- Release is a **patch**: `1.4.1`. No API changes, no new exports.
- Repo root: `/Users/ShahA/Documents/practice/clif` (monorepo, remote `arshad-shah/clif`).
- Tests run with `vitest run` from `packages/clif`.
- The guard must run **before** any `write()` call, so a non-TTY invocation produces no partial output.
- Documented contract to satisfy, from `src/prompts/prompts.ts:9`:
  `Running a prompt without a TTY rejects with code "not-a-tty".`
- Existing behaviour of `password`, `select`, `multiselect` must not change.
- `group()` needs no guard of its own — it composes other prompts and inherits theirs.

---

### Task 1: Guard `text`, `confirm` and `number`

**Files:**
- Modify: `packages/clif/src/prompts/prompts.ts:205` (`text`), `:318` (`confirm`), `:658` (`number`)
- Test: `packages/clif/tests/prompts/prompts.test.ts`

**Interfaces:**
- Consumes: `requireTTY()` (`src/prompts/prompts.ts:66`), `PromptError` with `code: "cancelled" | "not-a-tty"`, and the existing test helper `fakeStdio({ isTTY?: boolean })` plus `__testing.setStdio()` / `__testing.resetStdio()`.
- Produces: no new exports. Behaviour change only: `text`, `confirm`, `number` reject with `PromptError` where `err.code === "not-a-tty"`.

- [ ] **Step 1: Write the failing tests**

Append to `packages/clif/tests/prompts/prompts.test.ts`:

```ts
describe("non-TTY stdin", () => {
  afterEach(() => __testing.resetStdio());

  it("text rejects with not-a-tty instead of hanging", async () => {
    const { stdio } = fakeStdio({ isTTY: false });
    __testing.setStdio(stdio);
    await expect(text({ message: "name" })).rejects.toMatchObject({
      name: "PromptError",
      code: "not-a-tty",
    });
  });

  it("confirm rejects with not-a-tty instead of hanging", async () => {
    const { stdio } = fakeStdio({ isTTY: false });
    __testing.setStdio(stdio);
    await expect(confirm({ message: "sure?" })).rejects.toMatchObject({
      name: "PromptError",
      code: "not-a-tty",
    });
  });

  it("number rejects with not-a-tty instead of hanging", async () => {
    const { stdio } = fakeStdio({ isTTY: false });
    __testing.setStdio(stdio);
    await expect(number({ message: "count" })).rejects.toMatchObject({
      name: "PromptError",
      code: "not-a-tty",
    });
  });

  it("password, select and multiselect still reject with not-a-tty", async () => {
    for (const run of [
      () => password({ message: "pw" }),
      () => select({ message: "pick", options: [{ label: "a", value: "a" }] }),
      () => multiselect({ message: "pick", options: [{ label: "a", value: "a" }] }),
    ]) {
      const { stdio } = fakeStdio({ isTTY: false });
      __testing.setStdio(stdio);
      await expect(run()).rejects.toMatchObject({ code: "not-a-tty" });
      __testing.resetStdio();
    }
  });

  it("writes nothing to stderr when stdin is not a TTY", async () => {
    const { stdio, output } = fakeStdio({ isTTY: false });
    __testing.setStdio(stdio);
    await expect(text({ message: "name" })).rejects.toMatchObject({ code: "not-a-tty" });
    expect(output()).toBe("");
  });
});
```

Note: `fakeStdio` currently returns the stdin/stderr pair used by the existing tests. If its return shape does not already expose `stdio` and an `output()` accessor over the captured `chunks`, adjust the two destructurings above to match the helper's actual shape — read `packages/clif/tests/prompts/prompts.test.ts:20-45` and use what it returns. Do not change the helper's existing signature; the other tests depend on it.

- [ ] **Step 2: Run the tests to verify they fail**

```bash
cd packages/clif && npx vitest run tests/prompts/prompts.test.ts -t "non-TTY stdin"
```

Expected: the `text`, `confirm` and `number` cases FAIL by timing out (they hang waiting for input — that is the bug). The `password/select/multiselect` case PASSES. The "writes nothing to stderr" case FAILS.

- [ ] **Step 3: Add the guard to the three prompts**

In `packages/clif/src/prompts/prompts.ts`, add `requireTTY();` as the first statement of each function, before any destructuring or `write()`.

`text` (line 205):

```ts
export async function text(opts: TextOptions): Promise<string> {
  requireTTY();
  const { message, placeholder, validate, required = false } = opts;
```

`confirm` (line 318):

```ts
export async function confirm(opts: ConfirmOptions): Promise<boolean> {
  requireTTY();
  const { message } = opts;
```

`number` (line 658):

```ts
export async function number(opts: NumberOptions): Promise<number> {
  requireTTY();
  const { message, min, max, step } = opts;
```

- [ ] **Step 4: Run the tests to verify they pass**

```bash
cd packages/clif && npx vitest run tests/prompts/prompts.test.ts
```

Expected: PASS, including every pre-existing test in the file.

- [ ] **Step 5: Run the full package checks**

```bash
cd packages/clif && npx vitest run && npx tsc --noEmit
```

Expected: all tests pass, no type errors.

- [ ] **Step 6: Commit**

```bash
cd /Users/ShahA/Documents/practice/clif
git add packages/clif/src/prompts/prompts.ts packages/clif/tests/prompts/prompts.test.ts
git commit -m "fix(prompts): reject with not-a-tty in text, confirm and number

text, confirm and number rendered their prompt and waited forever when
stdin was not a TTY, contradicting the documented contract and hanging
CI and \$(...) command substitution. requireTTY() already existed and was
already used by password and the select/multiselect helper; these three
never called it.

Guard runs before any write, so a non-TTY call now produces no output."
```

---

### Task 2: Release 1.4.1

**Files:**
- Create: `.changeset/<generated-name>.md`
- Modify: `packages/clif/package.json` (version bump, via changesets)

**Interfaces:**
- Consumes: the fix from Task 1.
- Produces: `@arshad-shah/clif@1.4.1` on the public npm registry. The k8s CLI plan depends on `^1.4.1`.

- [ ] **Step 1: Create the changeset**

```bash
cd /Users/ShahA/Documents/practice/clif && npx changeset
```

Select `@arshad-shah/clif`, choose **patch**, and use this summary:

```
Fix text, confirm and number hanging instead of rejecting when stdin is not a TTY. They now throw PromptError with code "not-a-tty", matching password, select and multiselect and the documented contract.
```

- [ ] **Step 2: Do NOT version or publish locally**

This repo releases through `.github/workflows/release.yml`: changesets opens a
"Version Packages" PR on push to `main`, and publishes to npm with OIDC, gated
on the `npm-publish` GitHub Environment which has **required reviewers**.

Running `changeset version` or `changeset publish` locally bypasses that
approval gate, and the publish would fail anyway — npm OIDC tokens are minted
in CI, not on a developer machine.

So this task ends at "changeset committed, PR opened". The version bump and the
publish are performed by CI after a human merges and approves.

- [ ] **Step 3: Build and confirm the fix survives bundling**

```bash
cd /Users/ShahA/Documents/practice/clif/packages/clif && npm run build
```

Expected: build succeeds. (The version in `package.json` is still `1.4.0` at
this point — CI bumps it.)

- [ ] **Step 4: Confirm the fix survives the build**

```bash
cd /Users/ShahA/Documents/practice/clif/packages/clif && node -e "
const s=require('fs').readFileSync('dist/prompts.mjs','utf8');
const guards=(s.match(/f\(\)/g)||[]).length;
console.log('guard call sites in built output:', guards);
" && printf '' | node --input-type=module -e "
import { text } from '/Users/ShahA/Documents/practice/clif/packages/clif/dist/prompts.mjs';
try { await text({ message: 'x' }); console.log('FAIL: resolved'); }
catch (e) { console.log(e.code === 'not-a-tty' ? 'PASS: ' + e.code : 'FAIL: ' + e.code); }
" < /dev/null
```

Expected: `PASS: not-a-tty`. This is the exact reproduction that failed on 1.4.0.

- [ ] **Step 5: Commit the changeset and push the branch**

Commit only the changeset file. Do not use `git add -A` — the repo has a
git-ignored `.superpowers/` scratch directory, and no other file should change
in this task.

```bash
cd /Users/ShahA/Documents/practice/clif
git add .changeset
git commit -m "chore: changeset for prompts not-a-tty fix"
git push -u origin fix/prompts-tty-guard
```

- [ ] **Step 6: Open the pull request**

```bash
cd /Users/ShahA/Documents/practice/clif && gh pr create \
  --title "fix(prompts): reject with not-a-tty in text, confirm and number" \
  --body "text, confirm and number rendered their prompt and waited forever when stdin was not a TTY, contradicting the documented contract and hanging CI and \$(...) command substitution.

requireTTY() already existed and was already used by password and the select/multiselect helper; these three never called it. The guard now runs before any write, so a non-TTY call produces no output.

Adds regression tests covering all six prompts plus an assertion that nothing is written to stderr on a non-TTY call.

🤖 Generated with [Claude Code](https://claude.com/claude-code)"
```

- [ ] **Step 7: Hand off — the release is not ours to complete**

`.github/workflows/release.yml` runs changesets on push to `main` and publishes
with npm OIDC, gated on the `npm-publish` GitHub Environment which has required
reviewers. The remaining steps need a human:

1. Merge this PR to `main`.
2. The release workflow opens a "Version Packages" PR bumping clif to `1.4.1`.
3. Merge that PR and approve the `npm-publish` environment.
4. CI publishes `1.4.1`.

Report the PR URL and stop. Do not attempt to version or publish locally.

- [ ] **Step 8: Confirm before the k8s CLI plan starts**

```bash
npm view @arshad-shah/clif version --registry=https://registry.npmjs.org/
```

Expected: `1.4.1`. The k8s CLI plan's Global Constraints gate on this. Until it
prints `1.4.1`, only k8s CLI Tasks 1-3 may proceed — Task 4 onward depends on
the fixed prompts.

---

## Self-Review

**Spec coverage:** Spec §4 (Prerequisite: clif 1.4.1) requires the guard added to `text`, `confirm` and `number`, regression tests asserting `code === "not-a-tty"` for all six prompts, and publication as 1.4.1. Task 1 covers the guard and tests; Task 2 covers the release. Covered.

**Placeholder scan:** No TBD/TODO. Every code step contains real code. The one conditional instruction (Task 1 Step 1, on `fakeStdio`'s return shape) names the exact file and line range to read and states what must not change, rather than deferring a decision.

**Type consistency:** `requireTTY()`, `PromptError`, `__testing.setStdio`/`resetStdio` and `fakeStdio` are all used with the names and signatures they have in the existing source and test files. No new types are introduced.
