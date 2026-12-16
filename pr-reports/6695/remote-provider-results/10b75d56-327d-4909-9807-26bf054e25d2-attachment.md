# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: branded-tenant-no-provider-brand.spec.ts >> branded tenant host: no provider brand on any reachable page >> /identity/organizations names nothing of the provider
- Location: e2e/branded-tenant-no-provider-brand.spec.ts:138:9

# Error details

```
Error: provider brand on /identity/organizations for a branded tenant

expect(received).toEqual(expected) // deep equality

- Expected  - 1
+ Received  + 3

- Array []
+ Array [
+   "link: https://docs.meshery.io/reference/references/permissions/",
+ ]
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - banner [ref=e4]:
      - generic [ref=e7]:
        - link [ref=e9] [cursor=pointer]:
          - /url: /account/profile
          - paragraph [ref=e10]: Blowhorn
        - generic [ref=e13]:
          - combobox [ref=e14] [cursor=pointer]:
            - generic [ref=e41]: Blowhorn
          - textbox [aria-hidden]: org-blowhorn
          - group [aria-hidden]
        - generic [ref=e44]:
          - button [ref=e45] [cursor=pointer]
          - generic "Profile" [ref=e48] [cursor=pointer]
    - generic [ref=e52]:
      - heading "Organizations" [level=1] [ref=e53]
      - tablist "scrollable auto tabs example" [ref=e56]:
        - tab "Overview" [ref=e57] [cursor=pointer]
        - tab "Users" [disabled] [ref=e61]
        - tab "Teams" [disabled] [ref=e65]
        - tab "Roles" [disabled] [ref=e70]
        - tab "Organizations" [disabled] [selected] [ref=e74]
        - tab "Invitations" [disabled] [ref=e82]
        - tab "Requests" [disabled] [ref=e87]
    - main [ref=e96]:
      - heading "Oops! It seems like you don't have the necessary permissions to view this page." [level=4] [ref=e98]
      - generic [ref=e100]:
        - generic [ref=e101]:
          - heading "YOUR ACCESS" [level=5] [ref=e102]
          - generic [ref=e103]:
            - paragraph [ref=e104]: Authorization Required
            - paragraph [ref=e105]: "Needs any of: View All Organizations, View Org"
            - generic [ref=e107]:
              - button "Copy key ID for View All Organizations" [ref=e108] [cursor=pointer]
              - paragraph [ref=e111]: View All Organizations
            - paragraph [ref=e113]: See all organizations within a Cloud deployment. See all organizations, teams, and users.
            - generic [ref=e114]:
              - button "Copy key ID for View Org" [ref=e115] [cursor=pointer]
              - paragraph [ref=e118]: View Org
            - paragraph [ref=e120]: See only organizations to which you are a member. See all other members within your membership teams.
            - generic [ref=e122]:
              - generic [ref=e123]:
                - generic [ref=e124]: Identity & Access Management
                - generic [ref=e126]: Organizations
              - link [ref=e128] [cursor=pointer]:
                - /url: https://docs.meshery.io/reference/references/permissions/
            - generic [ref=e133]:
              - generic [ref=e134]:
                - paragraph [ref=e139]: User
                - paragraph [ref=e140]: avery@example.com
              - generic [ref=e141]:
                - paragraph [ref=e148]: Org
                - paragraph [ref=e149]: Blowhorn
              - generic [ref=e150]:
                - paragraph [ref=e155]: Role(s)
                - paragraph [ref=e156]: None
            - paragraph [ref=e157]: Seeing this message in error? Contact your Admins to request access.
        - separator [ref=e158]
        - generic [ref=e159]:
          - heading "YOUR OPTIONS" [level=5] [ref=e160]
          - generic [ref=e161]:
            - paragraph [ref=e162]: To view the content of this page, switch to an organization where you have the required access using the ‘Switch Organization’ field below.
            - group [ref=e163]:
              - heading "Switch Organization" [level=6] [ref=e164]
              - paragraph [ref=e166]: You do not have the required permission in any of your organizations.
      - generic [ref=e167]:
        - link "Return to Dashboard" [ref=e168] [cursor=pointer]:
          - /url: /
        - button "Contact Us" [ref=e169] [cursor=pointer]
    - navigation [ref=e170]:
      - heading [level=6] [ref=e172]:
        - text: Active Users
        - paragraph [ref=e173]: (0)
    - generic:
      - button "Feedback" [ref=e176] [cursor=pointer]
      - generic [ref=e178]:
        - generic [ref=e179]:
          - paragraph [ref=e184]: Feedback
          - generic [ref=e191] [cursor=pointer]
        - generic [ref=e196]:
          - generic [ref=e197]:
            - button [ref=e198] [cursor=pointer]:
              - paragraph [ref=e202]: Issue
            - button [ref=e203] [cursor=pointer]:
              - paragraph [ref=e211]: Suggestion
            - button [ref=e212] [cursor=pointer]:
              - paragraph [ref=e219]: Meet Request
          - textbox "I’m having an issue with..." [ref=e221]
        - generic [ref=e223]:
          - generic [ref=e224]:
            - checkbox [ref=e226] [cursor=pointer]
            - paragraph [ref=e229]: We may email you for more information or updates
          - button "Send" [disabled]
  - alert [ref=e230]
```

