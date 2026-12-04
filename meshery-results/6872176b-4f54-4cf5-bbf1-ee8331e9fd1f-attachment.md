# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: dashboard.spec.ts >> Dashboard >> Edit then Cancel does not write dashboard preferences
- Location: tests/e2e/dashboard.spec.ts:98:7

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.click: Test timeout of 180000ms exceeded.
Call log:
  - waiting for getByRole('button', { name: 'Cancel', exact: true })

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
          - separator [ref=e136]
        - generic [ref=e137]:
          - button "Toggle sidebar navigation" [expanded] [ref=e138] [cursor=pointer]:
            - img [ref=e140]
          - group [ref=e142]:
            - listitem [ref=e143]:
              - link [ref=e144] [cursor=pointer]:
                - /url: https://docs.meshery.io
                - img [ref=e146]
            - listitem [ref=e148]:
              - link [ref=e149] [cursor=pointer]:
                - /url: https://slack.meshery.io
                - img [ref=e151]
            - listitem [ref=e160]:
              - link [ref=e161] [cursor=pointer]:
                - /url: https://discuss.meshery.io
                - img [ref=e163]
            - listitem [ref=e165]:
              - link [ref=e166] [cursor=pointer]:
                - /url: https://github.com/meshery/meshery/issues/new/choose
                - img [ref=e168]
          - listitem [ref=e170]:
            - generic [ref=e171]:
              - text: undefined
              - link [ref=e173] [cursor=pointer]:
                - /url: https://docs.meshery.io/project/releases/undefined
                - img [ref=e174]
              - generic [ref=e176]:
                - text: Update available
                - link [ref=e177] [cursor=pointer]:
                  - /url: https://docs.meshery.io/project/releases/v1.0.86
                  - img [ref=e178]
    - generic [ref=e180]:
      - banner [ref=e181]:
        - generic [ref=e183]:
          - generic [ref=e185]:
            - button [ref=e187] [cursor=pointer]:
              - img [ref=e188]
            - text: /
            - button [ref=e197] [cursor=pointer]:
              - img [ref=e198]
            - heading "Dashboard" [level=5] [ref=e202]
          - generic [ref=e204]:
            - button "contexts" [ref=e207] [cursor=pointer]:
              - generic [ref=e208]:
                - img [ref=e209]
                - generic [ref=e210]: "1"
            - button [ref=e213] [cursor=pointer]:
              - generic [ref=e214]:
                - img [ref=e215]
                - generic [ref=e218]: "20"
            - button [ref=e222] [cursor=pointer]:
              - img [ref=e224]
            - button [ref=e227] [cursor=pointer]:
              - img [ref=e228]
      - generic [ref=e230]:
        - main [ref=e231]:
          - generic [ref=e233]:
            - button "Stop editing and discard any unsaved changes" [ref=e234] [cursor=pointer]:
              - generic "Stop editing and discard any unsaved changes" [ref=e235]: Cancel
              - img [ref=e237]
            - button "Save" [ref=e240] [cursor=pointer]:
              - generic [ref=e241]: Save
              - img [ref=e243]
            - button "Save and Close" [ref=e246] [cursor=pointer]:
              - generic [ref=e247]: Save and Close
              - img [ref=e249]
            - button "Reset" [ref=e252] [cursor=pointer]:
              - generic [ref=e253]: Reset
              - img [ref=e255]
          - tablist [ref=e261]:
            - tab "Overview" [selected] [ref=e262] [cursor=pointer]:
              - img [ref=e263]
              - text: Overview
            - tab "Node Node" [ref=e288] [cursor=pointer]:
              - img "Node" [ref=e289]
              - text: Node
            - tab "Namespace Namespace" [ref=e290] [cursor=pointer]:
              - img "Namespace" [ref=e291]
              - text: Namespace
            - tab "Deployment Workload" [ref=e292] [cursor=pointer]:
              - img "Deployment" [ref=e293]
              - text: Workload
            - tab "ConfigMap Configuration" [ref=e294] [cursor=pointer]:
              - img "ConfigMap" [ref=e295]
              - text: Configuration
            - tab "Service Network" [ref=e296] [cursor=pointer]:
              - img "Service" [ref=e297]
              - text: Network
            - tab "ClusterRole Security" [ref=e298] [cursor=pointer]:
              - img "ClusterRole" [ref=e299]
              - text: Security
            - tab "PersistentVolume Storage" [ref=e300] [cursor=pointer]:
              - img "PersistentVolume" [ref=e301]
              - text: Storage
            - tab "CustomResourceDefinition CRDS" [ref=e302] [cursor=pointer]:
              - img "CustomResourceDefinition" [ref=e303]
              - text: CRDS
          - tabpanel [ref=e305]:
            - generic [ref=e307]:
              - generic [ref=e310]:
                - generic [ref=e311]:
                  - generic [ref=e312]:
                    - button [ref=e313] [cursor=pointer]:
                      - img [ref=e314]
                    - button [ref=e317] [cursor=pointer]:
                      - img [ref=e318]
                  - generic [ref=e322]:
                    - heading "No clusters available. Please connect your clusters to proceed." [level=5] [ref=e323]
                    - button "Connect Clusters" [ref=e324] [cursor=pointer]:
                      - img [ref=e325]
                      - text: Connect Clusters
                - generic [ref=e335]:
                  - generic [ref=e336]:
                    - button [ref=e337] [cursor=pointer]:
                      - img [ref=e338]
                    - button [ref=e341] [cursor=pointer]:
                      - img [ref=e342]
                  - generic [ref=e345]:
                    - generic [ref=e346]:
                      - img [ref=e347]
                      - heading "LATEST BLOGS" [level=6] [ref=e349]
                    - list [ref=e351]:
                      - listitem [ref=e352]:
                        - img [ref=e354]
                        - 'link "Announcing mesheryctl-axi: the Agent-Friendly Meshery CLI" [ref=e363] [cursor=pointer]':
                          - /url: https://meshery.io/blog/2026/11/2026-11-01-announcing-mesheryctl-axi/
                        - superscript [ref=e364]:
                          - img [ref=e365]
                      - listitem [ref=e367]:
                        - img [ref=e369]
                        - link "Meshery is now a CNCF Incubating Project" [ref=e378] [cursor=pointer]:
                          - /url: https://meshery.io/blog/2026/10/2026-10-10-meshery-is-now-incubating/
                        - superscript [ref=e379]:
                          - img [ref=e380]
                      - listitem [ref=e382]:
                        - img [ref=e384]
                        - 'link "Spotlight: Shape Builder Extension" [ref=e393] [cursor=pointer]':
                          - /url: https://meshery.io/blog/2026/06/2026-06-28-spotlight-shape-builder-extension/
                        - superscript [ref=e394]:
                          - img [ref=e395]
                      - listitem [ref=e397]:
                        - img [ref=e399]
                        - link "Meshery v1.0 is Generally Available" [ref=e408] [cursor=pointer]:
                          - /url: https://meshery.io/blog/meshery-v1.0-general-availability/
                        - superscript [ref=e409]:
                          - img [ref=e410]
                      - listitem [ref=e412]:
                        - img [ref=e414]
                        - link "Mesheryctl Relationship Commands Promoted From Experimental" [ref=e423] [cursor=pointer]:
                          - /url: https://meshery.io/blog/2026/03/2026-03-10-mesheryctl-relationship-cmds/
                        - superscript [ref=e424]:
                          - img [ref=e425]
              - generic [ref=e435]:
                - heading "Widgets" [level=5] [ref=e436]
                - generic [ref=e437]:
                  - generic [ref=e439]:
                    - generic [ref=e441]:
                      - generic [ref=e442]: Getting Started
                      - button [ref=e443] [cursor=pointer]:
                        - img [ref=e444]
                    - img "Getting Started" [ref=e446]
                  - generic [ref=e448]:
                    - generic [ref=e450]:
                      - generic [ref=e451]: Help Center
                      - button [ref=e452] [cursor=pointer]:
                        - img [ref=e453]
                    - img "Help Center" [ref=e455]
                  - generic [ref=e457]:
                    - generic [ref=e459]:
                      - generic [ref=e460]: My Designs
                      - button [ref=e461] [cursor=pointer]:
                        - img [ref=e462]
                    - img "My Designs" [ref=e464]
                  - generic [ref=e466]:
                    - generic [ref=e468]:
                      - generic [ref=e469]: Workspace Activity
                      - button [ref=e470] [cursor=pointer]:
                        - img [ref=e471]
                    - img "Workspace Activity" [ref=e473]
                  - generic [ref=e475]:
                    - generic [ref=e477]:
                      - generic [ref=e478]: Connections Status Chart
                      - button [ref=e479] [cursor=pointer]:
                        - img [ref=e480]
                    - img "Connections Status Chart" [ref=e482]
        - contentinfo [ref=e483]:
          - paragraph [ref=e484]:
            - generic [ref=e485] [cursor=pointer]:
              - text: Built with
              - img [ref=e486]
              - text: by the Meshery Community
  - alert [ref=e489]
  - tooltip "Stop editing and discard any unsaved changes" [ref=e490]:
    - paragraph [ref=e492]: Stop editing and discard any unsaved changes
