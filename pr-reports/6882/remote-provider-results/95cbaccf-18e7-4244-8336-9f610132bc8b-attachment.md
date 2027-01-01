# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: nav-permission-shield.spec.ts >> the Organizations nav item >> stays visible for a provider admin holding ONLY View All Organizations
- Location: e2e/nav-permission-shield.spec.ts:418:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByTestId('nav-item-security')
Expected: visible
Timeout: 10000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" getByTestId('nav-item-security') with timeout 10000ms
  - waiting for getByTestId('nav-item-security')

```

```yaml
- menu:
  - menuitem "Dashboard":
    - listitem: Dashboard
  - separator
  - menuitem "Identity":
    - listitem:
      - img
      - text: Identity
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
  1   | /**
  2   |  * Declarative navigation authorization E2E spec.
  3   |  *
  4   |  * Covers the Sistent `permissionKey` path wired up in
  5   |  *   components/app/AppShell.tsx        → mounts `PermissionProvider`
  6   |  *   components/general/navbar/nav-menu → `NavigationNavbar` + `permissionKey`
  7   |  *
  8   |  * With a `permissionKey` present, `NavigationNavbar` stops using the legacy
  9   |  * `permission` boolean and defers to `useHasPermission(key)` from the provider,
  10  |  * which meshery-cloud backs with `canKey` (CASL). A denied item is disabled and
  11  |  * wrapped in `PermissionShield`; the shield tooltip names the missing key and
  12  |  * reports who the viewer is.
  13  |  *
  14  |  * The role rows in that tooltip are the reason this spec asserts on
  15  |  * `organizationsWithRoles`: `userContext.roleNames` must be the roles the user
  16  |  * is ASSIGNED, never the organization's role CATALOG
  17  |  * (`GET /orgs/:orgId/roles`). The fixtures below deliberately make the two
  18  |  * differ so a regression to the catalog is visible.
  19  |  */
  20  | 
  21  | import { expect, test } from "@playwright/test";
  22  | import {
  23  |   createAuthenticatedShellHandlers,
  24  |   createDashboardHandlers,
  25  |   createFallbackHandlers,
  26  |   createPermissionKeysHandler,
  27  |   createSharedShellHandlers,
  28  |   mockApi
  29  | } from "./helpers/network";
  30  | import { testServer } from "./helpers/test-server";
  31  | 
  32  | const ORG_ID = "org-1";
  33  | 
  34  | const organization = {
  35  |   id: ORG_ID,
  36  |   name: "Test Organization",
  37  |   domain: testServer.host
  38  | };
  39  | 
  40  | // The user holds exactly one role in org-1.
  41  | const authenticatedUser = {
  42  |   id: "user-1",
  43  |   firstName: "Ada",
  44  |   lastName: "Lovelace",
  45  |   email: "ada@example.com",
  46  |   preferences: {
  47  |     selectedOrg: ORG_ID,
  48  |     // Suppress the first-run "Where do you want to start?" welcome modal, which
  49  |     // otherwise overlays the shell and swallows clicks on the nav toggle.
  50  |     remoteProviderPreferences: { showWelcomeModal: false }
  51  |   },
  52  |   organizations: {
  53  |     organizationsWithRoles: [
  54  |       { id: ORG_ID, name: organization.name, roleNames: ["viewer"] },
  55  |       // A membership in some OTHER org must not leak into the active org's
  56  |       // context.
  57  |       { id: "org-2", name: "Other Organization", roleNames: ["org admin"] }
  58  |     ],
  59  |     totalCount: 2
  60  |   }
  61  | };
  62  | 
  63  | // The org's role CATALOG. Strictly larger than what the user is assigned —
  64  | // if any of these extra names reaches the shield tooltip, the provider is
  65  | // sourcing the wrong list.
  66  | const orgRoleCatalog = [
  67  |   { roleName: "viewer" },
  68  |   { roleName: "org admin" },
  69  |   { roleName: "billing manager" },
  70  |   // `roleName` is optional on the generated type; a malformed row must not
  71  |   // surface as "undefined" in the tooltip.
  72  |   {}
  73  | ];
  74  | 
  75  | const shellHandlers = (granted: Parameters<typeof createPermissionKeysHandler>[0]) => [
  76  |   ...createSharedShellHandlers({
  77  |     user: authenticatedUser,
  78  |     organizations: [organization]
  79  |   }),
  80  |   ...createPermissionKeysHandler(granted, { orgId: ORG_ID }),
  81  |   ...createAuthenticatedShellHandlers({
  82  |     orgId: ORG_ID,
  83  |     roles: orgRoleCatalog,
  84  |     skipKeys: true
  85  |   }),
  86  |   ...createDashboardHandlers({ orgId: ORG_ID }),
  87  |   ...createFallbackHandlers()
  88  | ];
  89  | 
  90  | /** Opens the profile nav menu. */
  91  | const openNavMenu = async (page: import("@playwright/test").Page) => {
  92  |   await page.getByTestId("nav-menu-toggle").click();
> 93  |   await expect(page.getByTestId("nav-item-security")).toBeVisible();
      |                                                       ^ Error: expect(locator).toBeVisible() failed
  94  | };
  95  | 
  96  | /** Opens the profile nav menu and expands the "Security" section. */
  97  | const openSecuritySection = async (page: import("@playwright/test").Page) => {
  98  |   await openNavMenu(page);
  99  |   await page.getByTestId("nav-toggle-security").click();
  100 |   await expect(page.getByTestId("nav-subitem-tokens")).toBeVisible();
  101 | };
  102 | 
  103 | /** Opens the profile nav menu and expands the "Identity" section. */
  104 | const openIdentitySection = async (page: import("@playwright/test").Page) => {
  105 |   await openNavMenu(page);
  106 |   await page.getByTestId("nav-toggle-identity").click();
  107 |   await expect(page.getByTestId("nav-subitem-organizations")).toBeVisible();
  108 | };
  109 | 
  110 | /**
  111 |  * The shield toggle for a nav item.
  112 |  *
  113 |  * PermissionShield renders `<wrapper><dimmed>{item}</dimmed><shield/></wrapper>`,
  114 |  * so from the item itself the toggle is the wrapper's next sibling. It exists
  115 |  * ONLY when the item's `permissionKey` is denied.
  116 |  */
  117 | const shieldToggleFor = (page: import("@playwright/test").Page, testId: string) =>
  118 |   page.getByTestId(testId).locator("xpath=../following-sibling::*[1]");
  119 | 
  120 | /**
  121 |  * EXPECTED TO FAIL - a standing contract contradiction inside the repo, not a
  122 |  * regression from any branch that inherits it.
  123 |  *
  124 |  * Everything above describes the shield-and-disable behaviour nav gating had
  125 |  * until https://github.com/layer5io/meshery-cloud/pull/5931 gave every gated
  126 |  * nav item and `withSectionPermissions` `permissionAction: 'hide'`. A denied
  127 |  * entry now renders NOTHING, so there is no `aria-disabled` to read, no shield
  128 |  * sibling to click and no tooltip to name the missing key. Ten of the eleven
  129 |  * cases below therefore cannot pass - only "granted key leaves the nav item
  130 |  * enabled and un-shielded" describes an item that still renders.
  131 |  *
  132 |  * Which contract wins is an open PRODUCT decision, owned by
  133 |  * https://github.com/layer5io/meshery-cloud/issues/5976 (a denied user is no
  134 |  * longer told which permission they need) with
  135 |  * https://github.com/layer5io/meshery-cloud/pull/5978 - an outside
  136 |  * contribution - as one proposed resolution. This branch does not settle it and
  137 |  * deliberately ships no second rewrite of this spec.
  138 |  *
  139 |  * What it does do is stop the disagreement being reported as anonymous suite
  140 |  * noise. `test.fail()` rather than `test.skip()`, per the rule this branch
  141 |  * exists to enforce: a skip is indistinguishable from a pass, whereas a pin
  142 |  * still RUNS each case, still reports it, and turns the suite RED the moment
  143 |  * the assertion starts holding again - which is exactly what restoring the
  144 |  * shield would do. Whoever settles #5976 is forced to deal with this file
  145 |  * rather than leaving it to rot behind a green tick.
  146 |  *
  147 |  * Each `test.fail()` sits INSIDE its own body on purpose: in the describe scope
  148 |  * it is a modifier on the whole suite, and it would mark the one genuinely
  149 |  * passing case as an expected failure too.
  150 |  */
  151 | 
  152 | /**
  153 |  * Playwright only treats a `test.fail()` case as an expected failure when it
  154 |  * ends in `failed`; one that ends in `timedOut` is still reported as a real
  155 |  * failure (measured). `.click()` carries no action timeout in
  156 |  * playwright.config.ts, so clicking a shield that `hide` never rendered would
  157 |  * consume the whole 60s test timeout and stay red under the pin. Cap it so the
  158 |  * case fails deterministically instead - generous against a restored shield,
  159 |  * which renders synchronously with the nav item it wraps.
  160 |  */
  161 | const SHIELD_TOGGLE_CLICK_TIMEOUT_MS = 10_000;
  162 | 
  163 | test.describe("navigation permissionKey authorization", () => {
  164 |   test("granted key leaves the nav item enabled and un-shielded", async ({ page }) => {
  165 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  166 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  167 | 
  168 |     await openSecuritySection(page);
  169 | 
  170 |     const tokens = page.getByTestId("nav-subitem-tokens");
  171 |     await expect(tokens).not.toHaveAttribute("aria-disabled", "true");
  172 |     // PermissionShield wraps the item only when the key is denied.
  173 |     await expect(shieldToggleFor(page, "nav-subitem-tokens")).toHaveCount(0);
  174 |   });
  175 | 
  176 |   test("denied key disables the nav item and shields it", async ({ page }) => {
  177 |     // Pinned as an expected failure: this case asserts the pre-#5931
  178 |     // shield contract. See the block above `shieldToggleFor` - do not
  179 |     // convert it to a skip.
  180 |     test.fail();
  181 |     await mockApi(page, shellHandlers(["VIEW_TOKENS"]));
  182 |     await page.goto("/dashboard", { waitUntil: "domcontentloaded" });
  183 | 
  184 |     await openSecuritySection(page);
  185 | 
  186 |     // VIEW_KEYS was not granted.
  187 |     await expect(page.getByTestId("nav-subitem-keys")).toHaveAttribute(
  188 |       "aria-disabled",
  189 |       "true"
  190 |     );
  191 |   });
  192 | 
  193 |   test("shield tooltip names the missing key and the viewer's ASSIGNED roles", async ({
```