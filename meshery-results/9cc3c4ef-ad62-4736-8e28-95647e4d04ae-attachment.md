# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: userpreference.spec.ts >> User Preferences Page Tests >> Toggle "Send Anonymous Performance Results"
- Location: tests/e2e/userpreference.spec.ts:67:9

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: page.waitForResponse: Test timeout of 60000ms exceeded.
```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - navigation [ref=e4]:
      - generic [ref=e6]:
        - generic [ref=e8] [cursor=pointer]:
          - img [ref=e9]
          - img [ref=e10]
        - list [ref=e11]:
          - link "Dashboard" [ref=e13] [cursor=pointer]:
            - /url: /
            - generic [ref=e14]:
              - img [ref=e16]
              - generic [ref=e21]: Dashboard
          - generic [ref=e22]:
            - link "Lifecycle Expand" [ref=e23] [cursor=pointer]:
              - /url: /management/connections
              - generic [ref=e24]:
                - img [ref=e26]
                - generic [ref=e29]: Lifecycle
              - button "Expand" [ref=e30]
            - generic [ref=e32] [cursor=pointer]: Connections
            - generic [ref=e34] [cursor=pointer]: Credentials
            - generic [ref=e36] [cursor=pointer]: Environments
            - generic [ref=e38] [cursor=pointer]: Workspaces
            - generic [ref=e40] [cursor=pointer]: Adapters
          - generic [ref=e41]:
            - link "Configuration Expand" [ref=e42] [cursor=pointer]:
              - /url: /configuration/designs
              - generic [ref=e43]:
                - img [ref=e45]
                - generic [ref=e50]: Configuration
              - button "Expand" [ref=e51]
            - generic [ref=e53] [cursor=pointer]: Catalog
            - generic [ref=e55] [cursor=pointer]: Designs
          - generic [ref=e56]:
            - link "Telemetry Expand" [ref=e57] [cursor=pointer]:
              - /url: /telemetry
              - generic [ref=e58]:
                - img [ref=e60]
                - generic [ref=e64]: Telemetry
              - button "Expand" [ref=e65]
            - generic [ref=e67] [cursor=pointer]: Charts
            - generic [ref=e69] [cursor=pointer]: Metrics
          - generic [ref=e70]:
            - link "Performance Expand" [ref=e71] [cursor=pointer]:
              - /url: /performance
              - generic [ref=e72]:
                - img [ref=e74]
                - generic [ref=e100]: Performance
              - button "Expand" [ref=e101]
            - generic [ref=e103] [cursor=pointer]: Profiles
          - link "Extensions" [ref=e105] [cursor=pointer]:
            - /url: /extensions
            - generic [ref=e106]:
              - img [ref=e108]
              - generic [ref=e135]: Extensions
          - generic [ref=e136]:
            - separator [ref=e137]
            - button "Kanvas icon Kanvas" [ref=e139] [cursor=pointer]:
              - link "Kanvas icon Kanvas" [ref=e140]:
                - /url: /extension/meshmap
                - generic [ref=e142]:
                  - img "Kanvas icon" [ref=e144]
                  - generic [ref=e146]: Kanvas
          - separator [ref=e147]
        - generic [ref=e148]:
          - button "Toggle sidebar navigation" [expanded] [ref=e149] [cursor=pointer]:
            - img [ref=e151]
          - group [ref=e153]:
            - listitem [ref=e154]:
              - link [ref=e155] [cursor=pointer]:
                - /url: https://docs.meshery.io
                - img [ref=e157]
            - listitem [ref=e159]:
              - link [ref=e160] [cursor=pointer]:
                - /url: https://slack.meshery.io
                - img [ref=e162]
            - listitem [ref=e171]:
              - link [ref=e172] [cursor=pointer]:
                - /url: https://discuss.meshery.io
                - img [ref=e174]
            - listitem [ref=e176]:
              - link [ref=e177] [cursor=pointer]:
                - /url: https://github.com/meshery/meshery/issues/new/choose
                - img [ref=e179]
          - listitem [ref=e181]:
            - generic [ref=e182]:
              - text: undefined
              - link [ref=e184] [cursor=pointer]:
                - /url: https://docs.meshery.io/project/releases/undefined
                - img [ref=e185]
              - generic [ref=e187]:
                - text: Update available
                - link [ref=e188] [cursor=pointer]:
                  - /url: https://docs.meshery.io/project/releases/v1.0.88
                  - img [ref=e189]
    - generic [ref=e191]:
      - banner [ref=e192]:
        - generic [ref=e194]:
          - generic [ref=e196]:
            - button [ref=e198] [cursor=pointer]:
              - img [ref=e199]
            - text: /
            - button [ref=e208] [cursor=pointer]:
              - img [ref=e209]
            - group [ref=e213]:
              - generic [ref=e218]:
                - combobox [ref=e219] [cursor=pointer]:
                  - generic [ref=e220]: My Workspace
                - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                - img
                - group
            - heading "User Preferences" [level=5] [ref=e221]
          - generic [ref=e223]:
            - button "contexts" [ref=e226] [cursor=pointer]:
              - generic [ref=e227]:
                - img [ref=e228]
                - generic [ref=e229]: "524"
            - button [ref=e232] [cursor=pointer]:
              - generic [ref=e233]:
                - img [ref=e234]
                - generic [ref=e237]: 99+
            - button [ref=e241] [cursor=pointer]:
              - img [ref=e243]
            - button [ref=e245] [cursor=pointer]:
              - img [ref=e246]
      - generic [ref=e248]:
        - main [ref=e249]:
          - tablist [ref=e253]:
            - tab "General" [selected] [ref=e254] [cursor=pointer]:
              - img [ref=e255]
              - generic [ref=e257]: General
            - tab "Performance" [ref=e258] [cursor=pointer]:
              - img [ref=e259]
              - generic [ref=e261]: Performance
            - tab "Remote Provider" [ref=e262] [cursor=pointer]:
              - img [ref=e263]
              - generic [ref=e265]: Remote Provider
          - generic [ref=e267]:
            - group "Extensions" [ref=e269]:
              - generic [ref=e270]: Extensions
              - generic [ref=e272] [cursor=pointer]:
                - switch "Meshery Catalog Content" [checked] [ref=e275]
                - generic [ref=e278]: Meshery Catalog Content
            - group "Analytics and Improvement Program" [ref=e280]:
              - generic [ref=e281]: Analytics and Improvement Program
              - generic [ref=e282]:
                - generic [ref=e283] [cursor=pointer]:
                  - switch "Send Anonymous Usage Statistics" [checked] [ref=e286]
                  - generic [ref=e289]: Send Anonymous Usage Statistics
                - generic [ref=e290] [cursor=pointer]:
                  - switch "Send Anonymous Performance Results" [ref=e293]
                  - generic [ref=e296]: Send Anonymous Performance Results
            - group "Theme" [ref=e298]:
              - generic [ref=e299]: Theme
              - generic [ref=e301]:
                - switch [checked] [ref=e304] [cursor=pointer]
                - text: Dark Mode
        - contentinfo [ref=e307]:
          - paragraph [ref=e308]:
            - generic [ref=e309] [cursor=pointer]:
              - text: Built with
              - img [ref=e310]
              - text: by the Meshery Community
  - alert [ref=e313]: User Preferences | Meshery
```

