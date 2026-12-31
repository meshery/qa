# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: connections.spec.ts >> Connection Management Tests >> Transition a Kubernetes connection between lifecycle states
- Location: tests/e2e/connections.spec.ts:278:7

# Error details

```
Error: expect(locator).toHaveCount(expected) failed

Locator:  locator('tbody tr').filter({ has: getByText('kind-kind-cluster', { exact: true }) }).filter({ has: getByText('connected', { exact: true }) })
Expected: 1
Received: 2
Timeout:  60000ms

Call log:
  - Expect "toHaveCount" with timeout 60000ms
  - waiting for locator('tbody tr').filter({ has: getByText('kind-kind-cluster', { exact: true }) }).filter({ has: getByText('connected', { exact: true }) })
    122 × locator resolved to 2 elements
        - unexpected value "2"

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
            - generic [ref=e134] [cursor=pointer]: Catalog
            - generic [ref=e136] [cursor=pointer]: Designs
          - generic [ref=e137]:
            - link "Telemetry Expand" [ref=e138] [cursor=pointer]:
              - /url: /telemetry
              - generic [ref=e139]:
                - img [ref=e141]
                - generic [ref=e145]: Telemetry
              - button "Expand" [ref=e146]
            - generic [ref=e148] [cursor=pointer]: Charts
            - generic [ref=e150] [cursor=pointer]: Metrics
          - generic [ref=e151]:
            - link "Performance Expand" [ref=e152] [cursor=pointer]:
              - /url: /performance
              - generic [ref=e153]:
                - img [ref=e155]
                - generic [ref=e181]: Performance
              - button "Expand" [ref=e182]
            - generic [ref=e184] [cursor=pointer]: Profiles
          - link "Extensions" [ref=e186] [cursor=pointer]:
            - /url: /extensions
            - generic [ref=e187]:
              - img [ref=e189]
              - generic [ref=e216]: Extensions
          - generic [ref=e217]:
            - separator [ref=e218]
            - button "Kanvas icon Kanvas" [ref=e220] [cursor=pointer]:
              - link "Kanvas icon Kanvas" [ref=e221]:
                - /url: /extension/meshmap
                - generic [ref=e223]:
                  - img "Kanvas icon" [ref=e225]
                  - generic [ref=e227]: Kanvas
          - separator [ref=e228]
        - generic [ref=e229]:
          - button "Toggle sidebar navigation" [expanded] [ref=e230] [cursor=pointer]:
            - img [ref=e232]
          - group [ref=e234]:
            - listitem [ref=e235]:
              - link [ref=e236] [cursor=pointer]:
                - /url: https://docs.meshery.io
                - img [ref=e238]
            - listitem [ref=e240]:
              - link [ref=e241] [cursor=pointer]:
                - /url: https://slack.meshery.io
                - img [ref=e243]
            - listitem [ref=e252]:
              - link [ref=e253] [cursor=pointer]:
                - /url: https://discuss.meshery.io
                - img [ref=e255]
            - listitem [ref=e257]:
              - link [ref=e258] [cursor=pointer]:
                - /url: https://github.com/meshery/meshery/issues/new/choose
                - img [ref=e260]
          - listitem [ref=e262]:
            - generic [ref=e263]:
              - text: undefined
              - link [ref=e265] [cursor=pointer]:
                - /url: https://docs.meshery.io/project/releases/undefined
                - img [ref=e266]
              - generic [ref=e268]:
                - text: Update available
                - link [ref=e269] [cursor=pointer]:
                  - /url: https://docs.meshery.io/project/releases/v1.0.88
                  - img [ref=e270]
    - generic [ref=e272]:
      - banner [ref=e273]:
        - generic [ref=e275]:
          - generic [ref=e277]:
            - button [ref=e279] [cursor=pointer]:
              - img [ref=e280]
            - text: /
            - button [ref=e289] [cursor=pointer]:
              - img [ref=e290]
            - group [ref=e294]:
              - generic [ref=e299]:
                - combobox [ref=e300] [cursor=pointer]:
                  - generic [ref=e301]: My Workspace
                - textbox: 47e67b82-133f-4c4a-aaab-534e83afd8b5
                - img
                - group
            - heading "Connections" [level=5] [ref=e302]
          - generic [ref=e304]:
            - button "contexts" [ref=e307] [cursor=pointer]:
              - generic [ref=e308]:
                - img [ref=e309]
                - generic [ref=e310]: "492"
            - button [ref=e313] [cursor=pointer]:
              - generic [ref=e314]:
                - img [ref=e315]
                - generic [ref=e318]: 99+
            - button [ref=e322] [cursor=pointer]:
              - img [ref=e324]
            - button [ref=e326] [cursor=pointer]:
              - img [ref=e327]
      - generic [ref=e329]:
        - main [ref=e330]:
          - generic [ref=e331]:
            - tablist [ref=e335]:
              - tab "Connections" [selected] [ref=e336] [cursor=pointer]:
                - generic [ref=e337]:
                  - generic [ref=e338]: Connections
                  - img [ref=e339]
              - tab "MeshSync" [ref=e373] [cursor=pointer]:
                - generic [ref=e374]:
                  - generic [ref=e375]: MeshSync
                  - img [ref=e376]
                  - img [ref=e387]
            - generic [ref=e390]:
              - button "Create Connection" [ref=e393] [cursor=pointer]:
                - img [ref=e394]
                - paragraph [ref=e397]: Create Connection
              - generic [ref=e399]:
                - generic [ref=e402]:
                  - textbox "Search Connections..." [active] [ref=e405]: kind-kind-cluster
                  - button [ref=e407] [cursor=pointer]:
                    - img [ref=e408]
                - generic [ref=e411]:
                  - button [ref=e415] [cursor=pointer]:
                    - img [ref=e416]
                  - button [ref=e421] [cursor=pointer]:
                    - img [ref=e422]
            - generic [ref=e424]:
              - grid [ref=e426]:
                - caption [ref=e427]
                - rowgroup [ref=e428]:
                  - row "Name Learn more about Name Environments Learn more about Environments Kind Learn more about Kind Category Learn more about Category Discovered At Learn more about Discovered At Status Learn more about Status Actions" [ref=e429]:
                    - columnheader [ref=e430]:
                      - generic [ref=e432] [cursor=pointer]:
                        - checkbox [ref=e433]
                        - img [ref=e434]
                    - columnheader "Name Learn more about Name" [ref=e436]:
                      - generic [ref=e437]:
                        - generic [ref=e438]:
                          - paragraph [ref=e439]: Name
                          - button "Learn more about Name" [ref=e441] [cursor=pointer]:
                            - img [ref=e442]
                        - button [ref=e444] [cursor=pointer]:
                          - img [ref=e445]
                    - columnheader "Environments Learn more about Environments" [ref=e447]:
                      - generic [ref=e449]:
                        - paragraph [ref=e450]: Environments
                        - button "Learn more about Environments" [ref=e452] [cursor=pointer]:
                          - img [ref=e453]
                    - columnheader "Kind Learn more about Kind" [ref=e455]:
                      - generic [ref=e456]:
                        - generic [ref=e457]:
                          - paragraph [ref=e458]: Kind
                          - button "Learn more about Kind" [ref=e460] [cursor=pointer]:
                            - img [ref=e461]
                        - button [ref=e463] [cursor=pointer]:
                          - img [ref=e464]
                    - columnheader "Category Learn more about Category" [ref=e466]:
                      - generic [ref=e467]:
                        - generic [ref=e468]:
                          - paragraph [ref=e469]: Category
                          - button "Learn more about Category" [ref=e471] [cursor=pointer]:
                            - img [ref=e472]
                        - button [ref=e474] [cursor=pointer]:
                          - img [ref=e475]
                    - columnheader "Discovered At Learn more about Discovered At" [ref=e477]:
                      - generic [ref=e478]:
                        - generic [ref=e479]:
                          - paragraph [ref=e480]: Discovered At
                          - button "Learn more about Discovered At" [ref=e482] [cursor=pointer]:
                            - img [ref=e483]
                        - button [ref=e485] [cursor=pointer]:
                          - img [ref=e486]
                    - columnheader "Status Learn more about Status" [ref=e488]:
                      - generic [ref=e489]:
                        - generic [ref=e490]:
                          - paragraph [ref=e491]: Status
                          - button "Learn more about Status" [ref=e493] [cursor=pointer]:
                            - img [ref=e494]
                        - button [ref=e496] [cursor=pointer]:
                          - img [ref=e497]
                    - columnheader "Actions" [ref=e499]
                - rowgroup [ref=e500]:
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform a few seconds ago more" [ref=e501] [cursor=pointer]:
                    - gridcell [ref=e502]:
                      - generic [ref=e504]:
                        - checkbox [ref=e505]
                        - img [ref=e506]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e508]:
                      - generic [ref=e509]:
                        - button "kind-kind-cluster" [ref=e511]:
                          - img [ref=e515]
                          - generic [ref=e517]: kind-kind-cluster
                          - img [ref=e518]
                        - button "Learn more about Kubernetes connection status" [ref=e521]:
                          - img [ref=e522]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e524]:
                      - generic [ref=e527]:
                        - generic [ref=e528]: Type a name to create and assign an environment
                        - generic [ref=e529]:
                          - log [ref=e531]
                          - generic [ref=e532]:
                            - generic [ref=e533]:
                              - generic [ref=e534]: Select or create...
                              - combobox [ref=e536]
                            - img [ref=e540]
                    - gridcell "kubernetes" [ref=e542]:
                      - generic [ref=e543]: kubernetes
                    - gridcell "platform" [ref=e544]:
                      - generic [ref=e545]: platform
                    - gridcell "a few seconds ago" [ref=e546]:
                      - generic [ref=e548]: a few seconds ago
                    - gridcell [ref=e549]:
                      - generic [ref=e552]:
                        - combobox "Connection status" [ref=e553]:
                          - generic [ref=e554]:
                            - img [ref=e555]
                            - generic [ref=e557]: connected
                        - textbox: connected
                        - img
                        - group
                    - gridcell "more" [ref=e558]:
                      - button "more" [ref=e561]:
                        - img [ref=e562]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 2 minutes ago more" [ref=e564] [cursor=pointer]:
                    - gridcell [ref=e565]:
                      - generic [ref=e567]:
                        - checkbox [ref=e568]
                        - img [ref=e569]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e571]:
                      - generic [ref=e572]:
                        - button "kind-kind-cluster" [ref=e574]:
                          - img [ref=e578]
                          - generic [ref=e580]: kind-kind-cluster
                          - img [ref=e581]
                        - button "Learn more about Kubernetes connection status" [ref=e584]:
                          - img [ref=e585]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e587]:
                      - generic [ref=e590]:
                        - generic [ref=e591]: Type a name to create and assign an environment
                        - generic [ref=e592]:
                          - log [ref=e594]
                          - generic [ref=e595]:
                            - generic [ref=e596]:
                              - generic [ref=e597]: Select or create...
                              - combobox [ref=e599]
                            - img [ref=e603]
                    - gridcell "kubernetes" [ref=e605]:
                      - generic [ref=e606]: kubernetes
                    - gridcell "platform" [ref=e607]:
                      - generic [ref=e608]: platform
                    - gridcell "2 minutes ago" [ref=e609]:
                      - generic [ref=e611]: 2 minutes ago
                    - gridcell [ref=e612]:
                      - generic [ref=e615]:
                        - combobox "Connection status" [ref=e616]:
                          - generic [ref=e617]:
                            - img [ref=e618]
                            - generic [ref=e620]: connected
                        - textbox: connected
                        - img
                        - group
                    - gridcell "more" [ref=e621]:
                      - button "more" [ref=e624]:
                        - img [ref=e625]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 3 minutes ago more" [ref=e627] [cursor=pointer]:
                    - gridcell [ref=e628]:
                      - generic [ref=e630]:
                        - checkbox [ref=e631]
                        - img [ref=e632]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e634]:
                      - generic [ref=e635]:
                        - button "kind-kind-cluster" [ref=e637]:
                          - img [ref=e641]
                          - generic [ref=e643]: kind-kind-cluster
                          - img [ref=e644]
                        - button "Learn more about Kubernetes connection status" [ref=e647]:
                          - img [ref=e648]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e650]:
                      - generic [ref=e653]:
                        - generic [ref=e654]: Type a name to create and assign an environment
                        - generic [ref=e655]:
                          - log [ref=e657]
                          - generic [ref=e658]:
                            - generic [ref=e659]:
                              - generic [ref=e660]: Select or create...
                              - combobox [ref=e662]
                            - img [ref=e666]
                    - gridcell "kubernetes" [ref=e668]:
                      - generic [ref=e669]: kubernetes
                    - gridcell "platform" [ref=e670]:
                      - generic [ref=e671]: platform
                    - gridcell "3 minutes ago" [ref=e672]:
                      - generic [ref=e674]: 3 minutes ago
                    - gridcell [ref=e675]:
                      - generic [ref=e678]:
                        - combobox "Connection status" [disabled] [ref=e679]:
                          - generic [ref=e680]:
                            - img [ref=e681]
                            - generic [ref=e683]: deleted
                        - textbox [disabled]: deleted
                        - img
                        - group
                    - gridcell "more" [ref=e684]:
                      - button "more" [ref=e687]:
                        - img [ref=e688]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 2 hours ago more" [ref=e690] [cursor=pointer]:
                    - gridcell [ref=e691]:
                      - generic [ref=e693]:
                        - checkbox [ref=e694]
                        - img [ref=e695]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e697]:
                      - generic [ref=e698]:
                        - button "kind-kind-cluster" [ref=e700]:
                          - img [ref=e704]
                          - generic [ref=e706]: kind-kind-cluster
                          - img [ref=e707]
                        - button "Learn more about Kubernetes connection status" [ref=e710]:
                          - img [ref=e711]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e713]:
                      - generic [ref=e716]:
                        - generic [ref=e717]: Type a name to create and assign an environment
                        - generic [ref=e718]:
                          - log [ref=e720]
                          - generic [ref=e721]:
                            - generic [ref=e722]:
                              - generic [ref=e723]: Select or create...
                              - combobox [ref=e725]
                            - img [ref=e729]
                    - gridcell "kubernetes" [ref=e731]:
                      - generic [ref=e732]: kubernetes
                    - gridcell "platform" [ref=e733]:
                      - generic [ref=e734]: platform
                    - gridcell "2 hours ago" [ref=e735]:
                      - generic [ref=e737]: 2 hours ago
                    - gridcell [ref=e738]:
                      - generic [ref=e741]:
                        - combobox "Connection status" [ref=e742]:
                          - generic [ref=e743]:
                            - img [ref=e744]
                            - generic [ref=e746]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e747]:
                      - button "more" [ref=e750]:
                        - img [ref=e751]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 2 hours ago more" [ref=e753] [cursor=pointer]:
                    - gridcell [ref=e754]:
                      - generic [ref=e756]:
                        - checkbox [ref=e757]
                        - img [ref=e758]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e760]:
                      - generic [ref=e761]:
                        - button "kind-kind-cluster" [ref=e763]:
                          - img [ref=e767]
                          - generic [ref=e769]: kind-kind-cluster
                          - img [ref=e770]
                        - button "Learn more about Kubernetes connection status" [ref=e773]:
                          - img [ref=e774]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e776]:
                      - generic [ref=e779]:
                        - generic [ref=e780]: Type a name to create and assign an environment
                        - generic [ref=e781]:
                          - log [ref=e783]
                          - generic [ref=e784]:
                            - generic [ref=e785]:
                              - generic [ref=e786]: Select or create...
                              - combobox [ref=e788]
                            - img [ref=e792]
                    - gridcell "kubernetes" [ref=e794]:
                      - generic [ref=e795]: kubernetes
                    - gridcell "platform" [ref=e796]:
                      - generic [ref=e797]: platform
                    - gridcell "2 hours ago" [ref=e798]:
                      - generic [ref=e800]: 2 hours ago
                    - gridcell [ref=e801]:
                      - generic [ref=e804]:
                        - combobox "Connection status" [disabled] [ref=e805]:
                          - generic [ref=e806]:
                            - img [ref=e807]
                            - generic [ref=e809]: deleted
                        - textbox [disabled]: deleted
                        - img
                        - group
                    - gridcell "more" [ref=e810]:
                      - button "more" [ref=e813]:
                        - img [ref=e814]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 2 hours ago more" [ref=e816] [cursor=pointer]:
                    - gridcell [ref=e817]:
                      - generic [ref=e819]:
                        - checkbox [ref=e820]
                        - img [ref=e821]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e823]:
                      - generic [ref=e824]:
                        - button "kind-kind-cluster" [ref=e826]:
                          - img [ref=e830]
                          - generic [ref=e832]: kind-kind-cluster
                          - img [ref=e833]
                        - button "Learn more about Kubernetes connection status" [ref=e836]:
                          - img [ref=e837]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e839]:
                      - generic [ref=e842]:
                        - generic [ref=e843]: Type a name to create and assign an environment
                        - generic [ref=e844]:
                          - log [ref=e846]
                          - generic [ref=e847]:
                            - generic [ref=e848]:
                              - generic [ref=e849]: Select or create...
                              - combobox [ref=e851]
                            - img [ref=e855]
                    - gridcell "kubernetes" [ref=e857]:
                      - generic [ref=e858]: kubernetes
                    - gridcell "platform" [ref=e859]:
                      - generic [ref=e860]: platform
                    - gridcell "2 hours ago" [ref=e861]:
                      - generic [ref=e863]: 2 hours ago
                    - gridcell [ref=e864]:
                      - generic [ref=e867]:
                        - combobox "Connection status" [ref=e868]:
                          - generic [ref=e869]:
                            - img [ref=e870]
                            - generic [ref=e872]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e873]:
                      - button "more" [ref=e876]:
                        - img [ref=e877]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 2 hours ago more" [ref=e879] [cursor=pointer]:
                    - gridcell [ref=e880]:
                      - generic [ref=e882]:
                        - checkbox [ref=e883]
                        - img [ref=e884]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e886]:
                      - generic [ref=e887]:
                        - button "kind-kind-cluster" [ref=e889]:
                          - img [ref=e893]
                          - generic [ref=e895]: kind-kind-cluster
                          - img [ref=e896]
                        - button "Learn more about Kubernetes connection status" [ref=e899]:
                          - img [ref=e900]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e902]:
                      - generic [ref=e905]:
                        - generic [ref=e906]: Type a name to create and assign an environment
                        - generic [ref=e907]:
                          - log [ref=e909]
                          - generic [ref=e910]:
                            - generic [ref=e911]:
                              - generic [ref=e912]: Select or create...
                              - combobox [ref=e914]
                            - img [ref=e918]
                    - gridcell "kubernetes" [ref=e920]:
                      - generic [ref=e921]: kubernetes
                    - gridcell "platform" [ref=e922]:
                      - generic [ref=e923]: platform
                    - gridcell "2 hours ago" [ref=e924]:
                      - generic [ref=e926]: 2 hours ago
                    - gridcell [ref=e927]:
                      - generic [ref=e930]:
                        - combobox "Connection status" [ref=e931]:
                          - generic [ref=e932]:
                            - img [ref=e933]
                            - generic [ref=e935]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e936]:
                      - button "more" [ref=e939]:
                        - img [ref=e940]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 3 hours ago more" [ref=e942] [cursor=pointer]:
                    - gridcell [ref=e943]:
                      - generic [ref=e945]:
                        - checkbox [ref=e946]
                        - img [ref=e947]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e949]:
                      - generic [ref=e950]:
                        - button "kind-kind-cluster" [ref=e952]:
                          - img [ref=e956]
                          - generic [ref=e958]: kind-kind-cluster
                          - img [ref=e959]
                        - button "Learn more about Kubernetes connection status" [ref=e962]:
                          - img [ref=e963]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e965]:
                      - generic [ref=e968]:
                        - generic [ref=e969]: Type a name to create and assign an environment
                        - generic [ref=e970]:
                          - log [ref=e972]
                          - generic [ref=e973]:
                            - generic [ref=e974]:
                              - generic [ref=e975]: Select or create...
                              - combobox [ref=e977]
                            - img [ref=e981]
                    - gridcell "kubernetes" [ref=e983]:
                      - generic [ref=e984]: kubernetes
                    - gridcell "platform" [ref=e985]:
                      - generic [ref=e986]: platform
                    - gridcell "3 hours ago" [ref=e987]:
                      - generic [ref=e989]: 3 hours ago
                    - gridcell [ref=e990]:
                      - generic [ref=e993]:
                        - combobox "Connection status" [disabled] [ref=e994]:
                          - generic [ref=e995]:
                            - img [ref=e996]
                            - generic [ref=e998]: deleted
                        - textbox [disabled]: deleted
                        - img
                        - group
                    - gridcell "more" [ref=e999]:
                      - button "more" [ref=e1002]:
                        - img [ref=e1003]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 3 hours ago more" [ref=e1005] [cursor=pointer]:
                    - gridcell [ref=e1006]:
                      - generic [ref=e1008]:
                        - checkbox [ref=e1009]
                        - img [ref=e1010]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e1012]:
                      - generic [ref=e1013]:
                        - button "kind-kind-cluster" [ref=e1015]:
                          - img [ref=e1019]
                          - generic [ref=e1021]: kind-kind-cluster
                          - img [ref=e1022]
                        - button "Learn more about Kubernetes connection status" [ref=e1025]:
                          - img [ref=e1026]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e1028]:
                      - generic [ref=e1031]:
                        - generic [ref=e1032]: Type a name to create and assign an environment
                        - generic [ref=e1033]:
                          - log [ref=e1035]
                          - generic [ref=e1036]:
                            - generic [ref=e1037]:
                              - generic [ref=e1038]: Select or create...
                              - combobox [ref=e1040]
                            - img [ref=e1044]
                    - gridcell "kubernetes" [ref=e1046]:
                      - generic [ref=e1047]: kubernetes
                    - gridcell "platform" [ref=e1048]:
                      - generic [ref=e1049]: platform
                    - gridcell "3 hours ago" [ref=e1050]:
                      - generic [ref=e1052]: 3 hours ago
                    - gridcell [ref=e1053]:
                      - generic [ref=e1056]:
                        - combobox "Connection status" [disabled] [ref=e1057]:
                          - generic [ref=e1058]:
                            - img [ref=e1059]
                            - generic [ref=e1061]: deleted
                        - textbox [disabled]: deleted
                        - img
                        - group
                    - gridcell "more" [ref=e1062]:
                      - button "more" [ref=e1065]:
                        - img [ref=e1066]
                  - row "kind-kind-cluster Learn more about Kubernetes connection status Type a name to create and assign an environment Select or create... kubernetes platform 3 hours ago more" [ref=e1068] [cursor=pointer]:
                    - gridcell [ref=e1069]:
                      - generic [ref=e1071]:
                        - checkbox [ref=e1072]
                        - img [ref=e1073]
                    - gridcell "kind-kind-cluster Learn more about Kubernetes connection status" [ref=e1075]:
                      - generic [ref=e1076]:
                        - button "kind-kind-cluster" [ref=e1078]:
                          - img [ref=e1082]
                          - generic [ref=e1084]: kind-kind-cluster
                          - img [ref=e1085]
                        - button "Learn more about Kubernetes connection status" [ref=e1088]:
                          - img [ref=e1089]
                    - gridcell "Type a name to create and assign an environment Select or create..." [ref=e1091]:
                      - generic [ref=e1094]:
                        - generic [ref=e1095]: Type a name to create and assign an environment
                        - generic [ref=e1096]:
                          - log [ref=e1098]
                          - generic [ref=e1099]:
                            - generic [ref=e1100]:
                              - generic [ref=e1101]: Select or create...
                              - combobox [ref=e1103]
                            - img [ref=e1107]
                    - gridcell "kubernetes" [ref=e1109]:
                      - generic [ref=e1110]: kubernetes
                    - gridcell "platform" [ref=e1111]:
                      - generic [ref=e1112]: platform
                    - gridcell "3 hours ago" [ref=e1113]:
                      - generic [ref=e1115]: 3 hours ago
                    - gridcell [ref=e1116]:
                      - generic [ref=e1119]:
                        - combobox "Connection status" [ref=e1120]:
                          - generic [ref=e1121]:
                            - img [ref=e1122]
                            - generic [ref=e1124]: not found
                        - textbox: not found
                        - img
                        - group
                    - gridcell "more" [ref=e1125]:
                      - button "more" [ref=e1128]:
                        - img [ref=e1129]
              - table [ref=e1131]:
                - rowgroup [ref=e1132]:
                  - 'row "Rows per page: 1-10 of 354 Previous Page Next Page" [ref=e1133]':
                    - 'cell "Rows per page: 1-10 of 354 Previous Page Next Page" [ref=e1134]':
                      - generic [ref=e1137]:
                        - paragraph [ref=e1138]: "Rows per page:"
                        - generic [ref=e1139]:
                          - combobox "Rows per page:" [ref=e1140] [cursor=pointer]: "10"
                          - textbox: "10"
                          - img
                        - paragraph [ref=e1141]: 1-10 of 354
                        - generic [ref=e1142]:
                          - button "Previous Page" [disabled]:
                            - img
                          - button "Next Page" [ref=e1143] [cursor=pointer]:
                            - img [ref=e1144]
        - contentinfo [ref=e1147]:
          - paragraph [ref=e1148]:
            - generic [ref=e1149] [cursor=pointer]:
              - text: Built with
              - img [ref=e1150]
              - text: by the Meshery Community
  - alert [ref=e1153]: Connections | Meshery
```

