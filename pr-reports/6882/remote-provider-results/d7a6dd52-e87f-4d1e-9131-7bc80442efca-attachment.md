# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: nav-permission-shield.spec.ts >> navigation section authorization >> the shield names every key the section is unreachable through
- Location: e2e/nav-permission-shield.spec.ts:358:7

# Error details

```
TimeoutError: locator.click: Timeout 10000ms exceeded.
Call log:
  - waiting for getByTestId('nav-item-identity').locator('../following-sibling::*[1]')

```

# Page snapshot

```yaml
- generic [ref=e1]:
  - generic [ref=e3]:
    - banner [ref=e4]:
      - generic [ref=e7]:
        - link [ref=e9] [cursor=pointer]:
          - /url: /
          - paragraph [ref=e10]
        - generic [ref=e15]:
          - combobox [ref=e16] [cursor=pointer]:
            - generic [ref=e43]: Test Organization
          - textbox [aria-hidden]: org-1
          - group [aria-hidden]
        - generic [ref=e46] [cursor=pointer]
        - generic [ref=e59]:
          - button [ref=e60] [cursor=pointer]
          - generic [ref=e64] [cursor=pointer]
    - generic [ref=e71]:
      - generic [ref=e75]:
        - generic [ref=e76]: GETTING STARTED
        - generic [ref=e81]:
          - paragraph [ref=e82]: New here? Follow along these guided tasks to help you get the most of your account.
          - paragraph [ref=e83]:
            - generic [ref=e84] [cursor=pointer]
            - generic [ref=e86]: 0%
          - button [ref=e88] [cursor=pointer]: Start
      - generic [ref=e93]:
        - generic [ref=e94]: LEARN BY VIDEO
        - generic [ref=e98]:
          - paragraph [ref=e99]: From Whiteboard to Workload. Give your brain a break from YAML. Watch Layer5 tools in-action.
          - button [ref=e101] [cursor=pointer]: Watch
      - generic [ref=e105]:
        - heading [level=6] [ref=e132]: CLOUD NATIVE PLAYGROUND
        - generic [ref=e133]:
          - paragraph [ref=e134]: Explore visual and collaborative infrastructure as code in the Meshery playground.
          - button [ref=e136] [cursor=pointer]: Request Access
      - generic [ref=e139]:
        - generic [ref=e140]:
          - generic [ref=e141]: CATALOG DESIGNS
          - generic [ref=e153]:
            - heading [level=2] [ref=e154]: "0"
            - paragraph [ref=e155]: Designs
        - link [ref=e157] [cursor=pointer]:
          - /url: /catalog
          - button [ref=e158]: See All
      - generic [ref=e162]:
        - heading [level=6] [ref=e168]: HELP CENTER
        - list [ref=e170]:
          - listitem [ref=e171]:
            - link [ref=e182] [cursor=pointer]:
              - /url: /academy
              - text: Academy
            - superscript [ref=e183]
          - listitem [ref=e186]:
            - link [ref=e197] [cursor=pointer]:
              - /url: https://docs.layer5.io/
              - text: Docs
            - superscript [ref=e198]
          - listitem [ref=e201]:
            - link [ref=e212] [cursor=pointer]:
              - /url: https://docs.layer5.io/videos
              - text: Learn by Video
            - superscript [ref=e213]
          - listitem [ref=e216]:
            - link [ref=e227] [cursor=pointer]:
              - /url: /support
              - text: Support Request
          - listitem [ref=e228]:
            - link [ref=e239] [cursor=pointer]:
              - /url: https://discuss.meshery.io
              - text: Discussion Forum
            - superscript [ref=e240]
          - listitem [ref=e243]:
            - link [ref=e254] [cursor=pointer]:
              - /url: https://slack.layer5.io
              - text: Slack
            - superscript [ref=e255]
          - listitem [ref=e258]:
            - link [ref=e269] [cursor=pointer]:
              - /url: https://calendar.google.com/calendar/appointments/schedules/AcZssZ3pmcApaDP4xd8hvG5fy8ylxuFxD3akIRc5vpWJ60q-HemQi80SFFAVftbiIsq9pgiA2o8yvU56?gv=true
              - text: Meet with Team Member
            - superscript [ref=e270]
      - generic [ref=e276]:
        - generic [ref=e277]: RECOGNITION
        - generic [ref=e281]:
          - paragraph [ref=e282]: Find your latest badges here as they are awarded.
          - generic [ref=e284]:
            - text: Learn more about the
            - link [ref=e285] [cursor=pointer]:
              - /url: https://badges.layer5.io
              - text: recognition program
            - superscript [ref=e286]
            - text: and how you can earn badges.
          - link [ref=e290] [cursor=pointer]:
            - /url: /user/user-1?tab=badges
            - text: See All
    - navigation [ref=e291]:
      - heading [level=6] [ref=e293]:
        - text: Active Users
        - paragraph [ref=e294]: (0)
    - button [ref=e297] [cursor=pointer]: Feedback
    - generic [ref=e299]:
      - generic [ref=e300]:
        - paragraph [ref=e305]: Feedback
        - generic [ref=e312] [cursor=pointer]
      - generic [ref=e317]:
        - generic [ref=e318]:
          - button [ref=e319] [cursor=pointer]:
            - paragraph [ref=e323]: Issue
          - button [ref=e324] [cursor=pointer]:
            - paragraph [ref=e332]: Suggestion
          - button [ref=e333] [cursor=pointer]:
            - paragraph [ref=e340]: Meet Request
        - textbox [ref=e342]:
          - /placeholder: I’m having an issue with...
      - generic [ref=e344]:
        - generic [ref=e345]:
          - checkbox [ref=e347] [cursor=pointer]
          - paragraph [ref=e350]: We may email you for more information or updates
        - button [disabled]: Send
  - alert [ref=e351]
  - menu [ref=e354]:
    - menuitem "Dashboard" [ref=e355] [cursor=pointer]:
      - listitem [ref=e356]:
        - generic [ref=e364]: Dashboard
    - menuitem "Security" [ref=e366] [cursor=pointer]:
      - listitem [ref=e367]:
        - generic [ref=e375]: Security
    - separator [ref=e381]
    - menuitem "Catalog" [ref=e382] [cursor=pointer]:
      - listitem [ref=e383]:
        - generic [ref=e390]: Catalog
    - separator [ref=e396]
    - menuitem "Academy" [ref=e397] [cursor=pointer]:
      - listitem [ref=e398]:
        - generic [ref=e404]: Academy
    - menuitem "Support" [ref=e410] [cursor=pointer]:
      - listitem [ref=e411]:
        - generic [ref=e428]: Support
    - separator [ref=e434]
    - menuitem "Logout" [ref=e435] [cursor=pointer]:
      - listitem [ref=e436]:
        - generic [ref=e441]: Logout
```

# Test source

```ts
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
  351 |     await expect(page.getByTestId("nav-subitem-designs")).toBeVisible();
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
> 369 |     await shieldToggleFor(page, "nav-item-identity").click({
      |                                                      ^ TimeoutError: locator.click: Timeout 10000ms exceeded.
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