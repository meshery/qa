# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: logout.spec.ts >> Logout Page Tests >> Logout from current user session
- Location: tests/e2e/logout.spec.ts:12:7

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: page.waitForRequest: Test timeout of 60000ms exceeded.
=========================== logs ===========================
waiting for request "/user/logout"
============================================================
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
            - heading "Dashboard" [level=5] [ref=e221]
          - generic [ref=e223]:
            - button "contexts" [ref=e226] [cursor=pointer]:
              - generic [ref=e227]:
                - img [ref=e228]
                - generic [ref=e229]: "528"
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
          - button "Edit" [ref=e252] [cursor=pointer]:
            - generic [ref=e253]: Edit
            - img [ref=e255]
          - tablist [ref=e260]:
            - tab "Overview" [selected] [ref=e261] [cursor=pointer]:
              - img [ref=e262]
              - text: Overview
            - tab "Node Node" [ref=e287] [cursor=pointer]:
              - img "Node" [ref=e288]
              - text: Node
            - tab "Namespace Namespace" [ref=e289] [cursor=pointer]:
              - img "Namespace" [ref=e290]
              - text: Namespace
            - tab "Deployment Workload" [ref=e291] [cursor=pointer]:
              - img "Deployment" [ref=e292]
              - text: Workload
            - tab "ConfigMap Configuration" [ref=e293] [cursor=pointer]:
              - img "ConfigMap" [ref=e294]
              - text: Configuration
            - tab "Service Network" [ref=e295] [cursor=pointer]:
              - img "Service" [ref=e296]
              - text: Network
            - tab "ClusterRole Security" [ref=e297] [cursor=pointer]:
              - img "ClusterRole" [ref=e298]
              - text: Security
            - tab "PersistentVolume Storage" [ref=e299] [cursor=pointer]:
              - img "PersistentVolume" [ref=e300]
              - text: Storage
            - tab "CustomResourceDefinition CRDS" [ref=e301] [cursor=pointer]:
              - img "CustomResourceDefinition" [ref=e302]
              - text: CRDS
          - tabpanel [ref=e304]:
            - generic [ref=e309]:
              - generic [ref=e311]:
                - generic [ref=e312]:
                  - heading "Cluster Resource Overview" [level=6] [ref=e313]
                  - generic [ref=e314]:
                    - generic [ref=e315]:
                      - combobox "Group by" [ref=e316] [cursor=pointer]: All Resources
                      - textbox: all
                      - img
                    - button "Sort by count" [ref=e317] [cursor=pointer]:
                      - img [ref=e318]
                - generic [ref=e320]:
                  - heading "No workloads found in your cluster(s)." [level=5] [ref=e321]
                  - button "Connect Clusters" [ref=e322] [cursor=pointer]:
                    - img [ref=e323]
                    - text: Connect Clusters
              - generic [ref=e327]:
                - generic [ref=e328]:
                  - img [ref=e329]
                  - generic [ref=e332]: GETTING STARTED
                - generic [ref=e333]:
                  - paragraph [ref=e334]: New here? Follow along these guided tasks to help you get the most of your account.
                  - paragraph [ref=e335]:
                    - generic [ref=e338]: 0%
                  - button "Start" [ref=e340] [cursor=pointer]
              - generic [ref=e344]:
                - generic [ref=e345]:
                  - img [ref=e346]
                  - heading "HELP CENTER" [level=6] [ref=e350]
                - list [ref=e352]:
                  - listitem [ref=e353]:
                    - img [ref=e355]
                    - link "Meshery Docs" [ref=e364] [cursor=pointer]:
                      - /url: https://docs.meshery.io
                    - superscript [ref=e365]:
                      - img [ref=e366]
                  - listitem [ref=e368]:
                    - img [ref=e370]
                    - link "GitHub Issues" [ref=e379] [cursor=pointer]:
                      - /url: https://github.com/meshery/meshery/issues
                    - superscript [ref=e380]:
                      - img [ref=e381]
                  - listitem [ref=e383]:
                    - img [ref=e385]
                    - link "Support Request" [ref=e394] [cursor=pointer]:
                      - /url: https://cloud.meshery.io/support
                    - superscript [ref=e395]:
                      - img [ref=e396]
                  - listitem [ref=e398]:
                    - img [ref=e400]
                    - link "Discussion Forum" [ref=e409] [cursor=pointer]:
                      - /url: https://discuss.meshery.io/
                    - superscript [ref=e410]:
                      - img [ref=e411]
                  - listitem [ref=e413]:
                    - img [ref=e415]
                    - link "Slack" [ref=e424] [cursor=pointer]:
                      - /url: https://slack.meshery.io
                    - superscript [ref=e425]:
                      - img [ref=e426]
              - generic [ref=e431]:
                - generic [ref=e432]:
                  - generic [ref=e433]:
                    - img [ref=e434]
                    - heading "MY RECENT DESIGNS" [level=6] [ref=e443]
                  - button "Sort by" [ref=e444] [cursor=pointer]:
                    - img [ref=e445]
                - list [ref=e448]:
                  - listitem [ref=e449]:
                    - img [ref=e451]
                    - link "nginx.yaml" [ref=e460] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=23b86353-f03e-46e2-b410-b933b5ac8dcb
                    - generic "Fri, Jan 1, 2027 3:41 PM" [ref=e462]:
                      - paragraph [ref=e463]: 19 minutes ago
                  - listitem [ref=e464]:
                    - img [ref=e466]
                    - link "nginx.yaml" [ref=e475] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=43a36f67-fba6-4389-9d0f-cfcee932a6f6
                    - generic "Fri, Jan 1, 2027 3:41 PM" [ref=e477]:
                      - paragraph [ref=e478]: 19 minutes ago
                  - listitem [ref=e479]:
                    - img [ref=e481]
                    - link "nginx.yaml" [ref=e490] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=f8088c6c-0254-456e-96de-7965365a7dab
                    - generic "Fri, Jan 1, 2027 3:41 PM" [ref=e492]:
                      - paragraph [ref=e493]: 19 minutes ago
                  - listitem [ref=e494]:
                    - img [ref=e496]
                    - link "nginx.yaml" [ref=e505] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=52904326-a02e-48dc-85d7-746f14144574
                    - generic "Fri, Jan 1, 2027 3:40 PM" [ref=e507]:
                      - paragraph [ref=e508]: 20 minutes ago
                  - listitem [ref=e509]:
                    - img [ref=e511]
                    - link "nginx.yaml" [ref=e520] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=8040c931-3f63-4674-bdee-94066a824317
                    - generic "Fri, Jan 1, 2027 3:40 PM" [ref=e522]:
                      - paragraph [ref=e523]: 20 minutes ago
                  - listitem [ref=e524]:
                    - img [ref=e526]
                    - link "nginx.yaml" [ref=e535] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=69c8fe16-56d8-437e-8e91-5cf1082b1918
                    - generic "Fri, Jan 1, 2027 3:40 PM" [ref=e537]:
                      - paragraph [ref=e538]: 20 minutes ago
                  - listitem [ref=e539]:
                    - img [ref=e541]
                    - link "nginx.yaml" [ref=e550] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=5a107608-a42a-484b-af30-9459986f135f
                    - generic "Fri, Jan 1, 2027 3:19 PM" [ref=e552]:
                      - paragraph [ref=e553]: 41 minutes ago
                - generic [ref=e554]:
                  - link "See All Designs" [ref=e555] [cursor=pointer]:
                    - /url: https://cloud.meshery.io/catalog/content/my-designs
                  - button [ref=e556] [cursor=pointer]:
                    - img [ref=e557]
              - generic [ref=e560]:
                - generic [ref=e561]:
                  - generic [ref=e562]:
                    - img [ref=e563]
                    - heading "WORKSPACE ACTIVITY" [level=6] [ref=e567]
                  - generic [ref=e568]:
                    - combobox [ref=e569] [cursor=pointer]: My Workspace
                    - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                    - img
                - paragraph [ref=e570]: No activities found for this workspace.
                - link "All Workspaces" [ref=e572] [cursor=pointer]:
                  - /url: /management/workspaces
              - link "KUBERNETES CLUSTER STATUS" [ref=e574] [cursor=pointer]:
                - /url: /management/connections
                - generic [ref=e575]:
                  - generic [ref=e576]:
                    - generic [ref=e577]:
                      - img [ref=e578]
                      - heading "KUBERNETES CLUSTER STATUS" [level=6] [ref=e581]
                    - img [ref=e584]
                  - img [ref=e588]:
                    - generic [ref=e591]:
                      - generic [ref=e592]: Clusters Status
                      - generic [ref=e593]:
                        - generic: "383"
                      - generic [ref=e596]:
                        - generic: "145"
                    - generic [ref=e599]:
                      - generic [ref=e600]:
                        - generic: not found
                      - generic [ref=e602]:
                        - generic: deleted
        - contentinfo [ref=e604]:
          - paragraph [ref=e605]:
            - generic [ref=e606] [cursor=pointer]:
              - text: Built with
              - img [ref=e607]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e614]:
          - img [ref=e615]
          - paragraph [ref=e618]: Meshery Broker controller unavailable
          - group [ref=e620]:
            - button "Open" [ref=e621] [cursor=pointer]:
              - img [ref=e622]
            - button "Close" [ref=e626] [cursor=pointer]:
              - img [ref=e627]
        - generic [ref=e634]:
          - img [ref=e635]
          - paragraph [ref=e638]: MeshSync data handler broker is nil
          - group [ref=e640]:
            - button "Open" [ref=e641] [cursor=pointer]:
              - img [ref=e642]
            - button "Close" [ref=e646] [cursor=pointer]:
              - img [ref=e647]
        - generic [ref=e654]:
          - img [ref=e655]
          - paragraph [ref=e658]: Meshery Broker controller unavailable
          - group [ref=e660]:
            - button "Open" [ref=e661] [cursor=pointer]:
              - img [ref=e662]
            - button "Close" [ref=e666] [cursor=pointer]:
              - img [ref=e667]
        - generic [ref=e674]:
          - img [ref=e675]
          - paragraph [ref=e678]: MeshSync data handler broker is nil
          - group [ref=e680]:
            - button "Open" [ref=e681] [cursor=pointer]:
              - img [ref=e682]
            - button "Close" [ref=e686] [cursor=pointer]:
              - img [ref=e687]
        - generic [ref=e694]:
          - img [ref=e695]
          - paragraph [ref=e698]: Meshery Broker controller unavailable
          - group [ref=e700]:
            - button "Open" [ref=e701] [cursor=pointer]:
              - img [ref=e702]
            - button "Close" [ref=e706] [cursor=pointer]:
              - img [ref=e707]
        - generic [ref=e714]:
          - img [ref=e715]
          - paragraph [ref=e718]: MeshSync data handler broker is nil
          - group [ref=e720]:
            - button "Open" [ref=e721] [cursor=pointer]:
              - img [ref=e722]
            - button "Close" [ref=e726] [cursor=pointer]:
              - img [ref=e727]
        - generic [ref=e734]:
          - img [ref=e735]
          - paragraph [ref=e738]: Meshery Broker controller unavailable
          - group [ref=e740]:
            - button "Open" [ref=e741] [cursor=pointer]:
              - img [ref=e742]
            - button "Close" [ref=e746] [cursor=pointer]:
              - img [ref=e747]
        - generic [ref=e754]:
          - img [ref=e755]
          - paragraph [ref=e758]: MeshSync data handler broker is nil
          - group [ref=e760]:
            - button "Open" [ref=e761] [cursor=pointer]:
              - img [ref=e762]
            - button "Close" [ref=e766] [cursor=pointer]:
              - img [ref=e767]
        - generic [ref=e774]:
          - img [ref=e775]
          - paragraph [ref=e778]: Meshery Broker controller unavailable
          - group [ref=e780]:
            - button "Open" [ref=e781] [cursor=pointer]:
              - img [ref=e782]
            - button "Close" [ref=e786] [cursor=pointer]:
              - img [ref=e787]
        - generic [ref=e794]:
          - img [ref=e795]
          - paragraph [ref=e798]: MeshSync data handler broker is nil
          - group [ref=e800]:
            - button "Open" [ref=e801] [cursor=pointer]:
              - img [ref=e802]
            - button "Close" [ref=e806] [cursor=pointer]:
              - img [ref=e807]
  - alert [ref=e810]
