# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: designConfig.spec.ts >> Design Configurator Tests >> should edit design in Design Configurator
- Location: tests/e2e/designConfig.spec.ts:168:7

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: page.waitForRequest: Test timeout of 60000ms exceeded.
```

# Page snapshot

```yaml
- generic [ref=e1]:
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
            - heading "Configure Design" [level=5] [ref=e221]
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
          - button [ref=e250] [cursor=pointer]:
            - img [ref=e251]
          - generic [ref=e254]:
            - generic [ref=e255]:
              - generic [ref=e257]:
                - generic [ref=e258]: Select Category
                - generic [ref=e259]:
                  - combobox "Select Category" [ref=e260] [cursor=pointer]: Database
                  - textbox: Database
                  - img
              - generic [ref=e262]:
                - generic [ref=e263]: Select Model
                - generic [ref=e264]:
                  - combobox "Select Model" [active] [ref=e265] [cursor=pointer]: Azure DB for MySQL
                  - textbox: azure-db-for-mysql
                  - img
            - generic [ref=e266]:
              - generic [ref=e267]: Design Name
              - textbox "Design Name" [ref=e269]: Sample Design
            - button "Save" [ref=e271] [cursor=pointer]:
              - img [ref=e272]
            - button "Update" [ref=e276] [cursor=pointer]:
              - img [ref=e277]
            - button "Delete" [ref=e281] [cursor=pointer]:
              - img [ref=e282]
          - generic [ref=e285]:
            - heading "Flexible Server" [level=3] [ref=e290]:
              - button "Flexible Server" [ref=e291] [cursor=pointer]:
                - paragraph [ref=e293]: Flexible Server
                - img [ref=e295]
            - generic [ref=e303]:
              - generic [ref=e305]:
                - generic [ref=e306]: "1"
                - generic [ref=e307]: "2"
                - generic [ref=e308]: "3"
                - generic [ref=e309]: "4"
              - textbox [ref=e314]:
                - generic [ref=e315]: "name: Sample Design"
                - generic [ref=e316]: "schemaVersion: designs.meshery.io/v1beta1"
                - generic [ref=e317]: "components: []"
        - contentinfo [ref=e319]:
          - paragraph [ref=e320]:
            - generic [ref=e321] [cursor=pointer]:
              - text: Built with
              - img [ref=e322]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e329]:
          - img [ref=e330]
          - paragraph [ref=e333]: Meshery Broker controller unavailable
          - group [ref=e335]:
            - button "Open" [ref=e336] [cursor=pointer]:
              - img [ref=e337]
            - button "Close" [ref=e341] [cursor=pointer]:
              - img [ref=e342]
        - generic [ref=e349]:
          - img [ref=e350]
          - paragraph [ref=e353]: MeshSync data handler broker is nil
          - group [ref=e355]:
            - button "Open" [ref=e356] [cursor=pointer]:
              - img [ref=e357]
            - button "Close" [ref=e361] [cursor=pointer]:
              - img [ref=e362]
        - generic [ref=e369]:
          - img [ref=e370]
          - paragraph [ref=e373]: Meshery Broker controller unavailable
          - group [ref=e375]:
            - button "Open" [ref=e376] [cursor=pointer]:
              - img [ref=e377]
            - button "Close" [ref=e381] [cursor=pointer]:
              - img [ref=e382]
        - generic [ref=e389]:
          - img [ref=e390]
          - paragraph [ref=e393]: MeshSync data handler broker is nil
          - group [ref=e395]:
            - button "Open" [ref=e396] [cursor=pointer]:
              - img [ref=e397]
            - button "Close" [ref=e401] [cursor=pointer]:
              - img [ref=e402]
        - generic [ref=e409]:
          - img [ref=e410]
          - paragraph [ref=e413]: Meshery Broker controller unavailable
          - group [ref=e415]:
            - button "Open" [ref=e416] [cursor=pointer]:
              - img [ref=e417]
            - button "Close" [ref=e421] [cursor=pointer]:
              - img [ref=e422]
        - generic [ref=e429]:
          - img [ref=e430]
          - paragraph [ref=e433]: MeshSync data handler broker is nil
          - group [ref=e435]:
            - button "Open" [ref=e436] [cursor=pointer]:
              - img [ref=e437]
            - button "Close" [ref=e441] [cursor=pointer]:
              - img [ref=e442]
        - generic [ref=e449]:
          - img [ref=e450]
          - paragraph [ref=e453]: Meshery Broker controller unavailable
          - group [ref=e455]:
            - button "Open" [ref=e456] [cursor=pointer]:
              - img [ref=e457]
            - button "Close" [ref=e461] [cursor=pointer]:
              - img [ref=e462]
        - generic [ref=e469]:
          - img [ref=e470]
          - paragraph [ref=e473]: MeshSync data handler broker is nil
          - group [ref=e475]:
            - button "Open" [ref=e476] [cursor=pointer]:
              - img [ref=e477]
            - button "Close" [ref=e481] [cursor=pointer]:
              - img [ref=e482]
        - generic [ref=e489]:
          - img [ref=e490]
          - paragraph [ref=e493]: Meshery Broker controller unavailable
          - group [ref=e495]:
            - button "Open" [ref=e496] [cursor=pointer]:
              - img [ref=e497]
            - button "Close" [ref=e501] [cursor=pointer]:
              - img [ref=e502]
        - generic [ref=e509]:
          - img [ref=e510]
          - paragraph [ref=e513]: MeshSync data handler broker is nil
          - group [ref=e515]:
            - button "Open" [ref=e516] [cursor=pointer]:
              - img [ref=e517]
            - button "Close" [ref=e521] [cursor=pointer]:
              - img [ref=e522]
  - alert [ref=e525]
