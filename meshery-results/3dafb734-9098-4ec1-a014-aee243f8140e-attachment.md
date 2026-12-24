# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: connections.spec.ts >> Connection Management Tests >> Transition a Kubernetes connection between lifecycle states
- Location: tests/e2e/connections.spec.ts:278:7

# Error details

```
Error: Required-in-CI precondition failed: No connected Kubernetes cluster found to transition.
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
            - link "Lifecycle Collapse" [ref=e23] [cursor=pointer]:
              - /url: /management/connections
              - generic [ref=e24]:
                - img [ref=e26]
                - generic [ref=e29]: Lifecycle
              - button "Collapse" [expanded] [ref=e30]
            - list [ref=e34]:
              - button "Connections" [ref=e36] [cursor=pointer]:
                - generic [ref=e37]:
                  - img [ref=e39]
                  - generic [ref=e74]: Connections
              - button "Credentials" [ref=e76] [cursor=pointer]:
                - generic [ref=e77]:
                  - img [ref=e79]
                  - generic [ref=e83]: Credentials
              - button "Environments" [ref=e85] [cursor=pointer]:
                - generic [ref=e86]:
                  - img [ref=e88]
                  - generic [ref=e94]: Environments
              - button "Workspaces" [ref=e96] [cursor=pointer]:
                - generic [ref=e97]:
                  - img [ref=e99]
                  - generic [ref=e103]: Workspaces
              - button "Adapters" [ref=e105] [cursor=pointer]:
                - generic [ref=e106]:
                  - img [ref=e108]
                  - generic [ref=e121]: Adapters
          - generic [ref=e122]:
            - link "Configuration Expand" [ref=e123] [cursor=pointer]:
              - /url: /configuration/designs
              - generic [ref=e124]:
                - img [ref=e126]
                - generic [ref=e131]: Configuration
              - button "Expand" [ref=e132]
            - generic [ref=e134] [cursor=pointer]: Designs
          - generic [ref=e135]:
            - link "Telemetry Expand" [ref=e136] [cursor=pointer]:
              - /url: /telemetry
              - generic [ref=e137]:
                - img [ref=e139]
                - generic [ref=e143]: Telemetry
              - button "Expand" [ref=e144]
            - generic [ref=e146] [cursor=pointer]: Charts
            - generic [ref=e148] [cursor=pointer]: Metrics
          - generic [ref=e149]:
            - link "Performance Expand" [ref=e150] [cursor=pointer]:
              - /url: /performance
              - generic [ref=e151]:
                - img [ref=e153]
                - generic [ref=e179]: Performance
              - button "Expand" [ref=e180]
            - generic [ref=e182] [cursor=pointer]: Profiles
          - link "Extensions" [ref=e184] [cursor=pointer]:
            - /url: /extensions
            - generic [ref=e185]:
              - img [ref=e187]
              - generic [ref=e214]: Extensions
          - generic [ref=e215]:
            - separator [ref=e216]
            - button "Kanvas icon Kanvas" [ref=e218] [cursor=pointer]:
              - link "Kanvas icon Kanvas" [ref=e219]:
                - /url: /extension/meshmap
                - generic [ref=e221]:
                  - img "Kanvas icon" [ref=e223]
                  - generic [ref=e225]: Kanvas
          - separator [ref=e226]
        - generic [ref=e227]:
          - button "Toggle sidebar navigation" [expanded] [ref=e228] [cursor=pointer]:
            - img [ref=e230]
          - group [ref=e232]:
            - listitem [ref=e233]:
              - link [ref=e234] [cursor=pointer]:
                - /url: https://docs.meshery.io
                - img [ref=e236]
            - listitem [ref=e238]:
              - link [ref=e239] [cursor=pointer]:
                - /url: https://slack.meshery.io
                - img [ref=e241]
            - listitem [ref=e250]:
              - link [ref=e251] [cursor=pointer]:
                - /url: https://discuss.meshery.io
                - img [ref=e253]
            - listitem [ref=e255]:
              - link [ref=e256] [cursor=pointer]:
                - /url: https://github.com/meshery/meshery/issues/new/choose
                - img [ref=e258]
          - listitem [ref=e260]:
            - generic [ref=e261]:
              - text: undefined
              - link [ref=e263] [cursor=pointer]:
                - /url: https://docs.meshery.io/project/releases/undefined
                - img [ref=e264]
              - generic [ref=e266]:
                - text: Update available
                - link [ref=e267] [cursor=pointer]:
                  - /url: https://docs.meshery.io/project/releases/v1.0.88
                  - img [ref=e268]
    - generic [ref=e270]:
      - banner [ref=e271]:
        - generic [ref=e273]:
          - generic [ref=e275]:
            - button [ref=e277] [cursor=pointer]:
              - img [ref=e278]
            - text: /
            - button [ref=e287] [cursor=pointer]:
              - img [ref=e288]
            - group [ref=e292]:
              - generic [ref=e297]:
                - combobox [ref=e298] [cursor=pointer]:
                  - generic [ref=e299]: My Workspace
                - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                - img
                - group
            - heading "Connections" [level=5] [ref=e300]
          - generic [ref=e302]:
            - button "contexts" [ref=e305] [cursor=pointer]:
              - generic [ref=e306]:
                - img [ref=e307]
                - generic [ref=e308]: "74"
            - button [ref=e311] [cursor=pointer]:
              - generic [ref=e312]:
                - img [ref=e313]
                - generic [ref=e316]: 99+
            - button [ref=e320] [cursor=pointer]:
              - img [ref=e322]
            - button [ref=e324] [cursor=pointer]:
              - img [ref=e325]
      - generic [ref=e327]:
        - main [ref=e328]:
          - generic [ref=e329]:
            - tablist [ref=e333]:
              - tab "Connections" [selected] [ref=e334] [cursor=pointer]:
                - generic [ref=e335]:
                  - generic [ref=e336]: Connections
                  - img [ref=e337]
              - tab "MeshSync" [ref=e371] [cursor=pointer]:
                - generic [ref=e372]:
                  - generic [ref=e373]: MeshSync
                  - img [ref=e374]
                  - img [ref=e385]
            - generic [ref=e388]:
              - button "Create Connection" [ref=e391] [cursor=pointer]:
                - img [ref=e392]
                - paragraph [ref=e395]: Create Connection
              - generic [ref=e397]:
                - generic [ref=e400]:
                  - textbox "Search Connections..." [active] [ref=e403]: kind-kind-cluster
                  - button [ref=e405] [cursor=pointer]:
                    - img [ref=e406]
                - generic [ref=e409]:
                  - button [ref=e413] [cursor=pointer]:
                    - img [ref=e414]
                  - button [ref=e419] [cursor=pointer]:
                    - img [ref=e420]
            - generic [ref=e422]:
              - grid [ref=e424]:
                - caption [ref=e425]
                - rowgroup [ref=e426]:
                  - row "Name Environments Kind Category Discovered At Status Actions" [ref=e427]:
                    - columnheader [ref=e428]:
                      - generic [ref=e430] [cursor=pointer]:
                        - checkbox [ref=e431]
                        - img [ref=e432]
                    - columnheader "Name" [ref=e434]:
                      - generic [ref=e435]:
                        - generic [ref=e436]:
                          - paragraph [ref=e437]: Name
                          - button [ref=e439] [cursor=pointer]:
                            - img [ref=e440]
                        - button [ref=e442] [cursor=pointer]:
                          - img [ref=e443]
                    - columnheader "Environments" [ref=e445]:
                      - generic [ref=e447]:
                        - paragraph [ref=e448]: Environments
                        - button [ref=e450] [cursor=pointer]:
                          - img [ref=e451]
                    - columnheader "Kind" [ref=e453]:
                      - generic [ref=e454]:
                        - generic [ref=e455]:
                          - paragraph [ref=e456]: Kind
                          - button [ref=e458] [cursor=pointer]:
                            - img [ref=e459]
                        - button [ref=e461] [cursor=pointer]:
                          - img [ref=e462]
                    - columnheader "Category" [ref=e464]:
                      - generic [ref=e465]:
                        - generic [ref=e466]:
                          - paragraph [ref=e467]: Category
                          - button [ref=e469] [cursor=pointer]:
                            - img [ref=e470]
                        - button [ref=e472] [cursor=pointer]:
                          - img [ref=e473]
                    - columnheader "Discovered At" [ref=e475]:
                      - generic [ref=e476]:
                        - generic [ref=e477]:
                          - paragraph [ref=e478]: Discovered At
                          - button [ref=e480] [cursor=pointer]:
                            - img [ref=e481]
                        - button [ref=e483] [cursor=pointer]:
                          - img [ref=e484]
                    - columnheader "Status" [ref=e486]:
                      - generic [ref=e487]:
                        - generic [ref=e488]:
                          - paragraph [ref=e489]: Status
                          - button [ref=e491] [cursor=pointer]:
                            - img [ref=e492]
                        - button [ref=e494] [cursor=pointer]:
                          - img [ref=e495]
                    - columnheader "Actions" [ref=e497]
                - rowgroup [ref=e498]:
                  - row "kind-kind-cluster Type a name to create and assign an environment Select or create... kubernetes platform a few seconds ago more" [ref=e499] [cursor=pointer]:
                    - gridcell [ref=e500]:
                      - generic [ref=e502]:
                        - checkbox [ref=e503]
                        - img [ref=e504]
                    - gridcell "kind-kind-cluster" [ref=e506]:
                      - generic [ref=e507]:
                        - button "kind-kind-cluster" [ref=e509]:
                          - img [ref=e513]
                          - generic [ref=e515]: kind-kind-cluster
                          - img [ref=e516]
                        - button [ref=e519]:
                          - img [ref=e520]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e522]:
                      - generic [ref=e525]:
                        - generic [ref=e526]: Type a name to create and assign an environment
                        - generic [ref=e527]:
                          - log [ref=e529]
                          - generic [ref=e530]:
                            - generic [ref=e531]:
                              - generic [ref=e532]: Select or create...
                              - combobox [ref=e534]
                            - img [ref=e538]
                    - gridcell "kubernetes" [ref=e540]:
                      - generic [ref=e541]: kubernetes
                    - gridcell "platform" [ref=e542]:
                      - generic [ref=e543]: platform
                    - gridcell "a few seconds ago" [ref=e544]:
                      - generic [ref=e546]: a few seconds ago
                    - gridcell [ref=e547]:
                      - generic [ref=e550]:
                        - combobox "Connection status" [ref=e551]:
                          - generic [ref=e552]:
                            - img [ref=e553]
                            - generic [ref=e555]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e556]:
                      - button "more" [ref=e559]:
                        - img [ref=e560]
                  - row "controllers-config-e2e Type a name to create and assign an environment Select or create... kubernetes platform 2 hours ago more" [ref=e562] [cursor=pointer]:
                    - gridcell [ref=e563]:
                      - generic [ref=e565]:
                        - checkbox [ref=e566]
                        - img [ref=e567]
                    - gridcell "controllers-config-e2e" [ref=e569]:
                      - generic [ref=e570]:
                        - button "controllers-config-e2e" [ref=e572]:
                          - img [ref=e576]
                          - generic [ref=e578]: controllers-config-e2e
                          - img [ref=e579]
                        - button [ref=e582]:
                          - img [ref=e583]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e585]:
                      - generic [ref=e588]:
                        - generic [ref=e589]: Type a name to create and assign an environment
                        - generic [ref=e590]:
                          - log [ref=e592]
                          - generic [ref=e593]:
                            - generic [ref=e594]:
                              - generic [ref=e595]: Select or create...
                              - combobox [ref=e597]
                            - img [ref=e601]
                    - gridcell "kubernetes" [ref=e603]:
                      - generic [ref=e604]: kubernetes
                    - gridcell "platform" [ref=e605]:
                      - generic [ref=e606]: platform
                    - gridcell "2 hours ago" [ref=e607]:
                      - generic [ref=e609]: 2 hours ago
                    - gridcell [ref=e610]:
                      - generic [ref=e613]:
                        - combobox "Connection status" [ref=e614]:
                          - generic [ref=e615]:
                            - img [ref=e616]
                            - generic [ref=e618]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e619]:
                      - button "more" [ref=e622]:
                        - img [ref=e623]
                  - row "kind-kind-cluster Type a name to create and assign an environment Select or create... kubernetes platform 2 months ago more" [ref=e625] [cursor=pointer]:
                    - gridcell [ref=e626]:
                      - generic [ref=e628]:
                        - checkbox [ref=e629]
                        - img [ref=e630]
                    - gridcell "kind-kind-cluster" [ref=e632]:
                      - generic [ref=e633]:
                        - button "kind-kind-cluster" [ref=e635]:
                          - img [ref=e639]
                          - generic [ref=e641]: kind-kind-cluster
                          - img [ref=e642]
                        - button [ref=e645]:
                          - img [ref=e646]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e648]:
                      - generic [ref=e651]:
                        - generic [ref=e652]: Type a name to create and assign an environment
                        - generic [ref=e653]:
                          - log [ref=e655]
                          - generic [ref=e656]:
                            - generic [ref=e657]:
                              - generic [ref=e658]: Select or create...
                              - combobox [ref=e660]
                            - img [ref=e664]
                    - gridcell "kubernetes" [ref=e666]:
                      - generic [ref=e667]: kubernetes
                    - gridcell "platform" [ref=e668]:
                      - generic [ref=e669]: platform
                    - gridcell "2 months ago" [ref=e670]:
                      - generic [ref=e672]: 2 months ago
                    - gridcell [ref=e673]:
                      - generic [ref=e676]:
                        - combobox "Connection status" [ref=e677]:
                          - generic [ref=e678]:
                            - img [ref=e679]
                            - generic [ref=e681]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e682]:
                      - button "more" [ref=e685]:
                        - img [ref=e686]
              - table [ref=e688]:
                - rowgroup [ref=e689]:
                  - 'row "Rows per page: 1-3 of 3 Previous Page Next Page" [ref=e690]':
                    - 'cell "Rows per page: 1-3 of 3 Previous Page Next Page" [ref=e691]':
                      - generic [ref=e694]:
                        - paragraph [ref=e695]: "Rows per page:"
                        - generic [ref=e696]:
                          - combobox "Rows per page:" [ref=e697] [cursor=pointer]: "10"
                          - textbox: "10"
                          - img
                        - paragraph [ref=e698]: 1-3 of 3
                        - generic [ref=e699]:
                          - button "Previous Page" [disabled]:
                            - img
                          - button "Next Page" [disabled]:
                            - img
        - contentinfo [ref=e701]:
          - paragraph [ref=e702]:
            - generic [ref=e703] [cursor=pointer]:
              - text: Built with
              - img [ref=e704]
              - text: by the Meshery Community
  - alert [ref=e707]: Connections | Meshery
```