```

# Test source

```ts
  1  | import { expect, test } from '@playwright/test';
  2  | import { DashboardPage } from './pages/DashboardPage';
  3  | 
  4  | test.describe('Logout Page Tests', () => {
  5  |   let dashboardPage: DashboardPage;
  6  | 
  7  |   test.beforeEach(async ({ page }) => {
  8  |     dashboardPage = new DashboardPage(page);
  9  |     await dashboardPage.navigateToDashboard();
  10 |   });
  11 | 
  12 |   test('Logout from current user session', async ({ page }) => {
  13 |     await page.route('/user/logout', async (route) => {
  14 |       await route.fulfill({
  15 |         status: 302,
  16 |         headers: {
  17 |           Location: '/provider',
  18 |         },
  19 |       });
  20 |     });
  21 | 
> 22 |     const waitForLogoutRequest = page.waitForRequest('/user/logout');
     |                                       ^ Error: page.waitForRequest: Test timeout of 60000ms exceeded.
  23 | 
  24 |     await dashboardPage.navigateToLogout();
  25 | 
  26 |     const request = await waitForLogoutRequest;
  27 |     expect(request.url()).toContain('/user/logout');
  28 | 
  29 |     await page.waitForURL('/provider');
  30 |     expect(page.url()).toContain(`/provider`);
  31 |   });
  32 | });
  33 | 
```