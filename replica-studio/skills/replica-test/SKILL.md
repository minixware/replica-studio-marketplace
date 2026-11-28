---
name: replica-test
description: >-
  Clicks through every flow of an app clone and tests it for bugs: a test plan
  generated from the recon flows with happy paths and edge cases, Playwright
  end-to-end tests where possible, a browser click-through where not, and bug
  reports in a fixed format with severity, steps and evidence. Use when the
  user says "test my clone", "find bugs", "QA this", "click through
  everything", "write e2e tests", "does it work", or after replica-build or
  replica-backend. 中文触发：测一遍我的复刻版、找 bug、QA 走查、点击每个流程、写端到端测试、它能用吗。
---

# replica-test

本技能来自 replica-studio 插件，为纯分析/写作流程，无需外部脚本。
工作根目录：当前会话的工作区。文中 `replica/recon.md`、`replica/screens/` 等
均相对该目录，等价于 `$PWD/replica/...`。跨技能调用按技能名，不用斜杠命令。

Reads the flows in `replica/recon.md`. Writes `replica/test-plan.md`,
`replica/bugs.md`, and end-to-end tests in the project (`e2e/`). Templates in
this folder: `test-plan.md`, `bug-report.md`, `e2e.example.spec.ts`.

## The rule

**Test your clone, not the original.** Never load test, fuzz, script or
hammer the original app's servers. Using the original by hand, as a normal
user, to see how it behaves is fine.

## Step 1: the plan

For every flow F01, F02... in the recon map, write:

- **Happy path**: the steps, and what the user should see at the end.
- **Edge cases** that apply. Go down this list for every flow:
  empty input, very long input, emoji and accents, two tabs at once,
  double click on submit, back button mid-flow, refresh mid-flow, slow
  network, offline, expired session, second user's data (must be invisible),
  time zones and daylight saving, mobile width, keyboard only, screen reader
  labels.
- **Negative cases**: wrong password, card declined (Stripe test card
  `4000 0000 0000 0002`), permission denied, deleted record.

Number every case: F01-H1, F01-E3, F01-N2.

## Step 2: automate what you can

Playwright, one spec per flow, against the local dev server with seed data.
Use roles and labels for selectors (`getByRole('button', { name: 'Book' })`),
never CSS classes. See `e2e.example.spec.ts`.

```bash
npm i -D @playwright/test && npx playwright install chromium
npx playwright test
```

Add to every spec: fail on console errors, fail on any 5xx response, and an
axe accessibility scan (`@axe-core/playwright`) on each screen.

## Step 3: click through the rest

What cannot be automated (emails arriving, OAuth with real providers,
payments end to end, visual glitches) gets a manual pass. If a browser tool is
available, drive the local clone with it and screenshot each step. Otherwise
give the user the checklist and wait for answers.

## Step 4: report bugs

Every bug goes in `replica/bugs.md` in the `bug-report.md` format: an ID, a
severity, exact steps, expected, actual, evidence. Severity:

| | means |
| --- | --- |
| S1 | data loss, security hole, payments wrong, core flow blocked |
| S2 | a feature broken, no workaround |
| S3 | broken with a workaround, or visibly wrong |
| S4 | cosmetic |

Only report what you reproduced. "Might be an issue" goes in a separate
"to check" list.

## Step 5: fix loop

Fix S1 and S2 first. For every fix: write the failing test first, fix, watch
it pass, keep the test. Re-run the whole suite after each batch. Update
`bugs.md` with the commit that fixed each one.

## Output

`test-plan.md`, the specs, `bugs.md`, and a summary: cases run, passed,
failed, bugs by severity, fixed so far. Ship nothing with an open S1. Next:
`技能 replica-diff`.

## 附：随技能附带的模板

下列模板已随插件分发，直接复制到工作区的对应路径即可；无需查找插件安装目录。


目标路径 `replica/test-plan.md`：

```markdown
# Test plan: {{your app}}

Build: {{commit}}  Date: {{YYYY-MM-DD}}  Env: local, seed data

| case | flow | type | steps | expected | auto | result |
| --- | --- | --- | --- | --- | --- | --- |
| F01-H1 | guest books a meeting | happy | open /u/demo/30min, pick tomorrow 10:00, fill form, submit | confirmation screen, booking on host dashboard, email to both | e2e | |
| F01-E1 | | edge: slot taken while filling form | | clear message, pick another slot, no double booking | e2e | |
| F01-E2 | | edge: guest in another time zone | | times shown in guest zone, stored in UTC | e2e | |
| F01-N1 | | negative: card declined | | error shown, no booking created | manual | |
```


目标路径 `replica/bugs.md`：

```markdown
### BUG-{{001}}: {{short title, what is wrong}}

- Severity: {{S1 | S2 | S3 | S4}}
- Flow / case: {{F01 / F01-E1}}
- Screen: {{S08}}
- Build: {{commit}}  Browser / device: {{Chrome 140, 1440px}}

Steps
1. {{exact step}}
2. {{exact step}}

Expected: {{what should happen}}
Actual: {{what happened}}
Evidence: {{replica/bugs/BUG-001.png, console error text, failing test name}}
Suspected cause: {{optional}}
Status: {{open | fixed in abc1234 | won't fix: reason}}
```


目标路径 `replica/e2e/example.spec.ts`：

```typescript
// Example Playwright spec for one flow. Copy to e2e/f01-book.spec.ts and adapt.
// Selectors use roles and labels, so they survive restyling and the rebrand.
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test.describe('F01 guest books a meeting', () => {
  test.beforeEach(async ({ page }) => {
    page.on('console', (msg) => {
      if (msg.type() === 'error') throw new Error(`console error: ${msg.text()}`);
    });
    page.on('response', (res) => {
      if (res.status() >= 500) throw new Error(`${res.status()} on ${res.url()}`);
    });
  });

  test('F01-H1 happy path', async ({ page }) => {
    await page.goto('/u/demo/30min');
    await page.getByRole('button', { name: /next available day/i }).click();
    await page.getByRole('button', { name: /10:00/ }).click();
    await page.getByLabel('Name').fill('Test Guest');
    await page.getByLabel('Email').fill('guest@example.test');
    await page.getByRole('button', { name: /confirm/i }).click();
    await expect(page.getByRole('heading', { name: /you are booked/i })).toBeVisible();

    const a11y = await new AxeBuilder({ page }).analyze();
    expect(a11y.violations).toEqual([]);
  });

  test('F01-E1 double submit creates one booking', async ({ page }) => {
    await page.goto('/u/demo/30min');
    await page.getByRole('button', { name: /next available day/i }).click();
    await page.getByRole('button', { name: /11:00/ }).click();
    await page.getByLabel('Name').fill('Twice');
    await page.getByLabel('Email').fill('twice@example.test');
    const confirm = page.getByRole('button', { name: /confirm/i });
    await Promise.all([confirm.click(), confirm.click()]);
    await expect(page.getByRole('heading', { name: /you are booked/i })).toBeVisible();
    // Then assert through your API or DB helper that exactly one booking exists.
  });
});
```
