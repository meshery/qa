# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: models.spec.ts >> Model Workflow Tests >> Search a Model and Export it
- Location: tests/e2e/models.spec.ts:104:7

# Error details

```
Test timeout of 240000ms exceeded.
```

```
Error: locator.click: Test timeout of 240000ms exceeded.
Call log:
  - waiting for getByRole('combobox', { name: 'Model status' })
    - locator resolved to <div tabindex="0" role="combobox" aria-expanded="false" aria-haspopup="listbox" aria-label="Model status" id="91dcdec7-0421-b7b9-1985-c318a37b7d19" aria-labelledby="entity-status-select-label" class="MuiSelect-select MuiSelect-outlined MuiInputBase-input MuiOutlinedInput-input css-ajrq8n">enabled</div>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 100ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Failed to deploy Meshery Operator at the configur…</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  4 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms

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
            - heading "Settings" [level=5] [ref=e221]
          - generic [ref=e223]:
            - button "contexts" [ref=e226] [cursor=pointer]:
              - generic [ref=e227]:
                - img [ref=e228]
                - generic [ref=e229]: "576"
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
          - generic [ref=e250]:
            - tablist [ref=e254]:
              - tab "Meshery logo Overview" [ref=e255] [cursor=pointer]:
                - img "Meshery logo" [ref=e256]
                - text: Overview
              - tab "Adapters" [ref=e257] [cursor=pointer]:
                - img [ref=e258]
                - text: Adapters
              - tab "Registry" [selected] [ref=e260] [cursor=pointer]:
                - img [ref=e261]
                - text: Registry
              - tab "Operator, MeshSync & Broker" [ref=e263] [cursor=pointer]:
                - img [ref=e264]
                - text: Operator, MeshSync & Broker
              - tab "Reset" [ref=e266] [cursor=pointer]:
                - img [ref=e267]
                - text: Reset
            - generic [ref=e272]:
              - generic [ref=e274]:
                - button "Create Model" [ref=e275] [cursor=pointer]:
                  - img [ref=e277]
                  - text: Create Model
                - button "Import Model" [ref=e279] [cursor=pointer]:
                  - img [ref=e281]
                  - text: Import Model
              - generic [ref=e283]:
                - button "(1) Models" [pressed] [ref=e284] [cursor=pointer]:
                  - generic [ref=e285]: (1)
                  - text: Models
                - button "(4,148) Components" [ref=e286] [cursor=pointer]:
                  - generic [ref=e287]: (4,148)
                  - text: Components
                - button "(662) Relationships" [ref=e288] [cursor=pointer]:
                  - generic [ref=e289]: (662)
                  - text: Relationships
                - button "(4) Registrants" [ref=e290] [cursor=pointer]:
                  - generic [ref=e291]: (4)
                  - text: Registrants
                - button "(5) Connections" [ref=e292] [cursor=pointer]:
                  - generic [ref=e293]: (5)
                  - text: Connections
              - generic [ref=e294]:
                - generic [ref=e296]:
                  - generic [ref=e299]:
                    - textbox "Search" [ref=e302]: Test Model 1798878589874
                    - button "close" [ref=e303] [cursor=pointer]:
                      - img [ref=e304]
                  - tree "Models" [ref=e308]:
                    - treeitem "Test Model 1798878589874" [checked] [expanded] [ref=e309]:
                      - generic [ref=e310] [cursor=pointer]:
                        - img [ref=e312]
                        - generic [ref=e319]: Test Model 1798878589874
                      - group [ref=e320]:
                        - treeitem "v1.10.0" [ref=e323]:
                          - generic [ref=e324] [cursor=pointer]:
                            - img [ref=e326]
                            - generic [ref=e331]: v1.10.0
                - generic [ref=e334]:
                  - generic [ref=e335]:
                    - generic [ref=e337]: Test Model 1798878589874
                    - generic [ref=e338]:
                      - button "Export Model" [active] [ref=e339] [cursor=pointer]:
                        - img [ref=e340]
                        - text: Export
                      - generic [ref=e343]:
                        - combobox "Model status" [ref=e344] [cursor=pointer]: enabled
                        - textbox: enabled
                        - img
                        - group
                  - generic [ref=e345]:
                    - generic [ref=e346]:
                      - generic [ref=e348]:
                        - generic [ref=e350]:
                          - paragraph [ref=e351]: API Version
                          - generic [ref=e352]: v1.10.0
                        - generic [ref=e354]:
                          - paragraph [ref=e355]: Components
                          - generic [ref=e356]: "11"
                        - generic [ref=e358]:
                          - paragraph [ref=e359]: Registrant
                          - generic [ref=e360]: GitHub
                      - generic [ref=e362]:
                        - generic [ref=e364]:
                          - paragraph [ref=e365]: Category
                          - generic [ref=e366]: Uncategorized
                        - generic [ref=e368]:
                          - paragraph [ref=e369]: Duplicates
                          - generic [ref=e370]: "0"
                        - generic [ref=e372]:
                          - paragraph [ref=e373]: Relationships
                          - generic [ref=e374]: "0"
                    - heading "Advanced Details" [level=3] [ref=e376]:
                      - button "Advanced Details" [ref=e377] [cursor=pointer]:
                        - generic [ref=e378]: Advanced Details
                        - img [ref=e380]
        - contentinfo [ref=e382]:
          - paragraph [ref=e383]:
            - generic [ref=e384] [cursor=pointer]:
              - text: Built with
              - img [ref=e385]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e392]:
          - img [ref=e393]
          - paragraph [ref=e396]: MeshSync data handler broker is nil
          - group [ref=e398]:
            - button "Open" [ref=e399] [cursor=pointer]:
              - img [ref=e400]
            - button "Close" [ref=e404] [cursor=pointer]:
              - img [ref=e405]
        - generic [ref=e412]:
          - img [ref=e413]
          - paragraph [ref=e416]: Meshery Broker controller unavailable
          - group [ref=e418]:
            - button "Open" [ref=e419] [cursor=pointer]:
              - img [ref=e420]
            - button "Close" [ref=e424] [cursor=pointer]:
              - img [ref=e425]
        - generic [ref=e432]:
          - img [ref=e433]
          - paragraph [ref=e436]: MeshSync data handler broker is nil
          - group [ref=e438]:
            - button "Open" [ref=e439] [cursor=pointer]:
              - img [ref=e440]
            - button "Close" [ref=e444] [cursor=pointer]:
              - img [ref=e445]
        - generic [ref=e452]:
          - img [ref=e453]
          - paragraph [ref=e456]: Meshery Broker controller unavailable
          - group [ref=e458]:
            - button "Open" [ref=e459] [cursor=pointer]:
              - img [ref=e460]
            - button "Close" [ref=e464] [cursor=pointer]:
              - img [ref=e465]
        - generic [ref=e472]:
          - img [ref=e473]
          - paragraph [ref=e476]: MeshSync data handler broker is nil
          - group [ref=e478]:
            - button "Open" [ref=e479] [cursor=pointer]:
              - img [ref=e480]
            - button "Close" [ref=e484] [cursor=pointer]:
              - img [ref=e485]
        - generic [ref=e492]:
          - img [ref=e493]
          - paragraph [ref=e496]: Meshery Broker controller unavailable
          - group [ref=e498]:
            - button "Open" [ref=e499] [cursor=pointer]:
              - img [ref=e500]
            - button "Close" [ref=e504] [cursor=pointer]:
              - img [ref=e505]
        - generic [ref=e512]:
          - img [ref=e513]
          - paragraph [ref=e516]: MeshSync data handler broker is nil
          - group [ref=e518]:
            - button "Open" [ref=e519] [cursor=pointer]:
              - img [ref=e520]
            - button "Close" [ref=e524] [cursor=pointer]:
              - img [ref=e525]
        - generic [ref=e532]:
          - img [ref=e533]
          - paragraph [ref=e536]: Meshery Broker controller unavailable
          - group [ref=e538]:
            - button "Open" [ref=e539] [cursor=pointer]:
              - img [ref=e540]
            - button "Close" [ref=e544] [cursor=pointer]:
              - img [ref=e545]
        - generic [ref=e552]:
          - img [ref=e553]
          - paragraph [ref=e556]: MeshSync data handler broker is nil
          - group [ref=e558]:
            - button "Open" [ref=e559] [cursor=pointer]:
              - img [ref=e560]
            - button "Close" [ref=e564] [cursor=pointer]:
              - img [ref=e565]
        - generic [ref=e572]:
          - img [ref=e573]
          - paragraph [ref=e576]: Meshery Broker controller unavailable
          - group [ref=e578]:
            - button "Open" [ref=e579] [cursor=pointer]:
              - img [ref=e580]
            - button "Close" [ref=e584] [cursor=pointer]:
              - img [ref=e585]
  - alert [ref=e588]: Settings | Meshery
```

