# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: dashboard.spec.ts >> Dashboard >> shows the dashboard title, category tabs, selected Overview tab, and Edit control
- Location: tests/e2e/dashboard.spec.ts:63:7

# Error details

```
Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/
Call log:
  - navigating to "http://localhost:9081/", waiting until "domcontentloaded"

```

# Test source

```ts
  8   |   },
  9   |   LIFECYCLE: {
  10  |     name: 'lifecycle',
  11  |     NAV_ITEMS: {
  12  |       CONNECTIONS: 'connection',
  13  |       ENVIRONMENT: 'environment',
  14  |       WORKSPACE: 'Workspace',
  15  |       ADAPTERS: 'Adapters',
  16  |     },
  17  |   },
  18  |   CONFIGURATION: {
  19  |     name: 'configuration',
  20  |     NAV_ITEMS: {
  21  |       DESIGNS: 'design',
  22  |     },
  23  |   },
  24  |   TELEMETRY: {
  25  |     name: 'telemetry',
  26  |     NAV_ITEMS: {
  27  |       CHARTS: 'Grafana',
  28  |       METRICS: 'Prometheus',
  29  |     },
  30  |   },
  31  |   PERFORMANCE: {
  32  |     name: 'performance',
  33  |     NAV_ITEMS: {
  34  |       PROFILES: 'profiles',
  35  |     },
  36  |   },
  37  |   EXTENSIONS: {
  38  |     name: 'extensions',
  39  |     NAV_ITEMS: {},
  40  |   },
  41  | } as const;
  42  | 
  43  | const HEADER_NAV = {
  44  |   name: 'header-nav',
  45  |   NAV_ITEMS: {
  46  |     SETTINGS: 'nav-item-settings',
  47  |     LOGOUT: 'nav-item-logout',
  48  |     PREFERENCES: 'nav-item-preferences',
  49  |     NOTIFICATIONS: 'nav-item-notifications',
  50  |   },
  51  | } as const;
  52  | 
  53  | export class DashboardPage {
  54  |   readonly page: Page;
  55  |   readonly navigationPanel: Locator;
  56  |   readonly notificationButton: Locator;
  57  |   readonly profileButton: Locator;
  58  |   readonly headerMenu: Locator;
  59  | 
  60  |   constructor(page: Page) {
  61  |     this.page = page;
  62  |     this.navigationPanel = this.page.getByTestId('navigation');
  63  |     this.notificationButton = this.page.getByTestId('notification-button');
  64  |     this.profileButton = this.page.getByTestId('profile-button');
  65  |     this.headerMenu = this.page.getByTestId('header-menu');
  66  |   }
  67  | 
  68  |   async navigateToMenu(navItem: string, options: { timeout?: number } = {}): Promise<void> {
  69  |     const menuItem = this.page.getByTestId(navItem);
  70  |     await expect(menuItem).toBeVisible(options.timeout ? { timeout: options.timeout } : undefined);
  71  |     await menuItem.click();
  72  |   }
  73  | 
  74  |   // Expanding a left-nav section and clicking one of its children is not a
  75  |   // single settled interaction: the parent is a link that both navigates and
  76  |   // toggles the section, and a click that lands before the navigator has
  77  |   // hydrated is swallowed with no error. The submenu then never opens, so
  78  |   // waiting on the child is waiting on an element that will never appear -
  79  |   // which is why this timed out after resolving the child ~90 times as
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
> 108 |     await this.page.goto(LEFT_NAV.DASHBOARD.path, { waitUntil: 'domcontentloaded' });
      |                     ^ Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/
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
  180 |     await expect(headerItem).toBeVisible();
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