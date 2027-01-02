# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: controllers-config.spec.ts >> Operator, MeshSync & Broker Settings >> Reach the server-wide controllers editor from the header menu
- Location: tests/e2e/controllers-config.spec.ts:147:7

# Error details

```
Error: expect(locator).toBeVisible() failed

Locator: getByTestId('nav-item-settings')
Expected: visible
Timeout: 60000ms
Error: element(s) not found

Call log:
  - Expect "toBeVisible" with timeout 60000ms
  - waiting for getByTestId('nav-item-settings')

```

```yaml
- navigation:
  - img
  - img
  - list:
    - link "Dashboard":
      - /url: /
      - img
      - text: Dashboard
    - link "Lifecycle Expand":
      - /url: /management/connections
      - img
      - text: Lifecycle
      - button "Expand"
    - link "Configuration Expand":
      - /url: /configuration/designs
      - img
      - text: Configuration
      - button "Expand"
    - link "Telemetry Expand":
      - /url: /telemetry
      - img
      - text: Telemetry
      - button "Expand"
    - link "Performance Expand":
      - /url: /performance
      - img
      - text: Performance
      - button "Expand"
    - link "Extensions":
      - /url: /extensions
      - img
      - text: Extensions
    - separator
    - button "Kanvas icon Kanvas":
      - link "Kanvas icon Kanvas":
        - /url: /extension/meshmap
        - img "Kanvas icon"
        - text: Kanvas
    - separator
  - button "Toggle sidebar navigation" [expanded]
  - group:
    - listitem:
      - link:
        - /url: https://docs.meshery.io
        - img
    - listitem:
      - link:
        - /url: https://slack.meshery.io
        - img
    - listitem:
      - link:
        - /url: https://discuss.meshery.io
        - img
    - listitem:
      - link:
        - /url: https://github.com/meshery/meshery/issues/new/choose
        - img
  - listitem:
    - text: undefined
    - link:
      - /url: https://docs.meshery.io/project/releases/undefined
      - img
    - text: Update available
    - link:
      - /url: https://docs.meshery.io/project/releases/v1.0.88
      - img
- banner:
  - button:
    - img
  - text: /
  - button:
    - img
  - group:
    - combobox: My Workspace
  - heading "Dashboard" [level=5]
  - button "contexts":
    - img
    - text: "576"
  - button:
    - img
  - button:
    - img
  - button:
    - img
- main:
  - button "Edit":
    - text: Edit
    - img
  - tablist:
    - tab "Overview" [selected]:
      - img
      - text: Overview
    - tab "Node Node":
      - img "Node"
      - text: Node
    - tab "Namespace Namespace":
      - img "Namespace"
      - text: Namespace
    - tab "Deployment Workload":
      - img "Deployment"
      - text: Workload
    - tab "ConfigMap Configuration":
      - img "ConfigMap"
      - text: Configuration
    - tab "Service Network":
      - img "Service"
      - text: Network
    - tab "ClusterRole Security":
      - img "ClusterRole"
      - text: Security
    - tab "PersistentVolume Storage":
      - img "PersistentVolume"
      - text: Storage
    - tab "CustomResourceDefinition CRDS":
      - img "CustomResourceDefinition"
      - text: CRDS
  - tabpanel:
    - heading "Cluster Resource Overview" [level=6]
    - combobox "Group by": All Resources
    - button "Sort by count":
      - img
    - list:
      - listitem:
        - img "APIService"
        - heading "21" [level=6]
      - listitem:
        - img "ClusterRole"
        - heading "72" [level=6]
      - listitem:
        - img "ConfigMap"
        - heading "13" [level=6]
      - listitem:
        - img "DaemonSet"
        - heading "2" [level=6]
      - listitem:
        - img "Deployment"
        - heading "2" [level=6]
      - listitem:
        - img "EndpointSlice"
        - heading "2" [level=6]
      - listitem:
        - img "Endpoints"
        - heading "2" [level=6]
      - listitem:
        - img "Namespace"
        - heading "5" [level=6]
      - listitem:
        - img "Node"
        - heading "1" [level=6]
      - listitem:
        - img "Pod"
        - heading "9" [level=6]
      - listitem:
        - img "ReplicaSet"
        - heading "2" [level=6]
      - listitem:
        - img "Secret"
        - heading "1" [level=6]
      - listitem:
        - img "Service"
        - heading "2" [level=6]
      - listitem:
        - img "StorageClass"
        - heading "1" [level=6]
    - img
    - text: GETTING STARTED
    - paragraph: New here? Follow along these guided tasks to help you get the most of your account.
    - paragraph: 0%
    - button "Start"
    - img
    - heading "HELP CENTER" [level=6]
    - list:
      - listitem:
        - img
        - link "Meshery Docs":
          - /url: https://docs.meshery.io
        - superscript:
          - img
      - listitem:
        - img
        - link "GitHub Issues":
          - /url: https://github.com/meshery/meshery/issues
        - superscript:
          - img
      - listitem:
        - img
        - link "Support Request":
          - /url: https://cloud.meshery.io/support
        - superscript:
          - img
      - listitem:
        - img
        - link "Discussion Forum":
          - /url: https://discuss.meshery.io/
        - superscript:
          - img
      - listitem:
        - img
        - link "Slack":
          - /url: https://slack.meshery.io
        - superscript:
          - img
    - img
    - heading "MY RECENT DESIGNS" [level=6]
    - button "Sort by"
    - list:
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=e6614950-834d-49d7-9ecc-6fd822ca4838
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=d9cdd087-77cc-42eb-9e4f-10d9e080446e
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=b33b8710-176c-47f4-829d-dff7789b76f1
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=a24f30dd-cdba-4668-8737-623fa70c1544
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=e5de2a34-5b08-4418-adad-b04f4367d430
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=8c04a7b4-a7d2-41ed-879a-1d79c7a634e3
        - paragraph: 12 hours ago
      - listitem:
        - img
        - link "nginx.yaml":
          - /url: /extension/meshmap?mode=design&design=8099e1c9-4d18-4050-a187-7c1b46fd176a
        - paragraph: 13 hours ago
    - link "See All Designs":
      - /url: https://cloud.meshery.io/catalog/content/my-designs
    - button:
      - img
    - img
    - heading "WORKSPACE ACTIVITY" [level=6]
    - combobox: My Workspace
    - paragraph: No activities found for this workspace.
    - link "All Workspaces":
      - /url: /management/workspaces
    - link "KUBERNETES CLUSTER STATUS":
      - /url: /management/connections
      - img
      - heading "KUBERNETES CLUSTER STATUS" [level=6]
      - img
      - img: Clusters Status 412 164 not found deleted
- contentinfo:
  - paragraph:
    - text: Built with
    - img
    - text: by the Meshery Community
- paragraph: Meshery Broker controller unavailable
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: MeshSync data handler broker is nil
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: Meshery Broker controller unavailable
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: MeshSync data handler broker is nil
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: Meshery Broker controller unavailable
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: MeshSync data handler broker is nil
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: Meshery Broker controller unavailable
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: MeshSync data handler broker is nil
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: Meshery Broker controller unavailable
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- paragraph: MeshSync data handler broker is nil
- group:
  - button "Open":
    - img
  - button "Close":
    - img
- alert
```

