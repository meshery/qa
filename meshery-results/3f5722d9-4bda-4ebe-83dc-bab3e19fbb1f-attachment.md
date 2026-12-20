# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: controllers-config.spec.ts >> Operator, MeshSync & Broker Settings >> Return a field to Inherit and it leaves the stored document
- Location: tests/e2e/controllers-config.spec.ts:254:7

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: page.waitForResponse: Test timeout of 180000ms exceeded.
```

```
Error: locator.click: Test timeout of 180000ms exceeded.
Call log:
  - waiting for getByTestId('controllers-config-save')
    - locator resolved to <button disabled tabindex="-1" type="button" data-testid="controllers-config-save" class="MuiButtonBase-root Mui-disabled MuiButton-root MuiButton-contained MuiButton-sizeMedium MuiButton-colorPrimary css-1lxaiob">Save defaults</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is not enabled
    - retrying click action
      - waiting 100ms
    337 × waiting for element to be visible, enabled and stable
        - element is not enabled
      - retrying click action
        - waiting 500ms

```

# Test source

```ts
  163 |  * Kubernetes connections known to this server. The per-connection layer is a row
  164 |  * in the connections table, so cases that exercise it need a registered
  165 |  * connection but not a reachable cluster - a connection in any state carries an
  166 |  * override. Only the propagation case additionally requires `connected`.
  167 |  */
  168 | export async function kubernetesConnections(
  169 |   request: APIRequestContext,
  170 | ): Promise<KubernetesConnection[]> {
  171 |   const response = await request.get(`${CONNECTIONS_API}?page=0&pagesize=100`);
  172 |   if (response.status() !== 200) return [];
  173 |   const body = await response.json();
  174 |   const connections: Record<string, string>[] = body?.connections ?? [];
  175 |   return connections
  176 |     .filter((connection) => connection.kind === 'kubernetes')
  177 |     .map((connection) => ({
  178 |       id: connection.id,
  179 |       name: connection.name,
  180 |       status: connection.status,
  181 |     }));
  182 | }
  183 | 
  184 | // --- Locating controls in the rendered editor -------------------------------
  185 | //
  186 | // Field labels are Typography (a bare `<p>`), not `<label for>`, so they cannot
  187 | // be reached through getByLabel. Each label sits in a Box next to its control
  188 | // inside one grid item, and every field of a section shares one grid container -
  189 | // which is what tells the MeshSync "Replicas" field from the Broker one without
  190 | // depending on DOM order.
  191 | 
  192 | /** Quote a label for use as an XPath string literal. */
  193 | const xpathLiteral = (value: string): string => `"${value}"`;
  194 | 
  195 | export const fieldByLabel = (page: Page, label: string): Locator =>
  196 |   page.locator(`xpath=//p[normalize-space(text())=${xpathLiteral(label)}]/../..`);
  197 | 
  198 | /** The grid container holding every field of the section `uniqueLabel` is in. */
  199 | const sectionGrid = (page: Page, uniqueLabel: string): Locator =>
  200 |   fieldByLabel(page, uniqueLabel).locator('xpath=..');
  201 | 
  202 | export const fieldIn = (grid: Locator, label: string): Locator =>
  203 |   grid.locator(`xpath=.//p[normalize-space(text())=${xpathLiteral(label)}]/../..`);
  204 | 
  205 | export const operatorGrid = (page: Page) => sectionGrid(page, 'Operator version');
  206 | export const meshsyncGrid = (page: Page) => sectionGrid(page, 'MeshSync version');
  207 | export const brokerGrid = (page: Page) => sectionGrid(page, 'Broker version');
  208 | 
  209 | /** Pick an option from a Sistent/MUI select by its exact visible text. */
  210 | export async function chooseOption(page: Page, control: Locator, option: string): Promise<void> {
  211 |   await control.click();
  212 |   await page.getByRole('option', { name: option, exact: true }).click();
  213 |   // The listbox is a portal that intercepts pointer events until it unmounts.
  214 |   await expect(page.getByRole('listbox')).toHaveCount(0);
  215 | }
  216 | 
  217 | /** Wait for the server-wide defaults GET that hydrates the editor. */
  218 | export const waitForDefaultsLoad = (page: Page) =>
  219 |   page.waitForResponse(
  220 |     (response) =>
  221 |       response.request().method() === 'GET' &&
  222 |       response.url().includes(SYSTEM_CONFIG_API) &&
  223 |       response.status() === 200,
  224 |   );
  225 | 
  226 | /** Wait for the save PUT the editor issues. */
  227 | const waitForDefaultsSave = (page: Page) =>
  228 |   page.waitForResponse(
  229 |     (response) =>
  230 |       response.request().method() === 'PUT' && response.url().includes(SYSTEM_CONFIG_API),
  231 |   );
  232 | 
  233 | /** Deep-link straight to Settings -> Operator, MeshSync & Broker. */
  234 | export async function openControllersSettings(page: Page): Promise<void> {
  235 |   const loaded = waitForDefaultsLoad(page);
  236 |   await page.goto('/settings?settingsCategory=Controllers', { waitUntil: 'domcontentloaded' });
  237 |   await expect(
  238 |     page.getByRole('heading', { name: 'Meshery Operator, MeshSync & Broker' }),
  239 |   ).toBeVisible();
  240 |   await loaded;
  241 |   // The mode banner is the first thing the form renders, so its presence means
  242 |   // the editor is mounted with a resolved governing mode rather than mid-hydration.
  243 |   await expect(page.getByTestId('controllers-config-mode-banner')).toBeVisible();
  244 | }
  245 | 
  246 | /**
  247 |  * Save the editor and return the document the server stored.
  248 |  *
  249 |  * The save does not settle when the PUT resolves. `useControllersConfigDraft`
  250 |  * clears `dirty` at that point, which re-seeds the draft from the RTK query
  251 |  * cache - still holding the pre-save document - and the editor briefly shows
  252 |  * every field back on Inherit. The mutation invalidates
  253 |  * `Meshery_Controllers_Configuration_controllers`, so the refetch that follows
  254 |  * is what puts the saved values back on the form. Editing before it lands edits
  255 |  * a form that is about to be overwritten, and a `fill('')` into an already-blank
  256 |  * control then produces no change event at all - leaving the Save button
  257 |  * disabled with nothing to explain why. Waiting for the refetch is the real
  258 |  * settle point.
  259 |  */
  260 | export async function saveDefaults(page: Page): Promise<ConfigDoc> {
  261 |   const saved = waitForDefaultsSave(page);
  262 |   const resettled = waitForDefaultsLoad(page);
> 263 |   await page.getByTestId('controllers-config-save').click();
      |                                                     ^ Error: locator.click: Test timeout of 180000ms exceeded.
  264 |   const response = await saved;
  265 |   expect(
  266 |     response.status(),
  267 |     `save PUT returned ${response.status()} ${response.statusText()} - body: ${await response.text()}`,
  268 |   ).toBe(200);
  269 |   // A test that saves more than once accumulates success toasts, and the
  270 |   // previous one need not have dismissed before the next arrives. An unscoped
  271 |   // getByText then matches both and fails on strict mode - not because the save
  272 |   // did not succeed, but because it succeeded twice. Assert the first match:
  273 |   // the presence of the confirmation is the signal, not its cardinality.
  274 |   await expect(
  275 |     page.getByText('Server-wide controllers configuration defaults saved').first(),
  276 |   ).toBeVisible();
  277 |   await resettled;
  278 |   return response.json();
  279 | }
  280 | 
```