# Test source

```ts
  1  | import { expect, test } from '@playwright/test';
  2  | import { ENV } from './env';
  3  | import { DashboardPage } from './pages/DashboardPage';
  4  | 
  5  | const userPreferenceTests: {
  6  |   name: string;
  7  |   apiURL: string;
  8  |   switchLabel: string;
  9  |   expectedMethod: string;
  10 |   expectedStatus: number;
  11 | }[] = [
  12 |   // {
  13 |   //   name: 'Toggle "Meshery Catalog Content"',
  14 |   //   apiURL: `${ENV.MESHERY_SERVER_URL}/api/user/prefs`,
  15 |   //   switchLabel: 'Meshery Catalog Content',
  16 |   //   expectedMethod: 'POST',
  17 |   //   expectedStatus: 200,
  18 |   // },
  19 |   {
  20 |     name: 'Toggle "Send Anonymous Usage Statistics"',
  21 |     apiURL: `${ENV.MESHERY_SERVER_URL}/api/user/prefs`,
  22 |     switchLabel: 'Send Anonymous Usage Statistics',
  23 |     expectedMethod: 'POST',
  24 |     expectedStatus: 200,
  25 |   },
  26 |   {
  27 |     name: 'Toggle "Send Anonymous Performance Results"',
  28 |     apiURL: `${ENV.MESHERY_SERVER_URL}/api/user/prefs`,
  29 |     switchLabel: 'Send Anonymous Performance Results',
  30 |     expectedMethod: 'POST',
  31 |     expectedStatus: 200,
  32 |   },
  33 | ];
  34 | 
  35 | test.describe('User Preferences Page Tests', () => {
  36 |   test.beforeEach(async ({ page }) => {
  37 |     const userPrefReq = page.waitForRequest(
  38 |       (request) =>
  39 |         request.url().startsWith(`${ENV.MESHERY_SERVER_URL}/api/user/prefs`) &&
  40 |         request.method() === 'GET',
  41 |     );
  42 |     const userPrefRes = page.waitForResponse(
  43 |       (response) =>
  44 |         response.url().startsWith(`${ENV.MESHERY_SERVER_URL}/api/user/prefs`) &&
  45 |         response.status() === 200,
  46 |     );
  47 | 
  48 |     const dashboardPage = new DashboardPage(page);
  49 |     await dashboardPage.navigateToDashboard();
  50 |     await dashboardPage.navigateToPreferences();
  51 | 
  52 |     // Verify requests and responses expected on initial page load
  53 | 
  54 |     await userPrefReq;
  55 |     await userPrefRes;
  56 |     // Verify visibility of 'Extensions' Section
  57 |     await expect(page.getByRole('group', { name: /Extensions.*/ })).toBeVisible();
  58 |     // Verify visibility of 'Analytics and Improvement Program' Section
  59 |     await expect(
  60 |       page.getByRole('group', { name: /Analytics and Improvement Program.*/ }),
  61 |     ).toBeVisible();
  62 |     // Verify visibility of 'Theme' Section
  63 |     await expect(page.getByRole('group', { name: /Theme.*/ })).toBeVisible();
  64 |   });
  65 | 
  66 |   for (const t of userPreferenceTests) {
  67 |     test(t.name, async ({ page }) => {
  68 |       const userPrefReq = page.waitForRequest(
  69 |         (request) => request.url() === t.apiURL && request.method() === t.expectedMethod,
  70 |       );
> 71 |       const userPrefRes = page.waitForResponse(
     |                                ^ Error: page.waitForResponse: Test timeout of 60000ms exceeded.
  72 |         (response) => response.url() === t.apiURL && response.status() === t.expectedStatus,
  73 |       );
  74 |       // Check current state of switch (checked or unchecked)
  75 |       const prefSwitch = page.getByLabel(t.switchLabel);
  76 |       const wasChecked = await prefSwitch.isChecked();
  77 | 
  78 |       // Toggle the state of switch
  79 |       await prefSwitch.click();
  80 | 
  81 |       await userPrefReq;
  82 |       await userPrefRes;
  83 | 
  84 |       // Verify that state of switch changed. toBeChecked() retries until the switch settles
  85 |       // on the expected state, so no fixed sleep is needed.
  86 |       await expect(prefSwitch).toBeChecked({ checked: !wasChecked });
  87 |     });
  88 |   }
  89 | });
  90 | 
```