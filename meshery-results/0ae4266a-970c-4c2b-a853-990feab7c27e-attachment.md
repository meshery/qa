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
            - generic [ref=e53] [cursor=pointer]: Designs
          - generic [ref=e54]:
            - link "Telemetry Expand" [ref=e55] [cursor=pointer]:
              - /url: /telemetry
              - generic [ref=e56]:
                - img [ref=e58]
                - generic [ref=e62]: Telemetry
              - button "Expand" [ref=e63]
            - generic [ref=e65] [cursor=pointer]: Charts
            - generic [ref=e67] [cursor=pointer]: Metrics
          - generic [ref=e68]:
            - link "Performance Expand" [ref=e69] [cursor=pointer]:
              - /url: /performance
              - generic [ref=e70]:
                - img [ref=e72]
                - generic [ref=e98]: Performance
              - button "Expand" [ref=e99]
            - generic [ref=e101] [cursor=pointer]: Profiles
          - link "Extensions" [ref=e103] [cursor=pointer]:
            - /url: /extensions
            - generic [ref=e104]:
              - img [ref=e106]
              - generic [ref=e133]: Extensions
          - generic [ref=e134]:
            - separator [ref=e135]
            - button "Kanvas icon Kanvas" [ref=e137] [cursor=pointer]:
              - link "Kanvas icon Kanvas" [ref=e138]:
                - /url: /extension/meshmap
                - generic [ref=e140]:
                  - img "Kanvas icon" [ref=e142]
                  - generic [ref=e144]: Kanvas
          - separator [ref=e145]
        - generic [ref=e146]:
          - button "Toggle sidebar navigation" [expanded] [ref=e147] [cursor=pointer]:
            - img [ref=e149]
          - group [ref=e151]:
            - listitem [ref=e152]:
              - link [ref=e153] [cursor=pointer]:
                - /url: https://docs.meshery.io
                - img [ref=e155]
            - listitem [ref=e157]:
              - link [ref=e158] [cursor=pointer]:
                - /url: https://slack.meshery.io
                - img [ref=e160]
            - listitem [ref=e169]:
              - link [ref=e170] [cursor=pointer]:
                - /url: https://discuss.meshery.io
                - img [ref=e172]
            - listitem [ref=e174]:
              - link [ref=e175] [cursor=pointer]:
                - /url: https://github.com/meshery/meshery/issues/new/choose
                - img [ref=e177]
          - listitem [ref=e179]:
            - generic [ref=e180]:
              - text: undefined
              - link [ref=e182] [cursor=pointer]:
                - /url: https://docs.meshery.io/project/releases/undefined
                - img [ref=e183]
              - generic [ref=e185]:
                - text: Update available
                - link [ref=e186] [cursor=pointer]:
                  - /url: https://docs.meshery.io/project/releases/v1.0.88
                  - img [ref=e187]
    - generic [ref=e189]:
      - banner [ref=e190]:
        - generic [ref=e192]:
          - generic [ref=e194]:
            - button [ref=e196] [cursor=pointer]:
              - img [ref=e197]
            - text: /
            - button [ref=e206] [cursor=pointer]:
              - img [ref=e207]
            - group [ref=e211]:
              - generic [ref=e216]:
                - combobox [ref=e217] [cursor=pointer]:
                  - generic [ref=e218]: My Workspace
                - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                - img
                - group
            - heading "Configure Design" [level=5] [ref=e219]
          - generic [ref=e221]:
            - button "contexts" [ref=e224] [cursor=pointer]:
              - generic [ref=e225]:
                - img [ref=e226]
                - generic [ref=e227]: "616"
            - button [ref=e230] [cursor=pointer]:
              - generic [ref=e231]:
                - img [ref=e232]
                - generic [ref=e235]: 99+
            - button [ref=e239] [cursor=pointer]:
              - img [ref=e241]
            - button [ref=e243] [cursor=pointer]:
              - img [ref=e244]
      - generic [ref=e246]:
        - main [ref=e247]:
          - button [ref=e248] [cursor=pointer]:
            - img [ref=e249]
          - generic [ref=e252]:
            - generic [ref=e253]:
              - generic [ref=e255]:
                - generic [ref=e256]: Select Category
                - generic [ref=e257]:
                  - combobox "Select Category" [ref=e258] [cursor=pointer]: Database
                  - textbox: Database
                  - img
              - generic [ref=e260]:
                - generic [ref=e261]: Select Model
                - generic [ref=e262]:
                  - combobox "Select Model" [active] [ref=e263] [cursor=pointer]: Azure DB for MySQL
                  - textbox: azure-db-for-mysql
                  - img
            - generic [ref=e264]:
              - generic [ref=e265]: Design Name
              - textbox "Design Name" [ref=e267]: Sample Design
            - button "Save" [ref=e269] [cursor=pointer]:
              - img [ref=e270]
            - button "Update" [ref=e274] [cursor=pointer]:
              - img [ref=e275]
            - button "Delete" [ref=e279] [cursor=pointer]:
              - img [ref=e280]
          - generic [ref=e283]:
            - heading "Flexible Server" [level=3] [ref=e288]:
              - button "Flexible Server" [ref=e289] [cursor=pointer]:
                - paragraph [ref=e291]: Flexible Server
                - img [ref=e293]
            - generic [ref=e301]:
              - generic [ref=e303]:
                - generic [ref=e304]: "1"
                - generic [ref=e305]: "2"
                - generic [ref=e306]: "3"
                - generic [ref=e307]: "4"
              - textbox [ref=e312]:
                - generic [ref=e313]: "name: Sample Design"
                - generic [ref=e314]: "schemaVersion: designs.meshery.io/v1beta1"
                - generic [ref=e315]: "components: []"
        - contentinfo [ref=e317]:
          - paragraph [ref=e318]:
            - generic [ref=e319] [cursor=pointer]:
              - text: Built with
              - img [ref=e320]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e327]:
          - img [ref=e328]
          - paragraph [ref=e331]: Meshery Broker controller unavailable
          - group [ref=e333]:
            - button "Open" [ref=e334] [cursor=pointer]:
              - img [ref=e335]
            - button "Close" [ref=e339] [cursor=pointer]:
              - img [ref=e340]
        - generic [ref=e347]:
          - img [ref=e348]
          - paragraph [ref=e351]: MeshSync data handler broker is nil
          - group [ref=e353]:
            - button "Open" [ref=e354] [cursor=pointer]:
              - img [ref=e355]
            - button "Close" [ref=e359] [cursor=pointer]:
              - img [ref=e360]
        - generic [ref=e367]:
          - img [ref=e368]
          - paragraph [ref=e371]: Meshery Broker controller unavailable
          - group [ref=e373]:
            - button "Open" [ref=e374] [cursor=pointer]:
              - img [ref=e375]
            - button "Close" [ref=e379] [cursor=pointer]:
              - img [ref=e380]
        - generic [ref=e387]:
          - img [ref=e388]
          - paragraph [ref=e391]: MeshSync data handler broker is nil
          - group [ref=e393]:
            - button "Open" [ref=e394] [cursor=pointer]:
              - img [ref=e395]
            - button "Close" [ref=e399] [cursor=pointer]:
              - img [ref=e400]
        - generic [ref=e407]:
          - img [ref=e408]
          - paragraph [ref=e411]: Meshery Broker controller unavailable
          - group [ref=e413]:
            - button "Open" [ref=e414] [cursor=pointer]:
              - img [ref=e415]
            - button "Close" [ref=e419] [cursor=pointer]:
              - img [ref=e420]
        - generic [ref=e427]:
          - img [ref=e428]
          - paragraph [ref=e431]: MeshSync data handler broker is nil
          - group [ref=e433]:
            - button "Open" [ref=e434] [cursor=pointer]:
              - img [ref=e435]
            - button "Close" [ref=e439] [cursor=pointer]:
              - img [ref=e440]
        - generic [ref=e447]:
          - img [ref=e448]
          - paragraph [ref=e451]: Meshery Broker controller unavailable
          - group [ref=e453]:
            - button "Open" [ref=e454] [cursor=pointer]:
              - img [ref=e455]
            - button "Close" [ref=e459] [cursor=pointer]:
              - img [ref=e460]
        - generic [ref=e467]:
          - img [ref=e468]
          - paragraph [ref=e471]: MeshSync data handler broker is nil
          - group [ref=e473]:
            - button "Open" [ref=e474] [cursor=pointer]:
              - img [ref=e475]
            - button "Close" [ref=e479] [cursor=pointer]:
              - img [ref=e480]
        - generic [ref=e487]:
          - img [ref=e488]
          - paragraph [ref=e491]: Meshery Broker controller unavailable
          - group [ref=e493]:
            - button "Open" [ref=e494] [cursor=pointer]:
              - img [ref=e495]
            - button "Close" [ref=e499] [cursor=pointer]:
              - img [ref=e500]
        - generic [ref=e507]:
          - img [ref=e508]
          - paragraph [ref=e511]: MeshSync data handler broker is nil
          - group [ref=e513]:
            - button "Open" [ref=e514] [cursor=pointer]:
              - img [ref=e515]
            - button "Close" [ref=e519] [cursor=pointer]:
              - img [ref=e520]
  - alert [ref=e523]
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