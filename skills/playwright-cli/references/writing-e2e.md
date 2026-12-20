# Writing End-to-End Tests

How to write a Playwright test that fails only when the app is broken. Running and debugging one: [playwright-tests.md](playwright-tests.md). What earns any test its place (asserts what a person sees, red before it is kept): `writing-typescript` → `references/testing.md` § What a test is for.

## Locate by role, then label, then text

```typescript
// bad: breaks on a restyle, says nothing about what the person sees
await page.locator('div.toolbar > button:nth-child(3)').click();

// good: what a screen reader announces, so the test also checks the control is accessible
await page.getByRole('button', { name: 'Save' }).click();
await page.getByLabel('Email').fill('user@example.com');
```

`getByRole` first, `getByLabel` for a form field, `getByText` for prose. A test id (`getByTestId`) only where the element has no accessible name, such as a canvas.

## Wait for a condition, never for a time

```typescript
// bad: too short on a loaded machine, too long everywhere else
await page.waitForTimeout(500);
expect(await page.getByRole('row').count()).toBe(20);

// good: web-first assertions retry until the condition holds or the timeout ends
await expect(page.getByRole('row')).toHaveCount(20);
await expect.poll(() => readSavedCount(page)).toBe(3);
```

- A value only code can read: `expect.poll`.
- A TTL, debounce or expiry: `page.clock.install()` before the page loads, then `page.clock.runFor('05:00')`; never wait out the real duration.
- Proving that something does *not* happen: wait for the event that would have caused it, then assert, rather than sleeping and checking.

## Surfaces filled asynchronously publish readiness

A canvas, a tiled map, a chart or a media frame fills after the DOM settles, so no DOM assertion says it is drawn. The app sets an attribute of its own when the surface has what it needs (the names below are examples), and the test waits for it before any screenshot or pixel read.

```typescript
const map = page.getByTestId('atlas');
await expect(map).toHaveAttribute('data-ready', 'true');
await expect(map).toHaveAttribute('data-tiles-pending', '0');
expect(await drawnPixels(map), 'pixels drawn once every tile landed').toBeGreaterThan(1000); // drawnPixels: the project's own helper
```

A pixel or numeric assertion carries a message naming what was measured; a bare count fails with only two numbers.

## Each test owns its data

Seed what a test reads in the test (or a fixture scoped to it), under a name no other test uses: a user or project id with a random suffix. Tests then run in parallel (`fullyParallel: true`) and in any order. A test that passes alone and fails in the suite shares state with another.

## Check the outcome at two points

A journey is proved by what it changed, seen from somewhere other than where it was done: after saving a label, reload and see it; after sending items to a project, open the project and count them. One check at the point of action proves only that the page said so.

## A flake is a bug

A test that passes only on a retry has a defect, its own or the app's: reproduce it with `--repeat-each=50` on that one test, find the missing condition, and fix it, or report it with its rate. Never raise a timeout or add a retry to make it pass.

CI keeps a retry for its trace and fails the run on a flaky test:

```typescript
// playwright.config.ts
export default defineConfig({
	retries: process.env.CI ? 1 : 0,
	failOnFlakyTests: !!process.env.CI,
	use: { trace: 'on-first-retry' },
});
```

## Run one spec by name

While writing, run only the test at hand; the whole suite is the gate's.

```bash
PLAYWRIGHT_HTML_OPEN=never npx playwright test e2e/projects.spec.ts -g "a saved label survives a reload"
```

Checked against Playwright 1.66's types and CLI (`failOnFlakyTests`, `--fail-on-flaky-tests`, `--repeat-each`, `page.clock`).