```

# Test source

```ts
  77  | 
  78  |     await page.route('**/api/pattern', async (route: Route) => {
  79  |       await route.fulfill({
  80  |         status: 200,
  81  |         contentType: 'application/json',
  82  |         body: JSON.stringify([{ id: DESIGN_ID }] as DesignResponse[]),
  83  |       });
  84  |     });
  85  | 
  86  |     await page.route('**/api/registry/categories**', async (route: Route) => {
  87  |       await route.fulfill({
  88  |         status: 200,
  89  |         contentType: 'application/json',
  90  |         body: JSON.stringify({
  91  |           categories: [{ name: MOCK_CATEGORY }, { name: MOCK_CATEGORY_ANALYTICS }],
  92  |         } as CategoriesResponse),
  93  |       });
  94  |     });
  95  | 
  96  |     await page.route(
  97  |       `**/api/registry/categories/${MOCK_CATEGORY}/models**`,
  98  |       async (route: Route) => {
  99  |         await route.fulfill({
  100 |           status: 200,
  101 |           contentType: 'application/json',
  102 |           body: JSON.stringify({
  103 |             models: [
  104 |               {
  105 |                 name: MOCK_MODEL,
  106 |                 displayName: 'Azure DB for MySQL',
  107 |                 version: MOCK_MODEL_VERSION,
  108 |               },
  109 |             ],
  110 |           } as ModelsResponse),
  111 |         });
  112 |       },
  113 |     );
  114 | 
  115 |     await page.route(
  116 |       `**/api/registry/categories/${MOCK_CATEGORY_ANALYTICS}/models**`,
  117 |       async (route: Route) => {
  118 |         await route.fulfill({
  119 |           status: 200,
  120 |           contentType: 'application/json',
  121 |           body: JSON.stringify({
  122 |             models: [
  123 |               {
  124 |                 name: 'apache-spark',
  125 |                 displayName: 'Apache Spark',
  126 |                 version: '3.0.0',
  127 |               },
  128 |             ],
  129 |           } as ModelsResponse),
  130 |         });
  131 |       },
  132 |     );
  133 | 
  134 |     await page.route(`**/api/registry/models/${MOCK_MODEL}/components**`, async (route: Route) => {
  135 |       await route.fulfill({
  136 |         status: 200,
  137 |         contentType: 'application/json',
  138 |         body: JSON.stringify({
  139 |           components: [
  140 |             {
  141 |               id: 'comp-1',
  142 |               component: { kind: 'FlexibleServer', version: 'v1', schema: '{}' },
  143 |               displayName: 'Flexible Server',
  144 |               model: {
  145 |                 name: MOCK_MODEL,
  146 |                 version: MOCK_MODEL_VERSION,
  147 |                 category: { name: MOCK_CATEGORY, metadata: null },
  148 |                 registrant: { hostname: 'artifacthub', kind: 'artifacthub' },
  149 |                 metadata: {},
  150 |                 model: { version: MOCK_MODEL_VERSION },
  151 |               },
  152 |               metadata: {},
  153 |             },
  154 |           ],
  155 |         } as ComponentsResponse),
  156 |       });
  157 |     });
  158 | 
  159 |     designConfigPage = new DesignConfiguratorPage(page);
  160 |     await designConfigPage.navigateTo(DESIGN_ID);
  161 |   });
  162 | 
  163 |   test('should verify Design Configurator page elements', async () => {
  164 |     await expect(designConfigPage.appBar).toBeVisible();
  165 |     await expect(designConfigPage.codeEditor).toBeVisible();
  166 |   });
  167 | 
  168 |   test('should edit design in Design Configurator', async ({ page }: { page: Page }) => {
  169 |     await designConfigPage.categorySelector.click();
  170 |     await designConfigPage.databaseCategory.click();
  171 | 
  172 |     await designConfigPage.modelSelector.click();
  173 |     await designConfigPage.modelAzure.click();
  174 | 
  175 |     await expect(designConfigPage.modelContainer).toBeVisible();
  176 | 
> 177 |     const updateRequest = page.waitForRequest(
      |                                ^ Error: page.waitForRequest: Test timeout of 60000ms exceeded.
  178 |       (request: Request) => request.url().includes('/api/pattern') && request.method() === 'POST',
  179 |     );
  180 | 
  181 |     await designConfigPage.updateDesign();
  182 | 
  183 |     const updatePayload = (await updateRequest).postDataJSON() as UpdateDesignPayload;
  184 |     await expect(updatePayload).toMatchObject({
  185 |       id: DESIGN_ID,
  186 |       name: 'Sample Design',
  187 |     });
  188 |   });
  189 | 
  190 |   test('should reset selected model and collapse component panel when category changes', async () => {
  191 |     // 1. Select the Database category
  192 |     await designConfigPage.categorySelector.click();
  193 |     await designConfigPage.databaseCategory.click();
  194 | 
  195 |     // 2. Select azure-db-for-mysql
  196 |     await designConfigPage.modelSelector.click();
  197 |     await designConfigPage.modelAzure.click();
  198 | 
  199 |     // 3. Verify the model component panel is visible
  200 |     await expect(designConfigPage.modelContainer).toBeVisible();
  201 | 
  202 |     // 4. Capture split layout dimensions for comparison
  203 |     const splitEditorBox = await designConfigPage.codeEditor.boundingBox();
  204 |     expect(splitEditorBox).not.toBeNull();
  205 | 
  206 |     // 5. Switch to Analytics
  207 |     await designConfigPage.categorySelector.click();
  208 |     await designConfigPage.analyticsCategory.click();
  209 | 
  210 |     // 6. Verify the previous model selection is cleared
  211 |     await expect(designConfigPage.modelSelector.locator('input')).toHaveValue('');
  212 |     await expect(designConfigPage.modelSelector).not.toHaveText(/Azure DB for MySQL/i);
  213 | 
  214 |     // 7. Verify the previous component panel disappears
  215 |     await expect(designConfigPage.modelContainer).toBeHidden();
  216 | 
  217 |     // 8. Verify the editor returns to full width
  218 |     await expect
  219 |       .poll(async () => {
  220 |         const fullEditorBox = await designConfigPage.codeEditor.boundingBox();
  221 |         return fullEditorBox?.width ?? 0;
  222 |       })
  223 |       .toBeGreaterThan(splitEditorBox!.width * 1.5);
  224 | 
  225 |     // 9. Round-trip: Switch back to Database
  226 |     await designConfigPage.categorySelector.click();
  227 |     await designConfigPage.databaseCategory.click();
  228 | 
  229 |     // 10. Verify model remains cleared and component panel remains hidden
  230 |     await expect(designConfigPage.modelSelector.locator('input')).toHaveValue('');
  231 |     await expect(designConfigPage.modelSelector).not.toHaveText(/Azure DB for MySQL/i);
  232 |     await expect(designConfigPage.modelContainer).toBeHidden();
  233 |   });
  234 | });
  235 | 
```