# Test source

```ts
  74  |   id: "user-1",
  75  |   first_name: "Avery",
  76  |   last_name: "Tenant",
  77  |   email: "avery@example.com",
  78  |   preferences: { selectedOrg: "org-child" }
  79  | };
  80  | 
  81  | // The pages a new tenant user can reach from sign-up on: the dashboard and
  82  | // onboarding, their account and settings, and every error surface.
  83  | const PAGES = [
  84  |   "/dashboard",
  85  |   "/account",
  86  |   "/identity/organizations",
  87  |   "/support",
  88  |   "/error",
  89  |   "/404",
  90  |   "/settings"
  91  | ];
  92  | 
  93  | // Known leaks that live outside this repository, each with its tracking issue.
  94  | // A page listed here is EXPECTED to fail (test.fail): the day the leak is fixed
  95  | // the test starts passing, Playwright reports that as an error, and the entry
  96  | // must be removed. Nothing here is skipped.
  97  | const KNOWN_EXTERNAL_LEAKS: Record<string, string> = {
  98  |   // Sistent's PermissionShield hard-codes the Meshery permissions docs link.
  99  |   "/identity/organizations": "https://github.com/layer5io/sistent/issues/1883",
  100 |   // /dashboard is not served on a white-label host: it lands on
  101 |   // /account/profile, which carries the same PermissionShield link.
  102 |   "/dashboard": "https://github.com/layer5io/sistent/issues/1883"
  103 | };
  104 | 
  105 | async function providerBrandOccurrences(page: Page): Promise<string[]> {
  106 |   return page.evaluate(source => {
  107 |     const pattern = new RegExp(source, "i");
  108 |     const found: string[] = [];
  109 |     const context = (text: string) => {
  110 |       const m = text.match(pattern);
  111 |       if (!m || m.index === undefined) return text.slice(0, 120);
  112 |       return text.slice(Math.max(0, m.index - 50), m.index + 50).replace(/\s+/g, " ");
  113 |     };
  114 |     if (pattern.test(document.title)) found.push(`title: ${document.title}`);
  115 |     const text = document.body?.innerText || "";
  116 |     if (pattern.test(text)) found.push(`text: ...${context(text)}...`);
  117 |     document.querySelectorAll("link[rel~='icon']").forEach(el => {
  118 |       const href = (el as HTMLLinkElement).href;
  119 |       if (pattern.test(href)) found.push(`favicon: ${href}`);
  120 |     });
  121 |     document.querySelectorAll("img").forEach(el => {
  122 |       const img = el as HTMLImageElement;
  123 |       const visible = img.offsetParent !== null;
  124 |       if (visible && (pattern.test(img.currentSrc || img.src) || pattern.test(img.alt))) {
  125 |         found.push(`img: ${img.currentSrc || img.src} alt=${img.alt}`);
  126 |       }
  127 |     });
  128 |     document.querySelectorAll("a[href]").forEach(el => {
  129 |       const a = el as HTMLAnchorElement;
  130 |       if (a.offsetParent !== null && pattern.test(a.href)) found.push(`link: ${a.href}`);
  131 |     });
  132 |     return Array.from(new Set(found));
  133 |   }, PROVIDER_BRAND.source);
  134 | }
  135 | 
  136 | test.describe("branded tenant host: no provider brand on any reachable page", () => {
  137 |   for (const path of PAGES) {
  138 |     test(`${path} names nothing of the provider`, async ({ page }) => {
  139 |       const knownLeak = KNOWN_EXTERNAL_LEAKS[path];
  140 |       test.fail(Boolean(knownLeak), `known external leak: ${knownLeak}`);
  141 |       await page.route(`${tenantBase}/tenant-assets/**`, route =>
  142 |         route.fulfill({
  143 |           status: 200,
  144 |           contentType: "image/svg+xml",
  145 |           body: "<svg xmlns='http://www.w3.org/2000/svg'/>"
  146 |         })
  147 |       );
  148 |       await mockApi(page, [
  149 |         request => {
  150 |           const url = new URL(request.url());
  151 |           if (url.pathname === "/api/identity/orgs/by-domain") {
  152 |             return { status: 200, contentType: "application/json", body: blowhorn };
  153 |           }
  154 |           return undefined;
  155 |         },
  156 |         ...createSharedShellHandlers({ user, organizations: [child, blowhorn] }),
  157 |         ...createAuthenticatedShellHandlers({
  158 |           orgId: "org-child",
  159 |           skipKeys: true,
  160 |           preferences: { theme: blowhornTheme }
  161 |         }),
  162 |         ...createFallbackHandlers()
  163 |       ]);
  164 | 
  165 |       await page.goto(path, { waitUntil: "domcontentloaded" });
  166 |       await page
  167 |         .waitForLoadState("networkidle", { timeout: 10_000 })
  168 |         .catch(() => undefined);
  169 |       // Settle: the provider-host decision and the organization both resolve
  170 |       // after mount.
  171 |       await page.waitForTimeout(1500);
  172 | 
  173 |       const leaks = await providerBrandOccurrences(page);
> 174 |       expect(leaks, `provider brand on ${path} for a branded tenant`).toEqual([]);
      |                                                                       ^ Error: provider brand on /identity/organizations for a branded tenant
  175 |     });
  176 |   }
  177 | });
  178 | 
  179 | // The product's own pages are not a white-label organization's: on its host
  180 | // the dashboard, the root and the catalog route to the organization's page,
  181 | // and the product's content (catalog counts, the product onboarding) never
  182 | // renders on the way. utility/white-label.ts decides; the server makes the
  183 | // same decision for a direct request (HandleHome), which this static export
  184 | // does not run.
  185 | const PRODUCT_ONLY_PAGES = ["/dashboard", "/", "/catalog"];
  186 | const PRODUCT_CONTENT =
  187 |   /catalog designs|visualize your cluster|multi-player|where do you want to start/i;
  188 | 
  189 | test.describe("branded tenant host: product-only pages route to the organization's page", () => {
  190 |   for (const path of PRODUCT_ONLY_PAGES) {
  191 |     test(`${path} lands on /account/profile`, async ({ page }) => {
  192 |       await page.route(`${tenantBase}/tenant-assets/**`, route =>
  193 |         route.fulfill({
  194 |           status: 200,
  195 |           contentType: "image/svg+xml",
  196 |           body: "<svg xmlns='http://www.w3.org/2000/svg'/>"
  197 |         })
  198 |       );
  199 |       await mockApi(page, [
  200 |         request => {
  201 |           const url = new URL(request.url());
  202 |           if (url.pathname === "/api/identity/orgs/by-domain") {
  203 |             return { status: 200, contentType: "application/json", body: blowhorn };
  204 |           }
  205 |           return undefined;
  206 |         },
  207 |         ...createSharedShellHandlers({ user, organizations: [child, blowhorn] }),
  208 |         ...createAuthenticatedShellHandlers({
  209 |           orgId: "org-child",
  210 |           skipKeys: true,
  211 |           preferences: { theme: blowhornTheme }
  212 |         }),
  213 |         ...createFallbackHandlers()
  214 |       ]);
  215 |       const seenProductContent: string[] = [];
  216 |       page.on("framenavigated", async frame => {
  217 |         if (frame !== page.mainFrame()) return;
  218 |         const text = await frame
  219 |           .evaluate(() => document.body?.innerText || "")
  220 |           .catch(() => "");
  221 |         if (PRODUCT_CONTENT.test(text)) seenProductContent.push(frame.url());
  222 |       });
  223 | 
  224 |       await page.goto(path, { waitUntil: "domcontentloaded" });
  225 |       await expect(page).toHaveURL(/\/account\/profile$/, { timeout: 15_000 });
  226 |       await expect(page.getByText(PRODUCT_CONTENT)).toHaveCount(0);
  227 |       expect(seenProductContent).toEqual([]);
  228 |     });
  229 |   }
  230 | });
  231 | 
  232 | // The sign-up journey itself, before there is a session: the pages a new
  233 | // tenant user sees on the tenant host on the way in.
  234 | const AUTH_PAGES = [
  235 |   "/login",
  236 |   "/registration",
  237 |   "/verification",
  238 |   "/recovery",
  239 |   "/registered"
  240 | ];
  241 | 
  242 | test.describe("branded tenant host: no provider brand on the sign-up pages", () => {
  243 |   for (const path of AUTH_PAGES) {
  244 |     test(`${path} names nothing of the provider`, async ({ page }) => {
  245 |       await page.route(`${tenantBase}/tenant-assets/**`, route =>
  246 |         route.fulfill({
  247 |           status: 200,
  248 |           contentType: "image/svg+xml",
  249 |           body: "<svg xmlns='http://www.w3.org/2000/svg'/>"
  250 |         })
  251 |       );
  252 |       await mockApi(page, [
  253 |         request => {
  254 |           const url = new URL(request.url());
  255 |           if (url.pathname === "/api/identity/orgs/by-domain") {
  256 |             return { status: 200, contentType: "application/json", body: blowhorn };
  257 |           }
  258 |           return undefined;
  259 |         },
  260 |         ...createFallbackHandlers()
  261 |       ]);
  262 |       await page.goto(path, { waitUntil: "domcontentloaded" });
  263 |       await page
  264 |         .waitForLoadState("networkidle", { timeout: 10_000 })
  265 |         .catch(() => undefined);
  266 |       await page.waitForTimeout(1500);
  267 |       const leaks = await providerBrandOccurrences(page);
  268 |       expect(leaks, `provider brand on ${path} for a branded tenant`).toEqual([]);
  269 |     });
  270 |   }
  271 | });
  272 | 
  273 | // The detector is not vacuous: the same crawl on a PROVIDER host finds the
  274 | // provider's brand, so a branded-host pass means the brand is really gone.
```