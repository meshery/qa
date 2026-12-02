# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: dashboard.spec.ts >> Dashboard >> an unknown resource category falls back to Overview
- Location: tests/e2e/dashboard.spec.ts:92:7

# Error details

```
Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/?resourceCategory=NotACategory
Call log:
  - navigating to "http://localhost:9081/?resourceCategory=NotACategory", waiting until "load"

```

# Test source

```ts
  1   | import { expect, test, type Page } from '@playwright/test';
  2   | import { DashboardPage } from './pages/DashboardPage';
  3   | 
  4   | const CATEGORY_TABS = [
  5   |   'Overview',
  6   |   'Node',
  7   |   'Namespace',
  8   |   'Workload',
  9   |   'Configuration',
  10  |   'Network',
  11  |   'Security',
  12  |   'Storage',
  13  |   'CRDS',
  14  | ] as const;
  15  | 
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
> 93  |     await page.goto('/?resourceCategory=NotACategory');
      |                ^ Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/?resourceCategory=NotACategory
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
  116 |     await page.getByRole('button', { name: 'Cancel', exact: true }).click();
  117 |     await expect(page.getByRole('button', { name: 'Edit', exact: true })).toBeVisible();
  118 |     await expect(widgetsHeading).toBeHidden();
  119 |     expect(preferenceWrites).toEqual([]);
  120 |   });
  121 | });
  122 | 
```