```

# Test source

```ts
  16  | function dashboardTab(page: Page, label: string) {
  17  |   const labelText = `:text-is(${JSON.stringify(label)})`;
  18  |   return page.getByRole('tab').and(page.locator(`${labelText}, :has(${labelText})`));
  19  | }
  20  | 
  21  | function hasSingleQueryValue(name: string, value: string) {
  22  |   return (url: URL) => {
  23  |     const values = url.searchParams.getAll(name);
  24  |     return values.length === 1 && values[0] === value;
  25  |   };
  26  | }
  27  | 
  28  | // The search field is collapsed until its button is clicked. The button has no
  29  | // accessible name; the existing Sistent test id is the stable handle.
  30  | async function showSearch(page: Page, placeholder: string) {
  31  |   const search = page.locator('[data-testid="search-bar-wrapper"]').filter({
  32  |     has: page.locator(`input[placeholder="${placeholder}"]`),
  33  |   });
  34  |   await expect(search).toBeVisible();
  35  |   const box = search.getByRole('textbox', { name: placeholder, exact: true });
  36  |   if (!(await box.isVisible())) {
  37  |     await search.getByRole('button').click();
  38  |   }
  39  |   await expect(box).toBeVisible();
  40  | }
  41  | 
  42  | test.describe('Dashboard', () => {
  43  |   // Dashboard navigation can consume the 60s default, matching connections.spec.ts.
  44  |   test.describe.configure({ timeout: 180_000 });
  45  | 
  46  |   test.skip(
  47  |     () => test.info().project.name !== 'chromium-local-provider',
  48  |     'Dashboard tests target the Local provider.',
  49  |   );
  50  | 
  51  |   test('shows the dashboard title, category tabs, selected Overview tab, and Edit control', async ({
  52  |     page,
  53  |   }) => {
  54  |     await new DashboardPage(page).navigateToDashboard();
  55  |     // MesheryPage appends " | Meshery" to the page title.
  56  |     await expect(page).toHaveTitle('Dashboard | Meshery');
  57  | 
  58  |     for (const label of CATEGORY_TABS) {
  59  |       await expect(dashboardTab(page, label)).toBeVisible();
  60  |     }
  61  | 
  62  |     await expect(dashboardTab(page, 'Overview')).toHaveAttribute('aria-selected', 'true');
  63  |     await expect(page.getByRole('button', { name: 'Edit', exact: true })).toBeVisible();
  64  |   });
  65  | 
  66  |   test('Node and Namespace tabs show search and a Name column', async ({ page }) => {
  67  |     await new DashboardPage(page).navigateToDashboard();
  68  | 
  69  |     for (const category of ['Node', 'Namespace']) {
  70  |       const tab = dashboardTab(page, category);
  71  |       await tab.click();
  72  |       await expect(page).toHaveURL(hasSingleQueryValue('resourceCategory', category));
  73  |       await expect(tab).toHaveAttribute('aria-selected', 'true');
  74  |       await showSearch(page, `Search ${category}...`);
  75  |       await expect(page.getByRole('columnheader', { name: 'Name', exact: true })).toBeVisible();
  76  |     }
  77  |   });
  78  | 
  79  |   test('Workload deep link selects Deployment, and Pod can be selected', async ({ page }) => {
  80  |     await page.goto('/?resourceCategory=Workload&resource=Deployment');
  81  |     await expect(dashboardTab(page, 'Workload')).toHaveAttribute('aria-selected', 'true');
  82  |     await expect(dashboardTab(page, 'Deployment')).toHaveAttribute('aria-selected', 'true');
  83  |     await showSearch(page, 'Search Deployment...');
  84  | 
  85  |     const podTab = dashboardTab(page, 'Pod');
  86  |     await podTab.click();
  87  |     await expect(page).toHaveURL(hasSingleQueryValue('resource', 'Pod'));
  88  |     await expect(podTab).toHaveAttribute('aria-selected', 'true');
  89  |     await showSearch(page, 'Search Pod...');
  90  |   });
  91  | 
  92  |   test('an unknown resource category falls back to Overview', async ({ page }) => {
  93  |     await page.goto('/?resourceCategory=NotACategory');
  94  |     await expect(page).toHaveURL(hasSingleQueryValue('resourceCategory', 'Overview'));
  95  |     await expect(dashboardTab(page, 'Overview')).toHaveAttribute('aria-selected', 'true');
  96  |   });
  97  | 
  98  |   test('Edit then Cancel does not write dashboard preferences', async ({ page }) => {
  99  |     await new DashboardPage(page).navigateToDashboard();
  100 | 
  101 |     const preferenceWrites: string[] = [];
  102 |     page.on('request', (request) => {
  103 |       if (request.method() === 'POST' && new URL(request.url()).pathname === '/api/user/prefs') {
  104 |         preferenceWrites.push(request.url());
  105 |       }
  106 |     });
  107 | 
  108 |     const widgetsHeading = page.getByRole('heading', { name: 'Widgets', exact: true });
  109 |     await page.getByRole('button', { name: 'Edit', exact: true }).click();
  110 |     await expect(page.getByRole('button', { name: 'Cancel', exact: true })).toBeVisible();
  111 |     await expect(page.getByRole('button', { name: 'Save', exact: true })).toBeVisible();
  112 |     await expect(page.getByRole('button', { name: 'Save and Close', exact: true })).toBeVisible();
  113 |     await expect(page.getByRole('button', { name: 'Reset', exact: true })).toBeVisible();
  114 |     await expect(widgetsHeading).toBeVisible();
  115 | 
> 116 |     await page.getByRole('button', { name: 'Cancel', exact: true }).click();
      |                                                                     ^ Error: locator.click: Test timeout of 180000ms exceeded.
  117 |     await expect(page.getByRole('button', { name: 'Edit', exact: true })).toBeVisible();
  118 |     await expect(widgetsHeading).toBeHidden();
  119 |     expect(preferenceWrites).toEqual([]);
  120 |   });
  121 | });
  122 | 
```