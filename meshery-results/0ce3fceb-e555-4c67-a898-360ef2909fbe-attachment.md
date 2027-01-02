# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: controllers-config.spec.ts >> Operator, MeshSync & Broker Settings >> Store only the fields set through the server-wide editor
- Location: tests/e2e/controllers-config.spec.ts:225:7

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.click: Test timeout of 180000ms exceeded.
Call log:
  - waiting for locator('//p[normalize-space(text())="Broker version"]/../..').locator('..').locator('xpath=.//p[normalize-space(text())="Service type"]/../..').getByRole('combobox')
    - locator resolved to <div id="_r_1u_" tabindex="0" role="combobox" aria-expanded="false" aria-haspopup="listbox" class="MuiSelect-select MuiSelect-outlined MuiInputBase-input MuiOutlinedInput-input css-ajrq8n">Inherit (ClusterIP)</div>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  7 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  6 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  6 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Failed to deploy Meshery Operator at the configur…</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Failed to apply the controllers configuration to …</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  5 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  5 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  5 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  5 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-CollapseWrapper">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  6 × retrying click action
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>MeshSync data handler broker is nil</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <p>Meshery Broker controller unavailable</p> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  7 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms

```

# Test source

```ts
  121 | export async function putServerDefaults(
  122 |   request: APIRequestContext,
  123 |   body: ConfigDoc,
  124 | ): Promise<ConfigDoc> {
  125 |   const response = await request.put(SYSTEM_CONFIG_API, { data: body });
  126 |   expect(
  127 |     response.status(),
  128 |     `PUT ${SYSTEM_CONFIG_API} returned ${response.status()}: ${await response.text()}`,
  129 |   ).toBe(200);
  130 |   return response.json();
  131 | }
  132 | 
  133 | /** Clear the server-wide layer so each case starts from the built-in defaults. */
  134 | export const clearServerDefaults = (request: APIRequestContext) => putServerDefaults(request, {});
  135 | 
  136 | const connectionConfigApi = (connectionId: string) =>
  137 |   `${CONNECTIONS_API}/${connectionId}/controllers/config`;
  138 | 
  139 | export async function getConnectionConfig(
  140 |   request: APIRequestContext,
  141 |   connectionId: string,
  142 | ): Promise<LayeredConfig> {
  143 |   const response = await request.get(connectionConfigApi(connectionId));
  144 |   expect(
  145 |     response.status(),
  146 |     `GET connection controllers config returned ${response.status()}: ${await response.text()}`,
  147 |   ).toBe(200);
  148 |   return response.json();
  149 | }
  150 | 
  151 | export async function putConnectionConfig(
  152 |   request: APIRequestContext,
  153 |   connectionId: string,
  154 |   body: ConfigDoc,
  155 | ): Promise<LayeredConfig> {
  156 |   const response = await request.put(connectionConfigApi(connectionId), { data: body });
  157 |   expect(
  158 |     response.status(),
  159 |     `PUT connection controllers config returned ${response.status()}: ${await response.text()}`,
  160 |   ).toBe(200);
  161 |   return response.json();
  162 | }
  163 | 
  164 | export type KubernetesConnection = { id: string; name: string; status: string };
  165 | 
  166 | /**
  167 |  * Kubernetes connections known to this server. The per-connection layer is a row
  168 |  * in the connections table, so cases that exercise it need a registered
  169 |  * connection but not a reachable cluster - a connection in any state carries an
  170 |  * override. Only the propagation case additionally requires `connected`.
  171 |  */
  172 | export async function kubernetesConnections(
  173 |   request: APIRequestContext,
  174 | ): Promise<KubernetesConnection[]> {
  175 |   const response = await request.get(`${CONNECTIONS_API}?page=0&pagesize=100`);
  176 |   if (response.status() !== 200) return [];
  177 |   const body = await response.json();
  178 |   const connections: Record<string, string>[] = body?.connections ?? [];
  179 |   return (
  180 |     connections
  181 |       // A deleted connection stays listed with status `deleted` but has no
  182 |       // state machine any more; resolving against it is what made the
  183 |       // per-connection PUT fail with a 500 after the lifecycle delete test
  184 |       // ran first on the same shard.
  185 |       .filter((connection) => connection.kind === 'kubernetes' && connection.status !== 'deleted')
  186 |       .map((connection) => ({
  187 |         id: connection.id,
  188 |         name: connection.name,
  189 |         status: connection.status,
  190 |       }))
  191 |   );
  192 | }
  193 | 
  194 | // --- Locating controls in the rendered editor -------------------------------
  195 | //
  196 | // Field labels are Typography (a bare `<p>`), not `<label for>`, so they cannot
  197 | // be reached through getByLabel. Each label sits in a Box next to its control
  198 | // inside one grid item, and every field of a section shares one grid container -
  199 | // which is what tells the MeshSync "Replicas" field from the Broker one without
  200 | // depending on DOM order.
  201 | 
  202 | /** Quote a label for use as an XPath string literal. */
  203 | const xpathLiteral = (value: string): string => `"${value}"`;
  204 | 
  205 | export const fieldByLabel = (page: Page, label: string): Locator =>
  206 |   page.locator(`xpath=//p[normalize-space(text())=${xpathLiteral(label)}]/../..`);
  207 | 
  208 | /** The grid container holding every field of the section `uniqueLabel` is in. */
  209 | const sectionGrid = (page: Page, uniqueLabel: string): Locator =>
  210 |   fieldByLabel(page, uniqueLabel).locator('xpath=..');
  211 | 
  212 | export const fieldIn = (grid: Locator, label: string): Locator =>
  213 |   grid.locator(`xpath=.//p[normalize-space(text())=${xpathLiteral(label)}]/../..`);
  214 | 
  215 | export const operatorGrid = (page: Page) => sectionGrid(page, 'Operator version');
  216 | export const meshsyncGrid = (page: Page) => sectionGrid(page, 'MeshSync version');
  217 | export const brokerGrid = (page: Page) => sectionGrid(page, 'Broker version');
  218 | 
  219 | /** Pick an option from a Sistent/MUI select by its exact visible text. */
  220 | export async function chooseOption(page: Page, control: Locator, option: string): Promise<void> {
> 221 |   await control.click();
      |                 ^ Error: locator.click: Test timeout of 180000ms exceeded.
  222 |   await page.getByRole('option', { name: option, exact: true }).click();
  223 |   // The listbox is a portal that intercepts pointer events until it unmounts.
  224 |   await expect(page.getByRole('listbox')).toHaveCount(0);
  225 | }
  226 | 
  227 | /** Wait for the server-wide defaults GET that hydrates the editor. */
  228 | export const waitForDefaultsLoad = (page: Page) =>
  229 |   page.waitForResponse(
  230 |     (response) =>
  231 |       response.request().method() === 'GET' &&
  232 |       response.url().includes(SYSTEM_CONFIG_API) &&
  233 |       response.status() === 200,
  234 |   );
  235 | 
  236 | /** Wait for the save PUT the editor issues. */
  237 | const waitForDefaultsSave = (page: Page) =>
  238 |   page.waitForResponse(
  239 |     (response) =>
  240 |       response.request().method() === 'PUT' && response.url().includes(SYSTEM_CONFIG_API),
  241 |   );
  242 | 
  243 | /** Deep-link straight to Settings -> Operator, MeshSync & Broker. */
  244 | export async function openControllersSettings(page: Page): Promise<void> {
  245 |   const loaded = waitForDefaultsLoad(page);
  246 |   await page.goto('/settings?settingsCategory=Controllers', { waitUntil: 'domcontentloaded' });
  247 |   await expect(
  248 |     page.getByRole('heading', { name: 'Meshery Operator, MeshSync & Broker' }),
  249 |   ).toBeVisible();
  250 |   await loaded;
  251 |   // The mode banner is the first thing the form renders, so its presence means
  252 |   // the editor is mounted with a resolved governing mode rather than mid-hydration.
  253 |   await expect(page.getByTestId('controllers-config-mode-banner')).toBeVisible();
  254 | }
  255 | 
  256 | /**
  257 |  * Save the editor and return the document the server stored.
  258 |  *
  259 |  * The save does not settle when the PUT resolves. `useControllersConfigDraft`
  260 |  * clears `dirty` at that point, which re-seeds the draft from the RTK query
  261 |  * cache - still holding the pre-save document - and the editor briefly shows
  262 |  * every field back on Inherit. The mutation invalidates
  263 |  * `Meshery_Controllers_Configuration_controllers`, so the refetch that follows
  264 |  * is what puts the saved values back on the form. Editing before it lands edits
  265 |  * a form that is about to be overwritten, and a `fill('')` into an already-blank
  266 |  * control then produces no change event at all - leaving the Save button
  267 |  * disabled with nothing to explain why. Waiting for the refetch is the real
  268 |  * settle point.
  269 |  */
  270 | export async function saveDefaults(page: Page): Promise<ConfigDoc> {
  271 |   const saved = waitForDefaultsSave(page);
  272 |   const resettled = waitForDefaultsLoad(page);
  273 |   await page.getByTestId('controllers-config-save').click();
  274 |   const response = await saved;
  275 |   expect(
  276 |     response.status(),
  277 |     `save PUT returned ${response.status()} ${response.statusText()} - body: ${await response.text()}`,
  278 |   ).toBe(200);
  279 |   // A test that saves more than once accumulates success toasts, and the
  280 |   // previous one need not have dismissed before the next arrives. An unscoped
  281 |   // getByText then matches both and fails on strict mode - not because the save
  282 |   // did not succeed, but because it succeeded twice. Assert the first match:
  283 |   // the presence of the confirmation is the signal, not its cardinality.
  284 |   await expect(
  285 |     page.getByText('Server-wide controllers configuration defaults saved').first(),
  286 |   ).toBeVisible();
  287 |   await resettled;
  288 |   return response.json();
  289 | }
  290 | 
  291 | /**
  292 |  * The only Kubernetes context this spec may register or write to: the
  293 |  * provisioned e2e cluster. CI provisions Kind as `kind-cluster`, whose
  294 |  * context is `kind-kind-cluster`; a local run may name its own throwaway
  295 |  * test context explicitly. Anything else in the host kubeconfig is the
  296 |  * developer's real cluster and must never be registered, selected, or
  297 |  * written to by these cases.
  298 |  */
  299 | const PROVISIONED_CONTEXT = process.env.E2E_KUBERNETES_CONTEXT || 'kind-kind-cluster';
  300 | // Deliberately does not contain the provisioned context name: the lifecycle
  301 | // cases search by that name, and a fixture name containing it as a substring
  302 | // could be selected by their row search depending on shard ordering.
  303 | const OWN_CONNECTION_NAME = 'controllers-config-e2e';
  304 | 
  305 | type KubeconfigEntry = { name: string; [key: string]: unknown };
  306 | type Kubeconfig = {
  307 |   contexts?: (KubeconfigEntry & { context?: Record<string, unknown> })[];
  308 |   clusters?: (KubeconfigEntry & { cluster?: Record<string, unknown> })[];
  309 |   users?: (KubeconfigEntry & { user?: Record<string, unknown> })[];
  310 | };
  311 | 
  312 | /**
  313 |  * A connected Kubernetes connection this spec owns, registering one from
  314 |  * the provisioned test context when it is not connected yet.
  315 |  *
  316 |  * The per-connection cases must not depend on a connection another spec
  317 |  * file created: shard assignment is not a contract (the files can land on
  318 |  * different runners), and on the same shard the connection lifecycle
  319 |  * delete test may already have deleted that connection, leaving a row
  320 |  * with no state machine that the per-connection PUT then fails against
  321 |  * with a 500. Registering here makes each case self-sufficient wherever
```