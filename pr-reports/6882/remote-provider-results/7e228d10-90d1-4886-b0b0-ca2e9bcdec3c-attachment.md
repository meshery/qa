# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: nav-permission-shield.spec.ts >> navigation section authorization >> a section whose own header destination is public stays live and expandable
- Location: e2e/nav-permission-shield.spec.ts:328:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByTestId('nav-subitem-designs')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByTestId('nav-subitem-designs') with timeout 10000ms
  - waiting for getByTestId('nav-subitem-designs')

```

```yaml
- menu:
  - menuitem "Dashboard":
    - listitem: Dashboard
  - menuitem "Security":
    - listitem:
      - img
      - text: Security
  - separator
  - menuitem "Catalog":
    - listitem:
      - img
      - text: Catalog
  - separator
  - menuitem "Academy":
    - listitem:
      - img
      - text: Academy
  - menuitem "Support":
    - listitem:
      - img
      - text: Support
  - separator
  - menuitem "Logout":
    - listitem:
      - img
      - text: Logout
```

# Test source

```ts
  251 | 
  252 |     await shieldToggleFor(page, "nav-subitem-keys").click({
  253 |       timeout: SHIELD_TOGGLE_CLICK_TIMEOUT_MS
  254 |     });
  255 | 
  256 |     const tooltip = page.getByRole("tooltip");
  257 |     await expect(tooltip).toContainText("None");
  258 |     await expect(tooltip).not.toContainText("billing manager");
  259 |   });
  260 | });
  261 | 
  262 | /**
  263 |  * Section headers are gated on `{ anyOf: [...every child key...] }`, derived
  264 |  * from their own `subItems`. Before that they were hardcoded `permission: true`,
  265 |  * so a section the user could not reach a single page of still expanded and
  266 |  * navigated, landing them on a not-authorized page.
  267 |  *
  268 |  * The user below holds only VIEW_TOKENS, so "Security" is reachable through one
  269 |  * child and "Identity" through none — the two sides of the contract in one
  270 |  * fixture.
  271 |  */
  272 | test.describe("navigation section authorization", () => {
  273 |   test("a section with a reachable child stays live and un-shielded", async ({
  274 |     page
  275 |   }) => {
  276 |     // Pinned as an expected failure: this case asserts the pre-#5931
  277 |     // shield contract. See the block above `shieldToggleFor` - do not
  278 |     // convert it to a skip.
  279 |     test.fail();
  280 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  281 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  282 | 
  283 |     await openNavMenu(page);
  284 | 
  285 |     const security = page.getByTestId("nav-item-security");
  286 |     await expect(security).not.toHaveAttribute("aria-disabled", "true");
  287 |     await expect(shieldToggleFor(page, "nav-item-security")).toHaveCount(0);
  288 | 
  289 |     // Still expands, and its denied children are still individually shielded.
  290 |     await page.getByTestId("nav-toggle-security").click();
  291 |     await expect(page.getByTestId("nav-subitem-tokens")).toBeVisible();
  292 |     await expect(page.getByTestId("nav-subitem-keys")).toHaveAttribute(
  293 |       "aria-disabled",
  294 |       "true"
  295 |     );
  296 |   });
  297 | 
  298 |   test("a section whose every child is denied is shielded, and cannot expand or activate", async ({
  299 |     page
  300 |   }) => {
  301 |     // Pinned as an expected failure: this case asserts the pre-#5931
  302 |     // shield contract. See the block above `shieldToggleFor` - do not
  303 |     // convert it to a skip.
  304 |     test.fail();
  305 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  306 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  307 | 
  308 |     await openNavMenu(page);
  309 | 
  310 |     const identity = page.getByTestId("nav-item-identity");
  311 |     await expect(identity).toBeVisible();
  312 |     await expect(identity).toHaveAttribute("aria-disabled", "true");
  313 |     // The shield is the whole point of defect 2's sibling: a disabled control
  314 |     // that says nothing is what the user was left with.
  315 |     await expect(shieldToggleFor(page, "nav-item-identity")).toHaveCount(1);
  316 | 
  317 |     // Disabled STYLING is not the contract — inertness is. Both clicks are
  318 |     // forced so the assertion cannot pass merely because the control was
  319 |     // unhittable.
  320 |     await page.getByTestId("nav-toggle-identity").click({ force: true });
  321 |     await expect(page.getByTestId("nav-subitem-users")).toHaveCount(0);
  322 | 
  323 |     await identity.click({ force: true });
  324 |     await expect(page.getByTestId("nav-subitem-users")).toHaveCount(0);
  325 |     await expect(page).toHaveURL(/\/dashboard/);
  326 |   });
  327 | 
  328 |   test("a section whose own header destination is public stays live and expandable", async ({
  329 |     page
  330 |   }) => {
  331 |     // Pinned as an expected failure: this case asserts the pre-#5931
  332 |     // shield contract. See the block above `shieldToggleFor` - do not
  333 |     // convert it to a skip.
  334 |     test.fail();
  335 |     // Catalog's header opens /catalog, which renders for everyone. The user
  336 |     // below holds none of the three catalog keys, so deriving the header from
  337 |     // its children alone would shield a page they can still open — a narrowing
  338 |     // of navigation, which is worse than the bug being fixed.
  339 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  340 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  341 | 
  342 |     await openNavMenu(page);
  343 | 
  344 |     const catalog = page.getByTestId("nav-item-catalog");
  345 |     await expect(catalog).toBeVisible();
  346 |     await expect(catalog).not.toHaveAttribute("aria-disabled", "true");
  347 |     await expect(shieldToggleFor(page, "nav-item-catalog")).toHaveCount(0);
  348 | 
  349 |     // Expands for real, and its denied children are still shielded one by one.
  350 |     await page.getByTestId("nav-toggle-catalog").click();
> 351 |     await expect(page.getByTestId("nav-subitem-designs")).toBeVisible();
      |                                                           ^ Error: expect(locator).toBeVisible() failed
  352 |     await expect(page.getByTestId("nav-subitem-designs")).toHaveAttribute(
  353 |       "aria-disabled",
  354 |       "true"
  355 |     );
  356 |   });
  357 | 
  358 |   test("the shield names every key the section is unreachable through", async ({
  359 |     page
  360 |   }) => {
  361 |     // Pinned as an expected failure: this case asserts the pre-#5931
  362 |     // shield contract. See the block above `shieldToggleFor` - do not
  363 |     // convert it to a skip.
  364 |     test.fail();
  365 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  366 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  367 | 
  368 |     await openNavMenu(page);
  369 |     await shieldToggleFor(page, "nav-item-identity").click({
  370 |       timeout: SHIELD_TOGGLE_CLICK_TIMEOUT_MS
  371 |     });
  372 | 
  373 |     const tooltip = page.getByRole("tooltip");
  374 |     await expect(tooltip).toContainText("Authorization Required");
  375 |     // A key set lists every unmet key, not just the first — the section is
  376 |     // gated on the union of its children's keys.
  377 |     await expect(tooltip).toContainText("View All Users");
  378 |     await expect(tooltip).toContainText("View All Organizations");
  379 |     await expect(tooltip).toContainText("View Org");
  380 |   });
  381 | });
  382 | 
  383 | /**
  384 |  * "Organizations" is reachable through EITHER of two keys. It used to carry no
  385 |  * `permissionKey` at all — the single-key prop could not express the OR without
  386 |  * narrowing — so it rendered as disabled with no explanation. Each key is
  387 |  * exercised on its own here, because a narrowing regression only shows up for
  388 |  * the holder of the key that got dropped.
  389 |  */
  390 | test.describe("the Organizations nav item", () => {
  391 |   test("is shielded, not silently disabled, when neither key is held", async ({
  392 |     page
  393 |   }) => {
  394 |     // Pinned as an expected failure: this case asserts the pre-#5931
  395 |     // shield contract. See the block above `shieldToggleFor` - do not
  396 |     // convert it to a skip.
  397 |     test.fail();
  398 |     await mockApi(page, shellHandlers(["VIEW_ALL_USERS"]));
  399 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  400 | 
  401 |     await openIdentitySection(page);
  402 | 
  403 |     await expect(page.getByTestId("nav-subitem-organizations")).toHaveAttribute(
  404 |       "aria-disabled",
  405 |       "true"
  406 |     );
  407 | 
  408 |     await shieldToggleFor(page, "nav-subitem-organizations").click({
  409 |       timeout: SHIELD_TOGGLE_CLICK_TIMEOUT_MS
  410 |     });
  411 | 
  412 |     const tooltip = page.getByRole("tooltip");
  413 |     await expect(tooltip).toContainText("Authorization Required");
  414 |     await expect(tooltip).toContainText("View All Organizations");
  415 |     await expect(tooltip).toContainText("View Org");
  416 |   });
  417 | 
  418 |   test("stays visible for a provider admin holding ONLY View All Organizations", async ({
  419 |     page
  420 |   }) => {
  421 |     // Pinned as an expected failure: this case asserts the pre-#5931
  422 |     // shield contract. See the block above `shieldToggleFor` - do not
  423 |     // convert it to a skip.
  424 |     test.fail();
  425 |     await mockApi(page, shellHandlers(["VIEW_ALL_ORGANIZATIONS"]));
  426 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  427 | 
  428 |     await openIdentitySection(page);
  429 | 
  430 |     const organizations = page.getByTestId("nav-subitem-organizations");
  431 |     await expect(organizations).not.toHaveAttribute("aria-disabled", "true");
  432 |     await expect(shieldToggleFor(page, "nav-subitem-organizations")).toHaveCount(0);
  433 |   });
  434 | 
  435 |   test("stays visible for an org member holding ONLY View Org", async ({ page }) => {
  436 |     // Pinned as an expected failure: this case asserts the pre-#5931
  437 |     // shield contract. See the block above `shieldToggleFor` - do not
  438 |     // convert it to a skip.
  439 |     test.fail();
  440 |     await mockApi(page, shellHandlers(["VIEW_ORGANIZATIONS"]));
  441 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  442 | 
  443 |     await openIdentitySection(page);
  444 | 
  445 |     const organizations = page.getByTestId("nav-subitem-organizations");
  446 |     await expect(organizations).not.toHaveAttribute("aria-disabled", "true");
  447 |     await expect(shieldToggleFor(page, "nav-subitem-organizations")).toHaveCount(0);
  448 |   });
  449 | });
  450 | 
```