# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: models.spec.ts >> Model Workflow Tests >> Import a Model via CSV Import
- Location: tests/e2e/models.spec.ts:150:7

# Error details

```
Test timeout of 240000ms exceeded while running "beforeEach" hook.
```

```
Error: locator.click: Test timeout of 240000ms exceeded.
Call log:
  - waiting for getByTestId('header-menu')
    - locator resolved to <span class="css-10cdcc4" data-testid="header-menu">…</span>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div id="PRE_REACT_LOADER">…</div> intercepts pointer events
    - retrying click action
    - waiting 20ms
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 100ms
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
    - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  13 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  12 × retrying click action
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
  17 × retrying click action
       - waiting 500ms
       - waiting for element to be visible, enabled and stable
       - element is visible, enabled and stable
       - scrolling into view if needed
       - done scrolling
       - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
  3 × retrying click action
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
      - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  15 × retrying click action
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-info">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  5 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-success">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  12 × retrying click action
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-info">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  10 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  11 × retrying click action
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
      - <div data-testid="SnackbarContent-error">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  12 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-info">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
  13 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  11 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  6 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  15 × retrying click action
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
    - <div class="notistack-Snackbar go3963613292">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  3 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-message">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  13 × retrying click action
       - waiting 500ms
       - waiting for element to be visible, enabled and stable
       - element is visible, enabled and stable
       - scrolling into view if needed
       - done scrolling
       - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms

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
                - generic [ref=e229]: "606"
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
                      - paragraph [ref=e515]: a day ago
                  - listitem [ref=e516]:
                    - img [ref=e518]
                    - link "nginx.yaml" [ref=e527] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=d9cdd087-77cc-42eb-9e4f-10d9e080446e
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e529]:
                      - paragraph [ref=e530]: a day ago
                  - listitem [ref=e531]:
                    - img [ref=e533]
                    - link "nginx.yaml" [ref=e542] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=b33b8710-176c-47f4-829d-dff7789b76f1
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e544]:
                      - paragraph [ref=e545]: a day ago
                  - listitem [ref=e546]:
                    - img [ref=e548]
                    - link "nginx.yaml" [ref=e557] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=a24f30dd-cdba-4668-8737-623fa70c1544
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e559]:
                      - paragraph [ref=e560]: a day ago
                  - listitem [ref=e561]:
                    - img [ref=e563]
                    - link "nginx.yaml" [ref=e572] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=e5de2a34-5b08-4418-adad-b04f4367d430
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e574]:
                      - paragraph [ref=e575]: a day ago
                  - listitem [ref=e576]:
                    - img [ref=e578]
                    - link "nginx.yaml" [ref=e587] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=8c04a7b4-a7d2-41ed-879a-1d79c7a634e3
                    - generic "Fri, Jan 1, 2027 8:07 PM" [ref=e589]:
                      - paragraph [ref=e590]: a day ago
                  - listitem [ref=e591]:
                    - img [ref=e593]
                    - link "nginx.yaml" [ref=e602] [cursor=pointer]:
                      - /url: /extension/meshmap?mode=design&design=8099e1c9-4d18-4050-a187-7c1b46fd176a
                    - generic "Fri, Jan 1, 2027 7:47 PM" [ref=e604]:
                      - paragraph [ref=e605]: a day ago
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
                      - generic [ref=e645]:
                        - generic: "432"
                      - generic [ref=e648]:
                        - generic: "174"
                    - generic [ref=e651]:
                      - generic [ref=e652]:
                        - generic: not found
                      - generic [ref=e654]:
                        - generic: deleted
        - contentinfo [ref=e656]:
          - paragraph [ref=e657]:
            - generic [ref=e658] [cursor=pointer]:
              - text: Built with
              - img [ref=e659]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e666]:
          - img [ref=e667]
          - paragraph [ref=e670]: Meshery Broker controller unavailable
          - group [ref=e672]:
            - button "Open" [ref=e673] [cursor=pointer]:
              - img [ref=e674]
            - button "Close" [ref=e678] [cursor=pointer]:
              - img [ref=e679]
        - generic [ref=e686]:
          - img [ref=e687]
          - paragraph [ref=e690]: MeshSync data handler broker is nil
          - group [ref=e692]:
            - button "Open" [ref=e693] [cursor=pointer]:
              - img [ref=e694]
            - button "Close" [ref=e698] [cursor=pointer]:
              - img [ref=e699]
        - generic [ref=e706]:
          - img [ref=e707]
          - paragraph [ref=e710]: Meshery Broker controller unavailable
          - group [ref=e712]:
            - button "Open" [ref=e713] [cursor=pointer]:
              - img [ref=e714]
            - button "Close" [ref=e718] [cursor=pointer]:
              - img [ref=e719]
        - generic [ref=e726]:
          - img [ref=e727]
          - paragraph [ref=e730]: MeshSync data handler broker is nil
          - group [ref=e732]:
            - button "Open" [ref=e733] [cursor=pointer]:
              - img [ref=e734]
            - button "Close" [ref=e738] [cursor=pointer]:
              - img [ref=e739]
        - generic [ref=e746]:
          - img [ref=e747]
          - paragraph [ref=e750]: Meshery Broker controller unavailable
          - group [ref=e752]:
            - button "Open" [ref=e753] [cursor=pointer]:
              - img [ref=e754]
            - button "Close" [ref=e758] [cursor=pointer]:
              - img [ref=e759]
        - generic [ref=e766]:
          - img [ref=e767]
          - paragraph [ref=e770]: MeshSync data handler broker is nil
          - group [ref=e772]:
            - button "Open" [ref=e773] [cursor=pointer]:
              - img [ref=e774]
            - button "Close" [ref=e778] [cursor=pointer]:
              - img [ref=e779]
        - generic [ref=e786]:
          - img [ref=e787]
          - paragraph [ref=e790]: Meshery Broker controller unavailable
          - group [ref=e792]:
            - button "Open" [ref=e793] [cursor=pointer]:
              - img [ref=e794]
            - button "Close" [ref=e798] [cursor=pointer]:
              - img [ref=e799]
        - generic [ref=e806]:
          - img [ref=e807]
          - paragraph [ref=e810]: MeshSync data handler broker is nil
          - group [ref=e812]:
            - button "Open" [ref=e813] [cursor=pointer]:
              - img [ref=e814]
            - button "Close" [ref=e818] [cursor=pointer]:
              - img [ref=e819]
        - generic [ref=e826]:
          - img [ref=e827]
          - paragraph [ref=e830]: Meshery Broker controller unavailable
          - group [ref=e832]:
            - button "Open" [ref=e833] [cursor=pointer]:
              - img [ref=e834]
            - button "Close" [ref=e838] [cursor=pointer]:
              - img [ref=e839]
        - generic [ref=e846]:
          - img [ref=e847]
          - paragraph [ref=e850]: MeshSync data handler broker is nil
          - group [ref=e852]:
            - button "Open" [ref=e853] [cursor=pointer]:
              - img [ref=e854]
            - button "Close" [ref=e858] [cursor=pointer]:
              - img [ref=e859]
  - alert [ref=e862]
```

# Test source

```ts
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
> 178 |     await this.headerMenu.click();
      |                           ^ Error: locator.click: Test timeout of 240000ms exceeded.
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