# Test source

```ts
  197 |         response.status(),
  198 |         `context discovery POST returned ${response.status()} ${response.statusText()}`,
  199 |       ).toBe(200);
  200 | 
  201 |       // The fixture has three contexts (alpha, beta, gamma); each renders one
  202 |       // review row with an editable name field. All three are unreachable, so
  203 |       // none cascades to connected. Assert on the row count rather than a
  204 |       // specific context name (the discovered name is not asserted here).
  205 |       const rows = page.getByTestId('connection-wizard-context-row');
  206 |       await expect(rows).toHaveCount(3);
  207 |       await expect(rows.first().getByRole('textbox')).toBeVisible();
  208 |     },
  209 |   );
  210 | 
  211 |   // TC-1012 (matrix R1): register + connect a cluster by uploading a kubeconfig
  212 |   // through the wizard. Requires a reachable cluster (the host/CI kubeconfig).
  213 |   // Required in CI: missing kubeconfig or a failed import fails there and
  214 |   // only self-skips locally.
  215 |   test(
  216 |     'Register and connect a Kubernetes cluster via kubeconfig upload',
  217 |     { tag: [...connTags('kubeconfigConnect'), REQUIRED_IN_CI_TAG] },
  218 |     async ({ page }, testInfo) => {
  219 |       await annotateConnCase(testInfo, 'kubeconfigConnect');
  220 |       test.slow();
  221 | 
  222 |       if (!fs.existsSync(HOST_KUBECONFIG)) {
  223 |         requirePrecondition('No host kubeconfig available to register a cluster.');
  224 |         return;
  225 |       }
  226 | 
  227 |       await openKubernetesWizard(page);
  228 |       await uploadKubeconfig(page, HOST_KUBECONFIG);
  229 | 
  230 |       // Step 1 -> 2: discover the contexts in the uploaded kubeconfig.
  231 |       const discoverRes = page
  232 |         .waitForResponse(
  233 |           (response) =>
  234 |             response.url().includes('/api/system/kubernetes/contexts') &&
  235 |             response.request().method() === 'POST',
  236 |           { timeout: 60_000 },
  237 |         )
  238 |         .catch(() => null);
  239 |       await page.getByTestId('connection-wizard-next').click();
  240 |       const discovered = await discoverRes;
  241 |       if (!discovered || discovered.status() !== 200) {
  242 |         requirePrecondition('Context discovery failed; cannot register cluster.');
  243 |         return;
  244 |       }
  245 |       await expect(page.getByTestId('connection-wizard-context-row').first()).toBeVisible();
  246 | 
  247 |       // Step 2 -> 3: import the selected contexts (POST /api/system/kubernetes).
  248 |       const importRes = page
  249 |         .waitForResponse(
  250 |           (response) =>
  251 |             response.url().endsWith('/api/system/kubernetes') &&
  252 |             response.request().method() === 'POST',
  253 |           { timeout: 90_000 },
  254 |         )
  255 |         .catch(() => null);
  256 |       await page.getByTestId('connection-wizard-next').click();
  257 |       const imported = await importRes;
  258 | 
  259 |       if (!imported) {
  260 |         requirePrecondition('Kubeconfig import did not complete in this environment.');
  261 |         return;
  262 |       }
  263 |       expect(
  264 |         imported.status(),
  265 |         `kubeconfig import POST returned ${imported.status()} ${imported.statusText()}`,
  266 |       ).toBe(200);
  267 | 
  268 |       // The receipt step confirms the import.
  269 |       await expect(
  270 |         page.getByRole('heading', { name: /Kubernetes import complete|Configuration saved/i }),
  271 |       ).toBeVisible();
  272 |     },
  273 |   );
  274 | 
  275 |   // TC-1061 (matrix X1): transition a connected cluster to disconnected (and back),
  276 |   // via the table status dropdown and the shared confirmation modal. Requires a
  277 |   // pre-connected cluster; required in CI, self-skips only locally.
  278 |   test(
  279 |     'Transition a Kubernetes connection between lifecycle states',
  280 |     { tag: [...connTags('stateTransition'), REQUIRED_IN_CI_TAG] },
  281 |     async ({ page, clusterMetaData }, testInfo) => {
  282 |       await annotateConnCase(testInfo, 'stateTransition');
  283 |       test.slow();
  284 | 
  285 |       // Narrow to the connected data row for the cluster under test.
  286 |       await page.getByTestId('ConnectionTable-search').getByRole('button').click();
  287 |       const filteredRes = waitForConnectionsApiResponse(page);
  288 |       await page.getByRole('textbox', { name: 'Search Connections...' }).fill(clusterMetaData.name);
  289 |       await filteredRes;
  290 | 
  291 |       const rows = exactConnectionRow(page, clusterMetaData.name, 'connected');
  292 |       if ((await rows.count()) === 0) {
  293 |         requirePrecondition('No connected Kubernetes cluster found to transition.');
  294 |         return;
  295 |       }
  296 |       // Identity assertion: exactly one row carries this exact name.
> 297 |       await expect(rows).toHaveCount(1);
      |                          ^ Error: expect(locator).toHaveCount(expected) failed
  298 |       const row = rows.first();
  299 |       await expect(row.getByText(clusterMetaData.name, { exact: true })).toBeVisible();
  300 | 
  301 |       await row.getByRole('combobox', { name: 'Connection status' }).click();
  302 |       await page.getByRole('option', { name: 'Disconnect', exact: true }).click();
  303 | 
  304 |       // Confirm the transition in the shared modal.
  305 |       await expect(page.getByTestId('connection-transition-modal')).toBeVisible();
  306 |       const transitionRes = waitForConnectionsApiResponse(page);
  307 |       await page.getByTestId('connection-transition-confirm').click();
  308 |       await waitForSnackBar(page, 'Connection status updated');
  309 |       await transitionRes;
  310 | 
  311 |       await expect(exactConnectionRow(page, clusterMetaData.name, 'disconnected')).toHaveCount(1);
  312 | 
  313 |       // Transition back to connected so the run leaves state as it found it.
  314 |       const restoredRows = exactConnectionRow(page, clusterMetaData.name, 'disconnected');
  315 |       await expect(restoredRows).toHaveCount(1);
  316 |       const restored = restoredRows.first();
  317 |       await expect(restored.getByText(clusterMetaData.name, { exact: true })).toBeVisible();
  318 |       await restored.getByRole('combobox', { name: 'Connection status' }).click();
  319 |       await page.getByRole('option', { name: 'Connect', exact: true }).click();
  320 |       await expect(page.getByTestId('connection-transition-modal')).toBeVisible();
  321 |       // Verify the restore PUT like the disconnect leg, so a failed restore is
  322 |       // surfaced (not left to the snackbar alone) and state is left as found.
  323 |       const restoreRes = waitForConnectionsApiResponse(page);
  324 |       await page.getByTestId('connection-transition-confirm').click();
  325 |       await waitForSnackBar(page, 'Connection status updated');
  326 |       await restoreRes;
  327 |     },
  328 |   );
  329 | 
  330 |   // TC-1063 (matrix X3): FSM delete (graceful) - the UI bulk-delete sets status
  331 |   // to `deleted` via the shared transition modal (PUT /connections/{id}), not the
  332 |   // hard DELETE endpoint. Required in CI; self-skips only locally.
  333 |   test(
  334 |     'Delete Kubernetes cluster connections',
  335 |     { tag: [...connTags('delete'), REQUIRED_IN_CI_TAG] },
  336 |     async ({ page, clusterMetaData }, testInfo) => {
  337 |       await annotateConnCase(testInfo, 'delete');
  338 |       // The full search -> delete -> confirm -> snackbar flow can be slow in CI.
  339 |       test.slow();
  340 | 
  341 |       // beforeEach already navigates to the connections page.
  342 |       // Find the row with the connection to be deleted.
  343 |       await page.getByTestId('ConnectionTable-search').getByRole('button').click();
  344 | 
  345 |       const getFilteredConnectionsRes = waitForConnectionsApiResponse(page);
  346 | 
  347 |       await page.getByRole('textbox', { name: 'Search Connections...' }).click();
  348 |       await page.getByRole('textbox', { name: 'Search Connections...' }).fill(clusterMetaData.name);
  349 | 
  350 |       await getFilteredConnectionsRes;
  351 | 
  352 |       // Narrow to the data row for the searched cluster - `tr` alone matches
  353 |       // table headers, MUI menu items, and the chip dropdown popovers, all of
  354 |       // which can carry the word `connected` from filter labels or other
  355 |       // rendered chips and silently grab the wrong row.
  356 |       const rows = exactConnectionRow(page, clusterMetaData.name, 'connected');
  357 |       if ((await rows.count()) === 0) {
  358 |         requirePrecondition('No connected Kubernetes cluster found to delete.');
  359 |         return;
  360 |       }
  361 |       // Identity assertion: exactly one row carries this exact name, so the
  362 |       // bulk delete below cannot take the controllers-config fixture row.
  363 |       await expect(rows).toHaveCount(1);
  364 |       const row = rows.first();
  365 |       await expect(row.getByText(clusterMetaData.name, { exact: true })).toBeVisible();
  366 | 
  367 |       // find the checkbox in the row
  368 |       const checkbox = row.getByRole('checkbox').first();
  369 |       await checkbox.setChecked(true);
  370 | 
  371 |       // Click the bulk "Delete" button in the selected-rows toolbar. Delete now
  372 |       // funnels through the shared connection-transition confirmation modal.
  373 |       await page.getByTestId('Button-delete-connections').click();
  374 |       // Verify that the confirmation modal opened.
  375 |       await expect(page.getByTestId('connection-transition-modal')).toBeVisible();
  376 | 
  377 |       // Capture the PUT to the connection-update endpoint so we can surface
  378 |       // the HTTP status in the test output if the delete fails on the
  379 |       // backend - the alternative (just waiting on the snackbar) leaves
  380 |       // 500s/4xxs invisible: the success toast never fires and the test
  381 |       // hangs to its 60s timeout with no clue what happened.
  382 |       const updateRes = page.waitForResponse(
  383 |         (resp) =>
  384 |           /\/api\/integrations\/connections\/[0-9a-f-]{36}$/.test(resp.url()) &&
  385 |           resp.request().method() === 'PUT',
  386 |         { timeout: 60_000 },
  387 |       );
  388 | 
  389 |       await page.getByTestId('connection-transition-confirm').click();
  390 | 
  391 |       const response = await updateRes;
  392 |       expect(
  393 |         response.status(),
  394 |         `connection update PUT returned ${response.status()} ${response.statusText()} - body: ${await response.text()}`,
  395 |       ).toBe(200);
  396 | 
  397 |       // Bulk delete reports its own count ("1 Connection deleted"), unlike
```