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
                - generic [ref=e229]: "569"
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
                - list [ref=e320]:
                  - listitem:
                    - generic [ref=e323]:
                      - img "APIService"
                      - heading "21" [level=6] [ref=e324]
                  - listitem:
                    - generic [ref=e327]:
                      - img "ClusterRole"
                      - heading "72" [level=6] [ref=e328]
                  - listitem:
                    - generic [ref=e331]:
                      - img "ConfigMap"
                      - heading "13" [level=6] [ref=e332]
                  - listitem:
                    - generic [ref=e335]:
                      - img "DaemonSet"
                      - heading "2" [level=6] [ref=e336]
                  - listitem:
                    - generic [ref=e339]:
                      - img "Deployment"
                      - heading "2" [level=6] [ref=e340]
                  - listitem:
                    - generic [ref=e343]:
                      - img "EndpointSlice"
                      - heading "2" [level=6] [ref=e344]
                  - listitem:
                    - generic [ref=e347]:
                      - img "Endpoints"
                      - heading "2" [level=6] [ref=e348]
                  - listitem:
                    - generic [ref=e351]:
                      - img "Namespace"
                      - heading "5" [level=6] [ref=e352]
                  - listitem:
                    - generic [ref=e355]:
                      - img "Node"
                      - heading "1" [level=6] [ref=e356]
                  - listitem:
                    - generic [ref=e359]:
                      - img "Pod"
                      - heading "9" [level=6] [ref=e360]
                  - listitem:
                    - generic [ref=e363]:
                      - img "ReplicaSet"
                      - heading "2" [level=6] [ref=e364]
                  - listitem:
                    - generic [ref=e367]:
                      - img "Secret"
                      - heading "1" [level=6] [ref=e368]
                  - listitem:
                    - generic [ref=e371]:
                      - img "Service"
                      - heading "2" [level=6] [ref=e372]
                  - listitem:
                    - generic [ref=e375]:
                      - img "StorageClass"
                      - heading "1" [level=6] [ref=e376]
              - generic [ref=e379]:
                - generic [ref=e380]:
                  - img [ref=e381]
                  - generic [ref=e384]: GETTING STARTED
                - generic [ref=e385]:
                  - paragraph [ref=e386]: New here? Follow along these guided tasks to help you get the most of your account.
                  - paragraph [ref=e387]:
                    - generic [ref=e390]: 0%
                  - button "Start" [ref=e392] [cursor=pointer]
              - generic [ref=e396]:
                - generic [ref=e397]:
                  - img [ref=e398]
                  - heading "HELP CENTER" [level=6] [ref=e402]
                - list [ref=e404]:
                  - listitem [ref=e405]:
                    - img [ref=e407]
                    - link "Meshery Docs" [ref=e416] [cursor=pointer]:
                      - /url: https://docs.meshery.io
                    - superscript [ref=e417]:
                      - img [ref=e418]
                  - listitem [ref=e420]:
                    - img [ref=e422]
                    - link "GitHub Issues" [ref=e431] [cursor=pointer]:
                      - /url: https://github.com/meshery/meshery/issues
                    - superscript [ref=e432]:
                      - img [ref=e433]
                  - listitem [ref=e435]:
                    - img [ref=e437]
                    - link "Support Request" [ref=e446] [cursor=pointer]:
                      - /url: https://cloud.meshery.io/support
                    - superscript [ref=e447]:
                      - img [ref=e448]
                  - listitem [ref=e450]:
                    - img [ref=e452]
                    - link "Discussion Forum" [ref=e461] [cursor=pointer]:
                      - /url: https://discuss.meshery.io/
                    - superscript [ref=e462]:
                      - img [ref=e463]
                  - listitem [ref=e465]:
                    - img [ref=e467]
                    - link "Slack" [ref=e476] [cursor=pointer]:
                      - /url: https://slack.meshery.io
                    - superscript [ref=e477]:
                      - img [ref=e478]
              - generic [ref=e483]:
                - generic [ref=e484]:
                  - generic [ref=e485]:
                    - img [ref=e486]
                    - heading "MY RECENT DESIGNS" [level=6] [ref=e495]
                  - button "Sort by" [ref=e496] [cursor=pointer]:
                    - img [ref=e497]
                - list [ref=e500]:
                  - listitem [ref=e501]:
                    - img [ref=e503]
                    - link "nginx.yaml" [ref=e512] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=e6614950-834d-49d7-9ecc-6fd822ca4838
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e514]:
                      - paragraph [ref=e515]: 8 hours ago
                  - listitem [ref=e516]:
                    - img [ref=e518]
                    - link "nginx.yaml" [ref=e527] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=d9cdd087-77cc-42eb-9e4f-10d9e080446e
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e529]:
                      - paragraph [ref=e530]: 8 hours ago
                  - listitem [ref=e531]:
                    - img [ref=e533]
                    - link "nginx.yaml" [ref=e542] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=b33b8710-176c-47f4-829d-dff7789b76f1
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e544]:
                      - paragraph [ref=e545]: 8 hours ago
                  - listitem [ref=e546]:
                    - img [ref=e548]
                    - link "nginx.yaml" [ref=e557] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=a24f30dd-cdba-4668-8737-623fa70c1544
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e559]:
                      - paragraph [ref=e560]: 8 hours ago
                  - listitem [ref=e561]:
                    - img [ref=e563]
                    - link "nginx.yaml" [ref=e572] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=e5de2a34-5b08-4418-adad-b04f4367d430
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e574]:
                      - paragraph [ref=e575]: 8 hours ago
                  - listitem [ref=e576]:
                    - img [ref=e578]
                    - link "nginx.yaml" [ref=e587] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=8c04a7b4-a7d2-41ed-879a-1d79c7a634e3
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e589]:
                      - paragraph [ref=e590]: 8 hours ago
                  - listitem [ref=e591]:
                    - img [ref=e593]
                    - link "nginx.yaml" [ref=e602] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=8099e1c9-4d18-4050-a187-7c1b46fd176a
                    - generic "Fri, Jan 1, 2027 7:47 PM" [ref=e604]:
                      - paragraph [ref=e605]: 9 hours ago
                - generic [ref=e606]:
                  - link "See All Designs" [ref=e607] [cursor=pointer]:
                    - /url: https://cloud.meshery.io/catalog/content/my-designs
                  - button [ref=e608] [cursor=pointer]:
                    - img [ref=e609]
              - generic [ref=e612]:
                - generic [ref=e613]:
                  - generic [ref=e614]:
                    - img [ref=e615]
                    - heading "WORKSPACE ACTIVITY" [level=6] [ref=e619]
                  - generic [ref=e620]:
                    - combobox [ref=e621] [cursor=pointer]: My Workspace
                    - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                    - img
                - paragraph [ref=e622]: No activities found for this workspace.
                - link "All Workspaces" [ref=e624] [cursor=pointer]:
                  - /url: /management/workspaces
              - link "KUBERNETES CLUSTER STATUS" [ref=e626] [cursor=pointer]:
                - /url: /management/connections
                - generic [ref=e627]:
                  - generic [ref=e628]:
                    - generic [ref=e629]:
                      - img [ref=e630]
                      - heading "KUBERNETES CLUSTER STATUS" [level=6] [ref=e633]
                    - img [ref=e636]
                  - img [ref=e640]:
                    - generic [ref=e643]:
                      - generic [ref=e644]: Clusters Status
                      - generic [ref=e648]:
                        - generic: "408"
                      - generic [ref=e651]:
                        - generic: "160"
                    - generic [ref=e654]:
                      - generic [ref=e655]:
                        - generic: connected
                      - generic [ref=e657]:
                        - generic: not found
                      - generic [ref=e659]:
                        - generic: deleted
        - contentinfo [ref=e661]:
          - paragraph [ref=e662]:
            - generic [ref=e663] [cursor=pointer]:
              - text: Built with
              - img [ref=e664]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e671]:
          - img [ref=e672]
          - paragraph [ref=e675]: Meshery Broker controller unavailable
          - group [ref=e677]:
            - button "Open" [ref=e678] [cursor=pointer]:
              - img [ref=e679]
            - button "Close" [ref=e683] [cursor=pointer]:
              - img [ref=e684]
        - generic [ref=e691]:
          - img [ref=e692]
          - paragraph [ref=e695]: Meshery Broker controller unavailable
          - group [ref=e697]:
            - button "Open" [ref=e698] [cursor=pointer]:
              - img [ref=e699]
            - button "Close" [ref=e703] [cursor=pointer]:
              - img [ref=e704]
        - generic [ref=e711]:
          - img [ref=e712]
          - paragraph [ref=e715]: Meshery Broker controller unavailable
          - group [ref=e717]:
            - button "Open" [ref=e718] [cursor=pointer]:
              - img [ref=e719]
            - button "Close" [ref=e723] [cursor=pointer]:
              - img [ref=e724]
        - generic [ref=e731]:
          - img [ref=e732]
          - paragraph [ref=e735]: Meshery Broker controller unavailable
          - group [ref=e737]:
            - button "Open" [ref=e738] [cursor=pointer]:
              - img [ref=e739]
            - button "Close" [ref=e743] [cursor=pointer]:
              - img [ref=e744]
        - generic [ref=e751]:
          - img [ref=e752]
          - paragraph [ref=e755]: Meshery Broker controller unavailable
          - group [ref=e757]:
            - button "Open" [ref=e758] [cursor=pointer]:
              - img [ref=e759]
            - button "Close" [ref=e763] [cursor=pointer]:
              - img [ref=e764]
        - generic [ref=e771]:
          - img [ref=e772]
          - paragraph [ref=e775]: Meshery Broker controller unavailable
          - group [ref=e777]:
            - button "Open" [ref=e778] [cursor=pointer]:
              - img [ref=e779]
            - button "Close" [ref=e783] [cursor=pointer]:
              - img [ref=e784]
        - generic [ref=e791]:
          - img [ref=e792]
          - paragraph [ref=e795]: Meshery Broker controller unavailable
          - group [ref=e797]:
            - button "Open" [ref=e798] [cursor=pointer]:
              - img [ref=e799]
            - button "Close" [ref=e803] [cursor=pointer]:
              - img [ref=e804]
        - generic [ref=e811]:
          - img [ref=e812]
          - paragraph [ref=e815]: Meshery Broker controller unavailable
          - group [ref=e817]:
            - button "Open" [ref=e818] [cursor=pointer]:
              - img [ref=e819]
            - button "Close" [ref=e823] [cursor=pointer]:
              - img [ref=e824]
        - generic [ref=e831]:
          - img [ref=e832]
          - paragraph [ref=e835]: MeshSync data handler broker is nil
          - group [ref=e837]:
            - button "Open" [ref=e838] [cursor=pointer]:
              - img [ref=e839]
            - button "Close" [ref=e843] [cursor=pointer]:
              - img [ref=e844]
        - generic [ref=e851]:
          - img [ref=e852]
          - paragraph [ref=e855]: Meshery Broker controller unavailable
          - group [ref=e857]:
            - button "Open" [ref=e858] [cursor=pointer]:
              - img [ref=e859]
            - button "Close" [ref=e863] [cursor=pointer]:
              - img [ref=e864]
        - generic [ref=e871]:
          - img [ref=e872]
          - paragraph [ref=e875]: MeshSync data handler broker is nil
          - group [ref=e877]:
            - button "Open" [ref=e878] [cursor=pointer]:
              - img [ref=e879]
            - button "Close" [ref=e883] [cursor=pointer]:
              - img [ref=e884]
        - generic [ref=e891]:
          - img [ref=e892]
          - paragraph [ref=e895]: Meshery Broker controller unavailable
          - group [ref=e897]:
            - button "Open" [ref=e898] [cursor=pointer]:
              - img [ref=e899]
            - button "Close" [ref=e903] [cursor=pointer]:
              - img [ref=e904]
        - generic [ref=e911]:
          - img [ref=e912]
          - paragraph [ref=e915]: MeshSync data handler broker is nil
          - group [ref=e917]:
            - button "Open" [ref=e918] [cursor=pointer]:
              - img [ref=e919]
            - button "Close" [ref=e923] [cursor=pointer]:
              - img [ref=e924]
        - generic [ref=e931]:
          - img [ref=e932]
          - paragraph [ref=e935]: Meshery Broker controller unavailable
          - group [ref=e937]:
            - button "Open" [ref=e938] [cursor=pointer]:
              - img [ref=e939]
            - button "Close" [ref=e943] [cursor=pointer]:
              - img [ref=e944]
        - generic [ref=e951]:
          - img [ref=e952]
          - paragraph [ref=e955]: MeshSync data handler broker is nil
          - group [ref=e957]:
            - button "Open" [ref=e958] [cursor=pointer]:
              - img [ref=e959]
            - button "Close" [ref=e963] [cursor=pointer]:
              - img [ref=e964]
        - generic [ref=e971]:
          - img [ref=e972]
          - paragraph [ref=e975]: Meshery Broker controller unavailable
          - group [ref=e977]:
            - button "Open" [ref=e978] [cursor=pointer]:
              - img [ref=e979]
            - button "Close" [ref=e983] [cursor=pointer]:
              - img [ref=e984]
        - generic [ref=e991]:
          - img [ref=e992]
          - paragraph [ref=e995]: MeshSync data handler broker is nil
          - group [ref=e997]:
            - button "Open" [ref=e998] [cursor=pointer]:
              - img [ref=e999]
            - button "Close" [ref=e1003] [cursor=pointer]:
              - img [ref=e1004]
        - generic [ref=e1011]:
          - img [ref=e1012]
          - paragraph [ref=e1015]: Meshery Broker controller unavailable
          - group [ref=e1017]:
            - button "Open" [ref=e1018] [cursor=pointer]:
              - img [ref=e1019]
            - button "Close" [ref=e1023] [cursor=pointer]:
              - img [ref=e1024]
  - alert [ref=e1027]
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