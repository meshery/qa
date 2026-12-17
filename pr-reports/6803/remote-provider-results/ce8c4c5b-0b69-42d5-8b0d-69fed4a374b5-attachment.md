# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: github-design-source-remap.spec.ts >> Change a design's GitHub source >> TC-017-036 from Imported designs: repository and branch, file, review, then change and refresh
- Location: e2e/github-design-source-remap.spec.ts:253:7

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: locator.click: Test timeout of 60000ms exceeded.
Call log:
  - waiting for getByRole('region', { name: 'Change design source' }).getByRole('button', { name: 'Expand deploy' })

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
          - generic [ref=e63] [cursor=pointer]
    - generic [ref=e67]:
      - heading [level=1] [ref=e68]: Integrations
      - tablist [ref=e71]:
        - tab [ref=e72] [cursor=pointer]: Overview
        - tab [disabled] [ref=e78]: Workspaces
        - tab [disabled] [ref=e84]: Environment
        - tab [selected] [ref=e90] [cursor=pointer]: Integrations
    - generic [ref=e129]:
      - generic [ref=e132]:
        - generic [ref=e135]:
          - paragraph [ref=e138]:
            - paragraph [ref=e141]: GitHub
          - generic [ref=e142]:
            - generic [ref=e143]: App Definition and Development
            - button [ref=e147] [cursor=pointer]:
              - paragraph [ref=e148]: "0"
              - paragraph [ref=e149]: Connections
          - button [ref=e152] [cursor=pointer]: CONNECT
        - generic [ref=e155]:
          - paragraph [ref=e158]: Description
          - generic [ref=e159]: GitOps your infrastructure with GitHub. Connect GitHub and selectively import your existing Helm Charts, Docker Compose applications, and Kubernetes manifests. Visually configure and customize your cloud native infrastructure. Save and share your design patterns to GitHub using either public or private repositories.
      - generic [ref=e163]:
        - generic [ref=e166]:
          - paragraph [ref=e169]:
            - paragraph [ref=e172]: Google Drive
          - generic [ref=e173]:
            - generic [ref=e174]: Storage
            - button [ref=e178] [cursor=pointer]:
              - paragraph [ref=e179]: "0"
              - paragraph [ref=e180]: Connections
          - button [ref=e183] [cursor=pointer]: CONNECT
        - generic [ref=e186]:
          - paragraph [ref=e189]: Description
          - generic [ref=e190]: Connect a Google account so Cloud can use files you choose in Google Drive. Access is limited to the files you select or create through the integration (drive.file). Disconnect at any time from the connections list.
      - generic [ref=e194]:
        - generic [ref=e197]:
          - paragraph [ref=e200]:
            - paragraph [ref=e203]: Meshery
          - generic [ref=e204]:
            - generic [ref=e205]:
              - generic [ref=e206]: Provisioning
              - generic [ref=e207]: Orchestration & Management
            - button [ref=e210] [cursor=pointer]:
              - paragraph [ref=e211]: "0"
              - paragraph [ref=e212]: Connections
          - generic [ref=e214]:
            - button [disabled]: CONNECT
        - generic [ref=e217]:
          - paragraph [ref=e220]: Description
          - generic [ref=e221]: Connect your Meshery server as connection and mange all your meshery servers running in your organization.
      - generic [ref=e225]:
        - generic [ref=e228]:
          - paragraph [ref=e231]:
            - paragraph [ref=e234]: Kubernetes
          - generic [ref=e235]:
            - generic [ref=e236]: Orchestration & Management
            - button [ref=e240] [cursor=pointer]:
              - paragraph [ref=e241]: "0"
              - paragraph [ref=e242]: Connections
          - generic [ref=e244]:
            - button [disabled]: CONNECT
        - generic [ref=e247]:
          - paragraph [ref=e250]: Description
          - generic [ref=e252]:
            - text: Connect your Kubernetes clusters to manage and visualize them collaboratively with Meshery. Check out
            - link [ref=e253] [cursor=pointer]:
              - /url: https://docs.meshery.io/installation/kubernetes
              - text: Quick Start with Kubernetes
            - text: .
      - generic [ref=e256]:
        - generic [ref=e259]:
          - paragraph [ref=e262]:
            - paragraph [ref=e265]: Prometheus
          - generic [ref=e266]:
            - generic [ref=e267]:
              - generic [ref=e268]: Analytics
              - generic [ref=e269]: Observability and Analysis
            - button [ref=e272] [cursor=pointer]:
              - paragraph [ref=e273]: "0"
              - paragraph [ref=e274]: Connections
          - generic [ref=e276]:
            - button [disabled]: CONNECT
        - generic [ref=e279]:
          - paragraph [ref=e282]: Description
          - generic [ref=e284]:
            - text: Connect Prometheus here or through the Meshery dashboard and manage performance reports, including performance test results, node resource metrics etc. Check out
            - link [ref=e285] [cursor=pointer]:
              - /url: https://docs.meshery.io/guides/performance-management/meshery-metrics
              - text: Using Metrics in Meshery
            - text: to learn more about how to connect Prometheus with Meshery.
      - generic [ref=e288]:
        - generic [ref=e290]:
          - generic [ref=e291]:
            - paragraph [ref=e294]:
              - paragraph [ref=e298]: Grafana
            - generic [ref=e299]:
              - generic [ref=e300]: Observability and Analysis
              - button [ref=e304] [cursor=pointer]:
                - paragraph [ref=e305]: "0"
                - paragraph [ref=e306]: Connections
            - generic [ref=e308]:
              - button [disabled]: CONNECT
          - generic [ref=e309]: Coming Soon
        - paragraph [ref=e315]: Description
      - generic [ref=e318]:
        - generic [ref=e320]:
          - generic [ref=e321]:
            - paragraph [ref=e324]:
              - paragraph [ref=e327]: Helm
            - generic [ref=e328]:
              - generic [ref=e329]:
                - generic [ref=e330]: App Definition and Development
                - generic [ref=e331]: Provisioning
              - button [ref=e334] [cursor=pointer]:
                - paragraph [ref=e335]: "0"
                - paragraph [ref=e336]: Connections
            - generic [ref=e338]:
              - button [disabled]: CONNECT
          - generic [ref=e339]: Coming Soon
        - paragraph [ref=e345]: Description
    - navigation [ref=e346]:
      - heading [level=6] [ref=e348]:
        - text: Active Users
        - paragraph [ref=e349]: (0)
    - button [ref=e352] [cursor=pointer]: Feedback
    - generic [ref=e354]:
      - generic [ref=e355]:
        - paragraph [ref=e360]: Feedback
        - generic [ref=e367] [cursor=pointer]
      - generic [ref=e372]:
        - generic [ref=e373]:
          - button [ref=e374] [cursor=pointer]:
            - paragraph [ref=e378]: Issue
          - button [ref=e379] [cursor=pointer]:
            - paragraph [ref=e387]: Suggestion
          - button [ref=e388] [cursor=pointer]:
            - paragraph [ref=e395]: Meet Request
        - textbox [ref=e397]:
          - /placeholder: I’m having an issue with...
      - generic [ref=e399]:
        - generic [ref=e400]:
          - checkbox [ref=e402] [cursor=pointer]
          - paragraph [ref=e405]: We may email you for more information or updates
        - button [disabled]: Send
  - alert [ref=e406]
  - dialog [ref=e410]:
    - heading [level=6] [ref=e412]:
      - heading [level=5] [ref=e413]: GitHub Connections
    - generic [ref=e417]:
      - grid [ref=e419]:
        - caption [ref=e420]
        - rowgroup [ref=e421]:
          - row [ref=e422]:
            - columnheader [ref=e423]:
              - checkbox [ref=e426] [cursor=pointer]
            - columnheader [ref=e429]:
              - button [ref=e431] [cursor=pointer]:
                - generic [ref=e432]: Name
            - columnheader [ref=e434]:
              - button [ref=e436] [cursor=pointer]:
                - generic [ref=e437]: id
            - columnheader [ref=e439]:
              - button [ref=e441] [cursor=pointer]:
                - generic [ref=e442]: Kind
            - columnheader [ref=e444]:
              - button [ref=e446] [cursor=pointer]:
                - generic [ref=e447]: Created At
            - columnheader [ref=e449]:
              - button [ref=e451] [cursor=pointer]:
                - generic [ref=e452]: Updated At
            - columnheader [ref=e454]:
              - button [ref=e456] [cursor=pointer]:
                - generic [ref=e457]: Status
            - columnheader [ref=e459]:
              - generic [ref=e460]: Actions
        - rowgroup [ref=e461]:
          - row [ref=e462] [cursor=pointer]:
            - gridcell [ref=e463]:
              - checkbox [ref=e466]
            - gridcell [ref=e469]:
              - generic [ref=e470]: GitHub App
            - gridcell [ref=e475]:
              - paragraph [ref=e478]: gh-conn-1
            - gridcell [ref=e482]:
              - generic [ref=e483]: github
            - gridcell [ref=e484]
            - gridcell [ref=e485]
            - gridcell [ref=e486]:
              - generic [ref=e489]:
                - combobox [disabled] [ref=e490]:
                  - generic [ref=e491]: connected
                - textbox [disabled] [aria-hidden]: connected
            - gridcell [ref=e495]:
              - generic [ref=e499]:
                - generic:
                  - button [disabled]
          - gridcell [ref=e503]:
            - generic [ref=e506]:
              - generic [ref=e508]:
                - paragraph [ref=e509]: installationId
                - paragraph [ref=e510]: "9911"
              - generic [ref=e511]:
                - heading [level=5] [ref=e512]: snapshotPaths
                - list [ref=e513]:
                  - listitem [ref=e514]:
                    - generic [ref=e516]:
                      - paragraph [ref=e517]: octo-org/platform
                      - paragraph [ref=e518]: deploy/app.yaml
            - region [ref=e519]:
              - heading [level=3] [ref=e520]: Imported designs
              - generic [ref=e521]:
                - grid [ref=e523]:
                  - caption [ref=e524]
                  - rowgroup [ref=e525]:
                    - row [ref=e526]:
                      - columnheader [ref=e527]:
                        - generic [ref=e528]: Design
                      - columnheader [ref=e529]:
                        - generic [ref=e530]: Type
                      - columnheader [ref=e531]:
                        - generic [ref=e532]: Source
                      - columnheader [ref=e533]:
                        - generic [ref=e534]: Last updated
                      - columnheader [ref=e535]:
                        - generic [ref=e536]: Actions
                  - rowgroup [ref=e537]:
                    - row [ref=e538]:
                      - gridcell [ref=e539]:
                        - paragraph [ref=e541]: values.yaml
                      - gridcell [ref=e542]:
                        - generic [ref=e543]: Kubernetes Manifest
                      - gridcell [ref=e544]:
                        - generic [ref=e546]:
                          - link [ref=e548] [cursor=pointer]:
                            - /url: https://github.com/octo-org/sample-repo/blob/HEAD/k8s/values.yaml
                            - generic [ref=e551]: octo-org/sample-repo · k8s/values.yaml
                          - generic [ref=e552]: Branch moved
                      - gridcell [ref=e554]:
                        - generic [ref=e555]: 2 months ago
                      - gridcell [ref=e557]:
                        - generic [ref=e559] [cursor=pointer]:
                          - button [ref=e560]
                          - button [ref=e563]
                          - button [ref=e567]
                          - button [ref=e570]
                - table [ref=e573]:
                  - rowgroup [ref=e574]:
                    - row [ref=e575]:
                      - cell [ref=e576]:
                        - generic [ref=e579]:
                          - paragraph [ref=e580]: "Rows per page:"
                          - generic [ref=e581]:
                            - combobox [ref=e582] [cursor=pointer]: "10"
                            - textbox [aria-hidden]: "10"
                          - paragraph [ref=e583]: 1-1 of 1
                          - generic [ref=e584]:
                            - button [disabled]
                            - button [disabled]
      - table [ref=e586]:
        - rowgroup [ref=e587]:
          - row [ref=e588]:
            - cell [ref=e589]:
              - generic [ref=e592]:
                - paragraph [ref=e593]: "Rows per page:"
                - generic [ref=e594]:
                  - combobox [ref=e595] [cursor=pointer]: "10"
                  - textbox [aria-hidden]: "10"
                - paragraph [ref=e596]: 1-1 of 1
                - generic [ref=e597]:
                  - button [disabled]
                  - button [disabled]
  - dialog [ref=e601]:
    - generic [ref=e602]:
      - generic [ref=e603]: Change the source of "values.yaml"
      - button [ref=e605] [cursor=pointer]
    - region "Change design source" [ref=e610]:
      - list [ref=e612]:
        - listitem [ref=e613]:
          - generic [ref=e620]:
            - generic [ref=e621]: Connection
            - generic [ref=e622]: ", completed"
        - listitem [ref=e623]:
          - generic [ref=e632]:
            - generic [ref=e633]: Repository
            - generic [ref=e634]: and branch
            - generic [ref=e635]: ", completed"
        - listitem [ref=e636]:
          - generic [ref=e639]: Source file
        - listitem [ref=e647]:
          - generic [ref=e650]: Review
      - generic [ref=e660]:
        - generic [ref=e661]: Choose the file in octo-org/platform at release/v2.
        - tree "Files in octo-org/platform" [ref=e664]:
          - treeitem "deploy" [level=1] [ref=e665]
        - generic [ref=e672]:
          - generic [ref=e673]:
            - button "Cancel" [ref=e674] [cursor=pointer]
            - button "Back" [ref=e675] [cursor=pointer]
          - generic [ref=e676]:
            - button "Next" [disabled]
