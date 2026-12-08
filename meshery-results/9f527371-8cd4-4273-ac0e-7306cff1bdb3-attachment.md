# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: designConfig.spec.ts >> Design Configurator Tests >> should verify Design Configurator page elements
- Location: tests/e2e/designConfig.spec.ts:163:7

# Error details

```
Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/configuration/designs/configurator?design_id=test-design
Call log:
  - navigating to "http://localhost:9081/configuration/designs/configurator?design_id=test-design", waiting until "load"

```

# Test source

```ts
  1  | import type { Locator, Page } from '@playwright/test';
  2  | 
  3  | export class DesignConfiguratorPage {
  4  |   readonly page: Page;
  5  |   readonly appBar: Locator;
  6  |   readonly codeEditor: Locator;
  7  |   readonly categorySelector: Locator;
  8  |   readonly databaseCategory: Locator;
  9  |   readonly analyticsCategory: Locator;
  10 |   readonly modelSelector: Locator;
  11 |   readonly modelAzure: Locator;
  12 |   readonly modelContainer: Locator;
  13 |   readonly saveButton: Locator;
  14 |   readonly updateButton: Locator;
  15 | 
  16 |   constructor(page: Page) {
  17 |     this.page = page;
  18 | 
  19 |     this.appBar = page.getByTestId('design-configurator-app-bar');
  20 |     this.codeEditor = page.getByTestId('design-configurator-code-editor');
  21 |     this.categorySelector = page.getByTestId('category-selector');
  22 |     this.databaseCategory = page.getByTestId('Database');
  23 |     this.analyticsCategory = page.getByTestId('Analytics');
  24 |     this.modelSelector = page.getByTestId('model-selector');
  25 |     this.modelAzure = page.getByTestId('azure-db-for-mysql');
  26 |     this.modelContainer = page.getByTestId('model-component-list');
  27 |     this.saveButton = page.getByTestId('design-configurator-save-design-btn');
  28 |     this.updateButton = page.getByTestId('design-configurator-update-design-btn');
  29 |   }
  30 | 
  31 |   async navigateTo(designId?: string): Promise<void> {
  32 |     const query = designId ? `?design_id=${designId}` : '';
> 33 |     await this.page.goto(`/configuration/designs/configurator${query}`);
     |                     ^ Error: page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:9081/configuration/designs/configurator?design_id=test-design
  34 |   }
  35 | 
  36 |   async saveDesign(): Promise<void> {
  37 |     await this.saveButton.click();
  38 |   }
  39 | 
  40 |   async updateDesign(): Promise<void> {
  41 |     await this.updateButton.click();
  42 |   }
  43 | }
  44 | 
```