# Test source

```ts
  1  | import { test } from '../fixtures/project';
  2  | 
  3  | /**
  4  |  * Report a failed precondition for a `@required-in-ci` test.
  5  |  *
  6  |  * In CI the precondition is provisioned by the job (Kind cluster, host
  7  |  * kubeconfig, running server), so failing to meet it is a broken flow and
  8  |  * the test must fail, not skip itself green. Locally the same precondition
  9  |  * may legitimately be absent - no cluster on a contributor's machine - so
  10 |  * the test self-skips there instead of blocking the run.
  11 |  *
  12 |  * Call this instead of `test.skip(true, reason)` at every precondition
  13 |  * check in a required-in-CI test, then return. In CI it throws; locally
  14 |  * `test.skip` throws Playwright's skip signal. Either way the lines after
  15 |  * the call do not run.
  16 |  */
  17 | export function requirePrecondition(reason: string): never {
  18 |   if (process.env.CI) {
> 19 |     throw new Error(`Required-in-CI precondition failed: ${reason}`);
     |           ^ Error: Required-in-CI precondition failed: No connected Kubernetes cluster found to transition.
  20 |   }
  21 |   test.skip(true, reason);
  22 |   // test.skip(true, ...) always throws the skip signal; this only satisfies
  23 |   // the `never` return type if that ever changes.
  24 |   throw new Error(reason);
  25 | }
  26 | 
```