# Test source

```ts
  80  |   // "hidden" rather than failing fast (5 of the 20 CI runs to 2026-08-05).
  81  |   //
  82  |   // Retrying the parent click until the child is actually visible fixes the
  83  |   // race at its cause. A longer timeout cannot, because no amount of waiting
  84  |   // re-sends the swallowed click.
  85  |   async navigateToSubMenuItem(parentItem: string, childItem: string): Promise<void> {
  86  |     const submenuItem = this.page.getByTestId(childItem);
  87  |     // Bound BOTH waits inside the retry. With the parent check left on the
  88  |     // default 60s expect timeout, a single attempt could consume most of the
  89  |     // test budget and the case died on the 180s test timeout instead of its own
  90  |     // assertion - and a test-level timeout reports no locator, no snippet and no
  91  |     // file location, so the failure said nothing at all. Short per-attempt
  92  |     // timeouts make each retry cheap and let this fail legibly at ~60s.
  93  |     await expect(async () => {
  94  |       // Only click the parent when the submenu is not already open. The parent
  95  |       // both navigates and toggles, so an unconditional click on a retry can
  96  |       // CLOSE a submenu a previous attempt had just opened - the retry would
  97  |       // then fight itself, which is a plausible mechanism for this staying
  98  |       // flaky after the click was made retryable at all.
  99  |       if (!(await submenuItem.isVisible())) {
  100 |         await this.navigateToMenu(parentItem, { timeout: 5_000 });
  101 |       }
  102 |       await expect(submenuItem).toBeVisible({ timeout: 5_000 });
  103 |     }).toPass({ timeout: 60_000 });
  104 |     await submenuItem.click();
  105 |   }
  106 | 
  107 |   async navigateToDashboard(): Promise<void> {
  108 |     await this.page.goto(LEFT_NAV.DASHBOARD.path, { waitUntil: 'domcontentloaded' });
  109 |     await expect(this.navigationPanel).toBeVisible();
  110 |     await expect(this.headerMenu).toBeVisible();
  111 |   }
  112 | 
  113 |   async navigateToPerformance(): Promise<void> {
  114 |     await this.navigateToMenu(LEFT_NAV.PERFORMANCE.name);
  115 |   }
  116 | 
  117 |   async navigateToExtensions(): Promise<void> {
  118 |     await this.navigateToMenu(LEFT_NAV.EXTENSIONS.name);
  119 |   }
  120 | 
  121 |   async navigateToTelemetry(): Promise<void> {
  122 |     await this.navigateToMenu(LEFT_NAV.TELEMETRY.name);
  123 |   }
  124 | 
  125 |   async navigateToTelemetryCharts(): Promise<void> {
  126 |     await this.navigateToSubMenuItem(LEFT_NAV.TELEMETRY.name, LEFT_NAV.TELEMETRY.NAV_ITEMS.CHARTS);
  127 |   }
  128 | 
  129 |   async navigateToTelemetryMetrics(): Promise<void> {
  130 |     await this.navigateToSubMenuItem(LEFT_NAV.TELEMETRY.name, LEFT_NAV.TELEMETRY.NAV_ITEMS.METRICS);
  131 |   }
  132 | 
  133 |   async navigateToLifecycle(): Promise<void> {
  134 |     await this.navigateToMenu(LEFT_NAV.LIFECYCLE.name);
  135 |   }
  136 | 
  137 |   async navigateToConfiguration(): Promise<void> {
  138 |     await this.navigateToMenu(LEFT_NAV.CONFIGURATION.name);
  139 |   }
  140 | 
  141 |   async navigateToConnections(): Promise<void> {
  142 |     await this.navigateToSubMenuItem(
  143 |       LEFT_NAV.LIFECYCLE.name,
  144 |       LEFT_NAV.LIFECYCLE.NAV_ITEMS.CONNECTIONS,
  145 |     );
  146 |   }
  147 | 
  148 |   async navigateToEnvironment(): Promise<void> {
  149 |     await this.navigateToSubMenuItem(
  150 |       LEFT_NAV.LIFECYCLE.name,
  151 |       LEFT_NAV.LIFECYCLE.NAV_ITEMS.ENVIRONMENT,
  152 |     );
  153 |   }
  154 | 
  155 |   async navigateToWorkspace(): Promise<void> {
  156 |     await this.navigateToSubMenuItem(
  157 |       LEFT_NAV.LIFECYCLE.name,
  158 |       LEFT_NAV.LIFECYCLE.NAV_ITEMS.WORKSPACE,
  159 |     );
  160 |   }
  161 | 
  162 |   async navigateToAdapters(): Promise<void> {
  163 |     await this.navigateToSubMenuItem(
  164 |       LEFT_NAV.LIFECYCLE.name,
  165 |       LEFT_NAV.LIFECYCLE.NAV_ITEMS.ADAPTERS,
  166 |     );
  167 |   }
  168 | 
  169 |   async navigateToProfiles(): Promise<void> {
  170 |     await this.navigateToSubMenuItem(
  171 |       LEFT_NAV.PERFORMANCE.name,
  172 |       LEFT_NAV.PERFORMANCE.NAV_ITEMS.PROFILES,
  173 |     );
  174 |   }
  175 | 
  176 |   async navigateToHeaderItem(navItem: string): Promise<void> {
  177 |     await expect(this.headerMenu).toBeVisible();
  178 |     await this.headerMenu.click();
  179 |     const headerItem = this.page.getByTestId(navItem);
> 180 |     await expect(headerItem).toBeVisible();
      |                              ^ Error: expect(locator).toBeVisible() failed
  181 |     await headerItem.click();
  182 |   }
  183 | 
  184 |   async navigateToSettings(): Promise<void> {
  185 |     await this.navigateToHeaderItem(HEADER_NAV.NAV_ITEMS.SETTINGS);
  186 |   }
  187 | 
  188 |   async navigateToPreferences(): Promise<void> {
  189 |     await this.navigateToHeaderItem(HEADER_NAV.NAV_ITEMS.PREFERENCES);
  190 |   }
  191 | 
  192 |   async navigateToDesigns(): Promise<void> {
  193 |     await this.navigateToSubMenuItem(
  194 |       LEFT_NAV.CONFIGURATION.name,
  195 |       LEFT_NAV.CONFIGURATION.NAV_ITEMS.DESIGNS,
  196 |     );
  197 |   }
  198 | 
  199 |   async navigateToLogout(): Promise<void> {
  200 |     await this.navigateToHeaderItem(HEADER_NAV.NAV_ITEMS.LOGOUT);
  201 |   }
  202 | }
  203 | 
```