```

# Test source

```ts
  139 |       };
  140 |     }
  141 |     if (method === "GET" && url.pathname === "/api/integrations/github/scan") {
  142 |       const key = `${url.searchParams.get("name")}@${url.searchParams.get("ref") ?? ""}`;
  143 |       const page = Number(url.searchParams.get("page") ?? "0");
  144 |       return {
  145 |         status: 200,
  146 |         contentType: "application/json",
  147 |         body: page === 0 ? (trees[key] ?? []) : []
  148 |       };
  149 |     }
  150 |     if (
  151 |       method === "PATCH" &&
  152 |       url.pathname === `/api/content/patterns/${githubDesign.id}/source`
  153 |     ) {
  154 |       const body = JSON.parse(request.postData() ?? "{}") as Record<string, unknown>;
  155 |       recorded.remaps.push(body);
  156 |       if (options.remapStatus) {
  157 |         return {
  158 |           status: options.remapStatus,
  159 |           contentType: "application/json",
  160 |           body: options.remapError ?? {}
  161 |         };
  162 |       }
  163 |       return {
  164 |         status: 200,
  165 |         contentType: "application/json",
  166 |         body: {
  167 |           ...githubDesign,
  168 |           location: {
  169 |             type: "github",
  170 |             host: body.host,
  171 |             path: body.path,
  172 |             branch: body.ref ?? ""
  173 |           }
  174 |         }
  175 |       };
  176 |     }
  177 |     if (
  178 |       method === "POST" &&
  179 |       url.pathname === `/api/content/patterns/refresh/${githubDesign.id}`
  180 |     ) {
  181 |       recorded.refreshes.push(githubDesign.id);
  182 |       return { status: 200, contentType: "application/json", body: githubDesign };
  183 |     }
  184 |     return undefined;
  185 |   }
  186 | ];
  187 | 
  188 | const snapshotConnection = githubConnectionFixture({
  189 |   snapshotPaths: [{ "octo-org/platform": "deploy/app.yaml" }]
  190 | });
  191 | 
  192 | const openInventory = async (page: Page, extra: ApiHandler[]) => {
  193 |   await mockApi(page, [
  194 |     ...extra,
  195 |     ...createGithubWizardHandlers({ repositories, importedDesigns: [githubDesign] }),
  196 |     ...createSharedShellHandlers({
  197 |       user: authenticatedUser,
  198 |       organizations: [organization]
  199 |     }),
  200 |     ...createConnectionsHandlers({ connections: [snapshotConnection] }),
  201 |     ...createAuthenticatedShellHandlers({
  202 |       orgId: "org-1",
  203 |       keys: [viewConnectionsKey, importDesignKey]
  204 |     }),
  205 |     ...createFallbackHandlers()
  206 |   ]);
  207 |   await page.goto("/spaces/integrations?kind=github");
  208 |   await page
  209 |     .getByRole("gridcell", { name: /GitHub App/ })
  210 |     .first()
  211 |     .click();
  212 |   const inventory = page.getByTestId("github-imported-designs");
  213 |   await expect(inventory).toBeVisible();
  214 |   return inventory;
  215 | };
  216 | 
  217 | // The change-source wizard, by its region name: the integrations page keeps
  218 | // its own GitHub Connections dialog open underneath it.
  219 | const changeSourceModal = (page: Page) =>
  220 |   page.getByRole("region", { name: "Change design source" });
  221 | 
  222 | const wizardStep = (page: Page, id: string) =>
  223 |   page.getByTestId(`github-wizard-step-${id}`);
  224 | 
  225 | /** From an open modal on the repository step to the review step. */
  226 | const chooseNewSource = async (page: Page) => {
  227 |   const dialog = changeSourceModal(page);
  228 |   await dialog.getByRole("combobox", { name: "Repository" }).click();
  229 |   await page.getByRole("option", { name: "octo-org/platform" }).click();
  230 |   await dialog.getByRole("combobox", { name: "Branch or tag" }).click();
  231 |   await page.getByRole("option", { name: "release/v2" }).click();
  232 |   await page.screenshot({ path: shot("TC-017-036-2-repository-and-branch") });
  233 |   await dialog.getByTestId("github-wizard-primary").click();
  234 | 
  235 |   await expect(wizardStep(page, "file")).toHaveAttribute("data-state", "active");
  236 |   await expect(
  237 |     dialog.getByText("Choose the file in octo-org/platform at release/v2.")
  238 |   ).toBeVisible();
> 239 |   await dialog.getByRole("button", { name: "Expand deploy" }).click();
      |                                                               ^ Error: locator.click: Test timeout of 60000ms exceeded.
  240 |   await expect(dialog.getByText("README.md")).toHaveCount(0); // not an importable format
  241 |   await dialog.getByRole("checkbox", { name: "db.yaml" }).check();
  242 |   await expect(dialog.getByTestId("github-wizard-primary")).toBeEnabled();
  243 |   await page.screenshot({ path: shot("TC-017-036-3-file") });
  244 |   await dialog.getByTestId("github-wizard-primary").click();
  245 |   await expect(wizardStep(page, "review")).toHaveAttribute("data-state", "active");
  246 | };
  247 | 
  248 | test.describe("Change a design's GitHub source", () => {
  249 |   test.beforeEach(async ({ page }) => {
  250 |     await page.setViewportSize({ width: 1440, height: 900 });
  251 |   });
  252 | 
  253 |   test("TC-017-036 from Imported designs: repository and branch, file, review, then change and refresh", async ({
  254 |     page
  255 |   }) => {
  256 |     const pageErrors = collectPageErrors(page);
  257 |     const recorded: Recorded = { remaps: [], refreshes: [] };
  258 |     const inventory = await openInventory(page, sourceHandlers(recorded));
  259 | 
  260 |     await inventory
  261 |       .getByRole("button", { name: "Change the source of values.yaml" })
  262 |       .click();
  263 |     const dialog = changeSourceModal(page);
  264 |     await expect(page.getByText('Change the source of "values.yaml"')).toBeVisible();
  265 |     // The inventory names the connection, so its step opens completed.
  266 |     await expect(wizardStep(page, "connection")).toHaveAttribute(
  267 |       "data-state",
  268 |       "completed"
  269 |     );
  270 |     await expect(wizardStep(page, "repository")).toHaveAttribute("data-state", "active");
  271 |     // The design's current source is pre-filled.
  272 |     await expect(dialog.getByRole("combobox", { name: "Repository" })).toHaveText(
  273 |       "octo-org/sample-repo"
  274 |     );
  275 |     await expect(dialog.getByRole("combobox", { name: "Branch or tag" })).toHaveValue(
  276 |       "master"
  277 |     );
  278 |     await page.screenshot({ path: shot("TC-017-036-1-opens-on-repository") });
  279 | 
  280 |     await chooseNewSource(page);
  281 | 
  282 |     // Current and new source side by side, row by row.
  283 |     await expect(dialog.getByTestId("new-source")).toHaveText([
  284 |       "octo-org/platform",
  285 |       "release/v2",
  286 |       "deploy/db.yaml"
  287 |     ]);
  288 |     await expect(dialog.getByTestId("current-source")).toHaveText([
  289 |       "octo-org/sample-repo",
  290 |       "Default branch",
  291 |       "k8s/values.yaml"
  292 |     ]);
  293 |     await expect(
  294 |       dialog.getByRole("checkbox", { name: /Replace the design's content/ })
  295 |     ).toBeChecked();
  296 |     const notice = dialog.getByTestId("snapshot-path-notice");
  297 |     await expect(notice).toBeVisible();
  298 |     await expect(notice).toContainText("deploy/app.yaml");
  299 |     await page.screenshot({ path: shot("TC-017-036-4-review") });
  300 | 
  301 |     await dialog.getByTestId("github-wizard-primary").click();
  302 |     await expect(
  303 |       page.getByText('Changed the source of "values.yaml" and refreshed it')
  304 |     ).toBeVisible();
  305 |     await expect(dialog).toHaveCount(0);
  306 |     expect(recorded.remaps).toEqual([
  307 |       {
  308 |         connectionId: "gh-conn-1",
  309 |         host: "github.com/octo-org/platform",
  310 |         path: "deploy/db.yaml",
  311 |         ref: "release/v2"
  312 |       }
  313 |     ]);
  314 |     expect(recorded.refreshes).toEqual([githubDesign.id]);
  315 |     expect(pageErrors).toEqual([]);
  316 |   });
  317 | 
  318 |   test("TC-017-037 clearing the refresh changes only where the design points", async ({
  319 |     page
  320 |   }) => {
  321 |     const recorded: Recorded = { remaps: [], refreshes: [] };
  322 |     const inventory = await openInventory(page, sourceHandlers(recorded));
  323 |     await inventory
  324 |       .getByRole("button", { name: "Change the source of values.yaml" })
  325 |       .click();
  326 |     await chooseNewSource(page);
  327 | 
  328 |     const dialog = changeSourceModal(page);
  329 |     await dialog
  330 |       .getByRole("checkbox", { name: /Replace the design's content/ })
  331 |       .uncheck();
  332 |     await dialog.getByTestId("github-wizard-primary").click();
  333 |     await expect(
  334 |       page.getByText('Changed the source of "values.yaml"', { exact: true })
  335 |     ).toBeVisible();
  336 |     expect(recorded.remaps).toHaveLength(1);
  337 |     expect(recorded.refreshes).toEqual([]);
  338 |   });
  339 | 
```