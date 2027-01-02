# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: controllers-config.spec.ts >> Operator, MeshSync & Broker Settings >> Reach the server-wide controllers editor from the header menu
- Location: tests/e2e/controllers-config.spec.ts:147:7

# Error details

```
Test timeout of 540000ms exceeded.
```

```
Error: page.waitForURL: Test timeout of 540000ms exceeded.
=========================== logs ===========================
waiting for navigation until "load"
============================================================
```

# Test source

```ts
  61  |  * Every row of the doc's three settings tables: its label in the editor, its
  62  |  * wire path, and the section it lives in. The rendering case asserts each of
  63  |  * these is actually on the form, so a setting added to the document without an
  64  |  * editor control - or renamed in one place only - fails here.
  65  |  *
  66  |  * `loadBalancerOnly` rows are rendered only while the effective
  67  |  * `broker.service.type` is `LoadBalancer`; they have their own case below.
  68  |  */
  69  | const SETTING_ROWS: {
  70  |   label: string;
  71  |   path: string;
  72  |   section: 'operator' | 'meshsync' | 'broker';
  73  |   loadBalancerOnly?: true;
  74  | }[] = [
  75  |   { label: 'Deployment mode', path: 'operator.deploymentMode', section: 'operator' },
  76  |   { label: 'Operator version', path: 'operator.version', section: 'operator' },
  77  | 
  78  |   { label: 'MeshSync version', path: 'meshsync.version', section: 'meshsync' },
  79  |   { label: 'Replicas', path: 'meshsync.replicas', section: 'meshsync' },
  80  |   { label: 'Watched resources (discovery scope)', path: 'meshsync.watchList', section: 'meshsync' },
  81  |   { label: 'Output namespaces', path: 'meshsync.outputNamespaces', section: 'meshsync' },
  82  |   { label: 'Output resources', path: 'meshsync.outputResources', section: 'meshsync' },
  83  |   { label: 'Secret redaction', path: 'meshsync.redactSecrets', section: 'meshsync' },
  84  |   { label: 'Broker content dedup', path: 'meshsync.brokerContentDedup', section: 'meshsync' },
  85  |   { label: 'Debug logging', path: 'meshsync.debugLogging', section: 'meshsync' },
  86  | 
  87  |   { label: 'Broker version', path: 'broker.version', section: 'broker' },
  88  |   { label: 'Replicas', path: 'broker.replicas', section: 'broker' },
  89  |   { label: 'Service type', path: 'broker.service.type', section: 'broker' },
  90  |   { label: 'Service annotations', path: 'broker.service.annotations', section: 'broker' },
  91  |   {
  92  |     label: 'External endpoint override',
  93  |     path: 'broker.service.externalEndpointOverride',
  94  |     section: 'broker',
  95  |   },
  96  |   {
  97  |     label: 'Load balancer class',
  98  |     path: 'broker.service.loadBalancerClass',
  99  |     section: 'broker',
  100 |     loadBalancerOnly: true,
  101 |   },
  102 |   {
  103 |     label: 'Load balancer source ranges',
  104 |     path: 'broker.service.loadBalancerSourceRanges',
  105 |     section: 'broker',
  106 |     loadBalancerOnly: true,
  107 |   },
  108 | ];
  109 | 
  110 | test.describe.serial('Operator, MeshSync & Broker Settings', () => {
  111 |   // Navigating the dashboard shell and mounting the settings page runs several
  112 |   // 120s visibility waits inside the page objects; the default BASE_TIMEOUT is
  113 |   // not enough headroom for that under load (same reasoning as connections.spec.ts).
  114 |   test.describe.configure({ timeout: 180_000 });
  115 | 
  116 |   test.beforeEach(async ({ page, request }) => {
  117 |     // One call here tags every case in this describe with its Test Plan Test
  118 |     // Group, so the Test-Group-keyed meshery/qa report picks the whole file up.
  119 |     await allure.label('testGroup', TEST_GROUP);
  120 | 
  121 |     // Each case starts from a cleared server-wide layer, so precedence
  122 |     // assertions are about what the case sets and not about leftovers.
  123 |     await clearServerDefaults(request);
  124 |     // `page` is required so Playwright builds the browser context for cases that
  125 |     // only use the API fixtures too - keeping the reset identical across cases.
  126 |     expect(page).toBeTruthy();
  127 |   });
  128 | 
  129 |   // `test.afterAll` receives only worker-scoped fixtures, so the test-scoped
  130 |   // `request` context is not available here - taking it would make this hook
  131 |   // throw and silently leave the server-wide defaults set for whatever runs
  132 |   // next. Build a request context explicitly instead.
  133 |   test.afterAll(async ({ playwright, baseURL }) => {
  134 |     // Leave the server as the run found it: the defaults are server-wide state
  135 |     // that outlives this spec and fans out to every tracked connection.
  136 |     const cleanup = await playwright.request.newContext({ baseURL });
  137 |     try {
  138 |       await clearServerDefaults(cleanup);
  139 |     } finally {
  140 |       await cleanup.dispose();
  141 |     }
  142 |   });
  143 | 
  144 |   // Covers: the entry point itself - Settings -> "Operator, MeshSync & Broker".
  145 |   // The docs point users here for the server-wide layer, so a tab that does not
  146 |   // open makes every setting below unreachable regardless of what it stores.
  147 |   test(
  148 |     'Reach the server-wide controllers editor from the header menu',
  149 |     { tag: caseTags('UI/Settings') },
  150 |     async ({ page }, testInfo) => {
  151 |       annotateCase(testInfo, {
  152 |         feature: 'Server-wide defaults editor',
  153 |         story: 'Open Settings -> Operator, MeshSync & Broker',
  154 |         wirePaths: [],
  155 |       });
  156 |       test.slow();
  157 | 
  158 |       const dashboardPage = new DashboardPage(page);
  159 |       await dashboardPage.navigateToDashboard();
  160 |       await dashboardPage.navigateToSettings();
> 161 |       await page.waitForURL(/\/settings/);
      |                  ^ Error: page.waitForURL: Test timeout of 540000ms exceeded.
  162 | 
  163 |       const loaded = waitForDefaultsLoad(page);
  164 |       await page.getByTestId('settings-tab-controllers').click();
  165 |       await loaded;
  166 | 
  167 |       await expect(page).toHaveURL(/settingsCategory=Controllers/);
  168 |       await expect(
  169 |         page.getByRole('heading', { name: 'Meshery Operator, MeshSync & Broker' }),
  170 |       ).toBeVisible();
  171 |       await expect(page.getByTestId('controllers-config-save')).toBeVisible();
  172 |     },
  173 |   );
  174 | 
  175 |   // Covers every unconditionally-rendered row of SETTING_ROWS - i.e. all of the
  176 |   // doc's three settings tables except the two LoadBalancer-only rows, which
  177 |   // have their own case.
  178 |   test(
  179 |     'Render a control for every setting in the three sections',
  180 |     { tag: caseTags('UI/Controllers Editor') },
  181 |     async ({ page }, testInfo) => {
  182 |       annotateCase(testInfo, {
  183 |         feature: 'Server-wide defaults editor',
  184 |         story: 'Every documented setting has a control',
  185 |         wirePaths: SETTING_ROWS.filter((row) => !row.loadBalancerOnly).map((row) => row.path),
  186 |       });
  187 | 
  188 |       await openControllersSettings(page);
  189 | 
  190 |       await expect(page.getByTestId('controllers-config-section-operator')).toContainText(
  191 |         'Meshery Operator',
  192 |       );
  193 |       await expect(page.getByTestId('controllers-config-section-meshsync')).toContainText(
  194 |         'MeshSync',
  195 |       );
  196 |       await expect(page.getByTestId('controllers-config-section-broker')).toContainText(
  197 |         'Meshery Broker',
  198 |       );
  199 | 
  200 |       const grids = {
  201 |         operator: operatorGrid(page),
  202 |         meshsync: meshsyncGrid(page),
  203 |         broker: brokerGrid(page),
  204 |       };
  205 | 
  206 |       for (const row of SETTING_ROWS) {
  207 |         if (row.loadBalancerOnly) continue;
  208 |         // The watch-scope control lives outside the MeshSync grid (it renders a
  209 |         // mode select plus either a whitelist table or a blacklist textarea), so
  210 |         // it is located by its unique label rather than within a section.
  211 |         const field =
  212 |           row.path === 'meshsync.watchList'
  213 |             ? fieldByLabel(page, row.label)
  214 |             : fieldIn(grids[row.section], row.label);
  215 |         await expect(field, `no control rendered for ${row.path} ("${row.label}")`).toHaveCount(1);
  216 |       }
  217 |     },
  218 |   );
  219 | 
  220 |   // Covers: broker.version, broker.replicas, broker.service.type
  221 |   //
  222 |   // The stored document must carry only the fields the user actually set - it is
  223 |   // the "merged" document that propagates to the cluster, and a field written
  224 |   // where the user asked to inherit pins that layer forever.
  225 |   test(
  226 |     'Store only the fields set through the server-wide editor',
  227 |     { tag: caseTags('UI/Controllers Editor') },
  228 |     async ({ page, request }, testInfo) => {
  229 |       annotateCase(testInfo, {
  230 |         feature: 'Server-wide defaults editor',
  231 |         story: 'Saving stores only explicitly-set fields',
  232 |         wirePaths: ['broker.version', 'broker.replicas', 'broker.service.type'],
  233 |       });
  234 | 
  235 |       await openControllersSettings(page);
  236 |       const broker = brokerGrid(page);
  237 | 
  238 |       await fieldIn(broker, 'Broker version').locator('input').fill('2.10.24');
  239 |       await fieldIn(broker, 'Replicas').locator('input').fill('3');
  240 |       await chooseOption(page, fieldIn(broker, 'Service type').getByRole('combobox'), 'NodePort');
  241 | 
  242 |       const stored = await saveDefaults(page);
  243 | 
  244 |       expect(stored).toEqual({
  245 |         schemaVersion: SCHEMA_VERSION,
  246 |         broker: { version: '2.10.24', replicas: 3, service: { type: 'NodePort' } },
  247 |       });
  248 |       // ...and it is what a fresh read returns, not just what the PUT echoed.
  249 |       expect(await getServerDefaults(request)).toEqual(stored);
  250 |     },
  251 |   );
  252 | 
  253 |   // Covers: meshsync.version, meshsync.replicas
  254 |   //
  255 |   // The inherit round-trip: a field set and then returned to Inherit must leave
  256 |   // the stored document entirely, so the next precedence layer applies again.
  257 |   // Clearing the last field of a section leaves no empty section behind.
  258 |   test(
  259 |     'Return a field to Inherit and it leaves the stored document',
  260 |     { tag: caseTags('UI/Controllers Editor') },
  261 |     async ({ page, request }, testInfo) => {
```