# Test source

```ts
  14  | };
  15  | 
  16  | // Strongly typed inline
  17  | const model_import: {
  18  |   MODEL_NAME: string;
  19  |   MODEL_URL_IMPORT: string;
  20  |   MODEL_FILE_IMPORT: string;
  21  |   MODEL_CSV_IMPORT: {
  22  |     Model_Name: string;
  23  |     Models: string;
  24  |     Components: string;
  25  |     Relationships: string;
  26  |   };
  27  | } = {
  28  |   MODEL_NAME: `test`,
  29  |   MODEL_URL_IMPORT:
  30  |     'https://raw.githubusercontent.com/meshery/meshery/master/ui/tests/e2e/assets/test.tar',
  31  |   MODEL_FILE_IMPORT: path.resolve('tests/e2e/assets/test.tar'),
  32  |   MODEL_CSV_IMPORT: {
  33  |     Model_Name: 'couchbase',
  34  |     Models: path.resolve('tests/e2e/assets/models.csv'),
  35  |     Components: path.resolve('tests/e2e/assets/components.csv'),
  36  |     Relationships: path.resolve('tests/e2e/assets/relationships.csv'),
  37  |   },
  38  | };
  39  | 
  40  | test.describe.serial('Model Workflow Tests', () => {
  41  |   // "Create a Model" (600s) and "Import a Model via CSV Import" (720s)
  42  |   // download from GitHub during the test body and extend their own timeouts via
  43  |   // test.setTimeout. The shared beforeEach calls navigateToDashboard() +
  44  |   // navigateToSettings() + waits on settings-tab-registry, each with their own
  45  |   // 120s inner timeouts. Default BASE_TIMEOUT=60s is too short for the hook on
  46  |   // slow CI. Configure 240s as the describe default so the hook has enough
  47  |   // room on every test in this group; those two tests still extend further in
  48  |   // their bodies for the GitHub fetch.
  49  |   test.describe.configure({ timeout: 240_000 });
  50  | 
  51  |   test.beforeEach(async ({ page }) => {
  52  |     const dashboardPage = new DashboardPage(page);
  53  |     await dashboardPage.navigateToDashboard();
  54  |     await dashboardPage.navigateToSettings();
  55  |     await expect(page.getByTestId('settings-tab-registry')).toBeVisible();
  56  |     await page.getByTestId('settings-tab-registry').click();
  57  |   });
  58  | 
  59  |   test('Create a Model', async ({ page }) => {
  60  |     // Model generation downloads from GitHub and can be very slow in CI.
  61  |     // test.slow() triples the default timeout (60s → 180s).
  62  |     test.slow();
  63  |     test.setTimeout(600_000);
  64  | 
  65  |     await page.getByTestId('TabBar-Button-CreateModel').click();
  66  | 
  67  |     await page.locator('#model-name').fill(model.MODEL_NAME);
  68  |     await page.locator('#model-display-name').fill(model.MODEL_DISPLAY_NAME);
  69  | 
  70  |     await page.getByTestId('UrlStepper-Button-Next').click();
  71  | 
  72  |     await expect(page.getByTestId('UrlStepper-Select-Category')).toBeVisible();
  73  |     await expect(page.getByTestId('UrlStepper-Select-Subcategory')).toBeVisible();
  74  | 
  75  |     await page.getByTestId('UrlStepper-Button-Next').click();
  76  | 
  77  |     await expect(page.getByTestId('UrlStepper-Select-Logo-Dark-Theme')).toBeVisible();
  78  |     await expect(page.getByTestId('UrlStepper-Select-Logo-Light-Theme')).toBeVisible();
  79  | 
  80  |     await expect(page.getByTestId('UrlStepper-Select-Primary-Color')).toBeVisible();
  81  |     await expect(page.getByTestId('UrlStepper-Select-Secondary-Color')).toBeVisible();
  82  |     await expect(page.getByTestId('UrlStepper-Select-Shape')).toBeVisible();
  83  | 
  84  |     await page.getByTestId('UrlStepper-Button-Next').click();
  85  | 
  86  |     await page.getByTestId('UrlStepper-Select-Source-GitHub').check();
  87  |     await page.locator('#model-url').fill(model.MODEL_URL);
  88  | 
  89  |     await page.getByTestId('UrlStepper-Button-Next').click();
  90  |     await page.getByTestId('UrlStepper-Visual-Annotation-Checkbox').check();
  91  |     await page.getByTestId('UrlStepper-Button-Next').click();
  92  | 
  93  |     await page.getByTestId('UrlStepper-Button-Generate').click();
  94  | 
  95  |     // Model generation fetches from GitHub - wait with extended timeout
  96  |     await expect(
  97  |       page.getByTestId(`ModelImportedSection-ModelHeader-${model.MODEL_NAME}`),
  98  |     ).toBeVisible({ timeout: 540_000 });
  99  |     await expect(page.getByTestId('ModelImportMessages-Wrapper')).toBeVisible();
  100 | 
  101 |     await page.getByTestId('UrlStepper-Button-Finish').click();
  102 |   });
  103 | 
  104 |   test('Search a Model and Export it', async ({ page }) => {
  105 |     await page.getByTestId('search-icon').click();
  106 |     await page.locator('#searchClick').click();
  107 |     await page.locator('#searchClick').fill(model.MODEL_DISPLAY_NAME);
  108 |     await page.getByText(model.MODEL_DISPLAY_NAME).click();
  109 | 
  110 |     const downloadPromise = page.waitForEvent('download');
  111 |     await page.getByTestId('export-model-button').click();
  112 |     const download = await downloadPromise;
  113 |     expect(download).toBeDefined();
> 114 |     await page.getByRole('combobox', { name: 'Model status' }).click();
      |                                                                ^ Error: locator.click: Test timeout of 240000ms exceeded.
  115 |     await page.getByRole('option', { name: 'ignored' }).click();
  116 |     await expect(page.getByRole('combobox', { name: 'Model status' })).toHaveText(/ignored/i);
  117 |   });
  118 | 
  119 |   test('Import a Model via File Import', async ({ page }) => {
  120 |     await page.getByTestId('TabBar-Button-ImportModel').click();
  121 |     await page.getByRole('heading', { name: 'File Import', exact: true }).click();
  122 | 
  123 |     await page.setInputFiles('input[type="file"]', model_import.MODEL_FILE_IMPORT);
  124 | 
  125 |     await page.getByRole('button', { name: 'Next' }).click();
  126 | 
  127 |     await expect(
  128 |       page.getByTestId(`ModelImportedSection-ModelHeader-${model_import.MODEL_NAME}`),
  129 |     ).toBeVisible();
  130 |     await expect(page.getByTestId('ModelImportMessages-Wrapper')).toBeVisible();
  131 |     await page.getByRole('button', { name: 'Finish' }).click();
  132 |   });
  133 | 
  134 |   test('Import a Model via Url Import', async ({ page }) => {
  135 |     await page.getByTestId('TabBar-Button-ImportModel').click();
  136 |     await page.getByRole('heading', { name: 'URL Import', exact: true }).click();
  137 | 
  138 |     await page.getByRole('textbox', { name: 'URL' }).click();
  139 |     await page.getByRole('textbox', { name: 'URL' }).fill(model_import.MODEL_URL_IMPORT);
  140 | 
  141 |     await page.getByRole('button', { name: 'Next' }).click();
  142 | 
  143 |     await expect(
  144 |       page.getByTestId(`ModelImportedSection-ModelHeader-${model_import.MODEL_NAME}`),
  145 |     ).toBeVisible();
  146 |     await expect(page.getByTestId('ModelImportMessages-Wrapper')).toBeVisible();
  147 |     await page.getByRole('button', { name: 'Finish' }).click();
  148 |   });
  149 | 
  150 |   test('Import a Model via CSV Import', async ({ page }) => {
  151 |     // models.csv fetches CRDs from GitHub, which can exceed the default 60s timeout in CI.
  152 |     test.setTimeout(720_000);
  153 | 
  154 |     await page.getByTestId('TabBar-Button-ImportModel').click();
  155 |     await page.getByRole('heading', { name: 'CSV Import', exact: true }).click();
  156 | 
  157 |     await page.getByRole('button', { name: 'Next' }).click();
  158 | 
  159 |     await page.setInputFiles('input[type="file"]', model_import.MODEL_CSV_IMPORT.Models);
  160 |     await page.getByRole('button', { name: 'Next' }).click();
  161 |     await page.setInputFiles('input[type="file"]', model_import.MODEL_CSV_IMPORT.Components);
  162 |     await page.getByRole('button', { name: 'Next' }).click();
  163 |     await page.setInputFiles('input[type="file"]', model_import.MODEL_CSV_IMPORT.Relationships);
  164 | 
  165 |     await page.getByRole('button', { name: 'Generate' }).click();
  166 | 
  167 |     // Model generation fetches from GitHub - wait with extended timeout
  168 |     await expect(
  169 |       page.getByTestId(
  170 |         `ModelImportedSection-ModelHeader-${model_import.MODEL_CSV_IMPORT.Model_Name}`,
  171 |       ),
  172 |     ).toBeVisible({ timeout: 540_000 });
  173 |     await expect(page.getByTestId('ModelImportMessages-Wrapper')).toBeVisible();
  174 |     await page.getByRole('button', { name: 'Finish' }).click();
  175 |   });
  176 | });
  177 | 
```