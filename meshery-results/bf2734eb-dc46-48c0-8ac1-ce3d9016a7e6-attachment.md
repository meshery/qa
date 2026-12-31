# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: extensions.spec.ts >> Extensions Section Tests >> Verify Meshery Design Embed Details
- Location: tests/e2e/extensions.spec.ts:87:9

# Error details

```
Test timeout of 180000ms exceeded.
```

```
Error: locator.click: Test timeout of 180000ms exceeded.
Call log:
  - waiting for getByTestId('design-embed-learn-more-btn')
    - locator resolved to <button tabindex="0" type="button" data-testid="design-embed-learn-more-btn" class="MuiButtonBase-root MuiButton-root MuiButton-contained MuiButton-sizeMedium MuiButton-colorPrimary css-1lxaiob">Learn More</button>
  - attempting click action
    2 × waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
    - waiting 20ms
    - waiting for element to be visible, enabled and stable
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 100ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
    - retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <div data-testid="SnackbarContent-warning">…</div> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  - retrying click action
    - waiting 500ms
    - waiting for element to be visible, enabled and stable
    - element is visible, enabled and stable
    - scrolling into view if needed
    - done scrolling
    - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
    - <button tabindex="0" type="button" aria-label="Open" class="MuiButtonBase-root MuiIconButton-root MuiIconButton-colorInherit MuiIconButton-sizeMedium toggle-notification-center css-ie3mxb">…</button> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
  2 × retrying click action
      - waiting 500ms
      - waiting for element to be visible, enabled and stable
      - element is visible, enabled and stable
      - scrolling into view if needed
      - done scrolling
      - <svg width="24" height="24" version="1.1" color="unset" font-size="unset" id="bell-icon-svg" fill="currentColor" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg" class="toggle-notification-center">…</svg> from <div class="notistack-SnackbarContainer go1453831412 go2989568495 go1141946668">…</div> subtree intercepts pointer events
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
          - link "Extensions" [active] [ref=e105] [cursor=pointer]:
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
            - heading "Extensions" [level=5] [ref=e221]
          - generic [ref=e223]:
            - button "contexts" [ref=e226] [cursor=pointer]:
              - generic [ref=e227]:
                - img [ref=e228]
                - generic [ref=e229]: "492"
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
            - generic [ref=e252]:
              - generic [ref=e253]: Kanvas
              - paragraph [ref=e254]:
                - img "Kanvas icon" [ref=e255]
                - generic [ref=e256]:
                  - generic [ref=e257]: Collaboratively design and manage your Kubernetes clusters and Cloud services. Kanvas is a visual interface for managing your infrastructure. It allows you to create, edit, and share your infrastructure as code.
                  - text: Beta
              - button "Open" [ref=e259] [cursor=pointer]
            - generic [ref=e261]:
              - generic [ref=e262]: "GitHub Action: Snapshot"
              - paragraph [ref=e263]:
                - img "GitHub Logo" [ref=e264]
                - generic [ref=e265]: Connect to your GitHub repo and see changes pull request-to-pull request. Get snapshots of your infrastructure directly in your PRs.
              - button "Enable" [ref=e267] [cursor=pointer]
            - generic [ref=e269]:
              - generic [ref=e270]: "GitHub Action: Performance Analysis"
              - paragraph [ref=e271]:
                - img "Meshery Performance Logo" [ref=e272]
                - generic [ref=e273]: Characterize the performance of your services using Meshery's performance analysis GitHub Action to benchmark and visually compare percentiles (e.g. P99) over time.
              - button "Enable" [ref=e275] [cursor=pointer]
            - generic [ref=e277]:
              - generic [ref=e278]: Snapshot Helm Plugin
              - paragraph [ref=e279]:
                - img "Helm Chart Logo" [ref=e280]
                - generic [ref=e281]: The Snapshot Helm Plugin allows you to generate a visual snapshot of your Helm charts directly from the command line. It simplifies the process of creating Meshery Snapshots, providing a visual representation of packaged Helm charts.
              - button "Learn More" [ref=e283] [cursor=pointer]
            - generic [ref=e285]:
              - generic [ref=e286]: Meshery Docker Extension
              - paragraph [ref=e287]:
                - img "Docker Logo" [ref=e288]
                - generic [ref=e289]: Connect Meshery to your Kubernetes cluster via Docker Desktop and let MeshSync discover your clusters. Use no-code designer to collaboratively design and manage your infrastructure with ready-made patterns from Meshery Catalog.
              - button "Download" [ref=e291] [cursor=pointer]
            - generic [ref=e293]:
              - generic [ref=e294]: Meshery Design Embed
              - paragraph [ref=e295]:
                - img "Meshery Design Logo" [ref=e296]
                - generic [ref=e297]: Meshery Design Embedding lets you export designs in an interactive format that seamlessly integrates with websites, blogs, and platforms using HTML, CSS, and JavaScript, making it easy to share with stakeholders.
              - button "Learn More" [ref=e299] [cursor=pointer]
            - generic [ref=e301]:
              - generic [ref=e302]: Meshery Cloud
              - paragraph [ref=e303]:
                - img "Cloud Logo" [ref=e304]
                - generic [ref=e305]: A comprehensive platform offering identity and collaboration services, private catalogs, GitOps, and multi-Meshery management. Leverage its extensible authorization framework and organizational hierarchy for streamlined cloud infrastructure management.
              - button "Learn More" [ref=e307] [cursor=pointer]
            - generic [ref=e309]:
              - generic [ref=e310]: Kubectl Plugin for Snapshots
              - paragraph [ref=e311]:
                - img "Kubectl Plugin Logo" [ref=e312]
                - generic [ref=e313]: Generate visual snapshots of your Kubernetes manifests directly from kubectl. Cluster configurations and workflows with snapshots. Receive snapshots via email or get instant terminal URL display.
              - button "Learn More" [ref=e315] [cursor=pointer]
            - generic [ref=e317]:
              - generic [ref=e318]: Kubectl Plugin for MeshSync Snapshot
              - paragraph [ref=e319]:
                - img "MeshSync Logo" [ref=e320]
                - generic [ref=e321]: Capture cluster state directly from kubectl with simplified networking and access requirements. Generate MeshSync snapshots for offline management and visualization in Meshery Server, without requiring full Meshery Operator deployment.
              - button "Learn More" [ref=e323] [cursor=pointer]
            - generic [ref=e325]:
              - generic [ref=e326]: Meshery Academy
              - paragraph [ref=e327]:
                - img "Meshery Academy Logo" [ref=e328]
                - generic [ref=e329]: Meshery Academy is a platform that provides a comprehensive learning experience for anyone beginning their journey into Meshery and cloud native infrastructure.
              - button "Learn More" [ref=e331] [cursor=pointer]
            - generic [ref=e333]:
              - generic [ref=e334]: DigitalOcean Academy
              - paragraph [ref=e335]:
                - img "DigitalOcean Academy Logo" [ref=e336]
                - generic [ref=e337]: DigitalOcean Academy is a platform that provides a comprehensive learning experience for anyone beginning their journey into DigitalOcean and cloud native infrastructure.
              - button "Learn More" [ref=e339] [cursor=pointer]
            - generic [ref=e341]:
              - generic [ref=e342]: Shape Builder
              - paragraph [ref=e343]:
                - img "Shape Builder Logo" [ref=e344]
                - generic [ref=e345]: A Meshery extension for creating custom polygon shapes for Meshery components.
              - button "Learn More" [ref=e347] [cursor=pointer]
            - generic [ref=e349]:
              - generic [ref=e350]: Meshery Catalog
              - paragraph [ref=e351]:
                - img [ref=e352]
                - generic [ref=e357]: Enable access to the cloud native catalog, supporting design patterns, WebAssembly filters (soon), and OPA policies (soon). Import any catalog item and customize.
              - generic [ref=e358]:
                - heading "Explore the Meshery Catalog" [level=6] [ref=e359]:
                  - text: Explore the
                  - link "Meshery Catalog" [ref=e360] [cursor=pointer]:
                    - /url: https://meshery.io/catalog
                - switch [checked] [ref=e363] [cursor=pointer]
            - generic [ref=e367]:
              - generic [ref=e368]: Meshery Adapter for Istio
              - generic [ref=e369]:
                - img [ref=e370]
                - generic [ref=e371]: Deploy the Meshery Adapter for Istio in order to enable deeper lifecycle management of Istio.
              - generic [ref=e372]:
                - heading "Open Adapter docs" [level=6] [ref=e373]:
                  - link "Open Adapter docs" [ref=e374] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e378] [cursor=pointer]
            - generic [ref=e382]:
              - generic [ref=e383]: Meshery Adapter for Linkerd
              - generic [ref=e384]:
                - img [ref=e385]
                - generic [ref=e386]: Deploy the Meshery Adapter for Linkerd in order to enable deeper lifecycle management of Linkerd.
              - generic [ref=e387]:
                - heading "Open Adapter docs" [level=6] [ref=e388]:
                  - link "Open Adapter docs" [ref=e389] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e393] [cursor=pointer]
            - generic [ref=e397]:
              - generic [ref=e398]: Meshery Adapter for Consul
              - generic [ref=e399]:
                - img [ref=e400]
                - generic [ref=e401]: Deploy the Meshery Adapter for Consul in order to enable deeper lifecycle management of Consul.
              - generic [ref=e402]:
                - heading "Open Adapter docs" [level=6] [ref=e403]:
                  - link "Open Adapter docs" [ref=e404] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e408] [cursor=pointer]
            - generic [ref=e412]:
              - generic [ref=e413]: Meshery Adapter for Network Service Mesh
              - generic [ref=e414]:
                - img [ref=e415]
                - generic [ref=e416]: Deploy the Meshery Adapter for Network Service Mesh in order to enable deeper lifecycle management of Network Service Mesh.
              - generic [ref=e417]:
                - heading "Open Adapter docs" [level=6] [ref=e418]:
                  - link "Open Adapter docs" [ref=e419] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e423] [cursor=pointer]
            - generic [ref=e427]:
              - generic [ref=e428]: Meshery Adapter for Traefik Mesh
              - generic [ref=e429]:
                - img [ref=e430]
                - generic [ref=e431]: Deploy the Meshery Adapter for Traefik Mesh in order to enable deeper lifecycle management of Traefik Mesh.
              - generic [ref=e432]:
                - heading "Open Adapter docs" [level=6] [ref=e433]:
                  - link "Open Adapter docs" [ref=e434] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e438] [cursor=pointer]
            - generic [ref=e442]:
              - generic [ref=e443]: Meshery Adapter for Kuma
              - generic [ref=e444]:
                - img [ref=e445]
                - generic [ref=e446]: Deploy the Meshery Adapter for Kuma in order to enable deeper lifecycle management of Kuma.
              - generic [ref=e447]:
                - heading "Open Adapter docs" [level=6] [ref=e448]:
                  - link "Open Adapter docs" [ref=e449] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e453] [cursor=pointer]
            - generic [ref=e457]:
              - generic [ref=e458]: Meshery Adapter for Cilium Service Mesh
              - generic [ref=e459]:
                - img [ref=e460]
                - generic [ref=e461]: Deploy the Meshery Adapter for Cilium Service Mesh in order to enable deeper lifecycle management of Cilium Service Mesh.
              - generic [ref=e462]:
                - heading "Open Adapter docs" [level=6] [ref=e463]:
                  - link "Open Adapter docs" [ref=e464] [cursor=pointer]:
                    - /url: https://docs.meshery.io/concepts/architecture/adapters
                - switch [ref=e468] [cursor=pointer]
        - contentinfo [ref=e471]:
          - paragraph [ref=e472]:
            - generic [ref=e473] [cursor=pointer]:
              - text: Built with
              - img [ref=e474]
              - text: by the Meshery Community
      - generic:
        - generic [ref=e481]:
          - img [ref=e482]
          - paragraph [ref=e485]: Meshery Broker controller unavailable
          - group [ref=e487]:
            - button "Open" [ref=e488] [cursor=pointer]:
              - img [ref=e489]
            - button "Close" [ref=e493] [cursor=pointer]:
              - img [ref=e494]
        - generic [ref=e501]:
          - img [ref=e502]
          - paragraph [ref=e505]: MeshSync data handler broker is nil
          - group [ref=e507]:
            - button "Open" [ref=e508] [cursor=pointer]:
              - img [ref=e509]
            - button "Close" [ref=e513] [cursor=pointer]:
              - img [ref=e514]
        - generic [ref=e521]:
          - img [ref=e522]
          - paragraph [ref=e525]: Meshery Broker controller unavailable
          - group [ref=e527]:
            - button "Open" [ref=e528] [cursor=pointer]:
              - img [ref=e529]
            - button "Close" [ref=e533] [cursor=pointer]:
              - img [ref=e534]
        - generic [ref=e541]:
          - img [ref=e542]
          - paragraph [ref=e545]: MeshSync data handler broker is nil
          - group [ref=e547]:
            - button "Open" [ref=e548] [cursor=pointer]:
              - img [ref=e549]
            - button "Close" [ref=e553] [cursor=pointer]:
              - img [ref=e554]
        - generic [ref=e561]:
          - img [ref=e562]
          - paragraph [ref=e565]: Meshery Broker controller unavailable
          - group [ref=e567]:
            - button "Open" [ref=e568] [cursor=pointer]:
              - img [ref=e569]
            - button "Close" [ref=e573] [cursor=pointer]:
              - img [ref=e574]
        - generic [ref=e581]:
          - img [ref=e582]
          - paragraph [ref=e585]: MeshSync data handler broker is nil
          - group [ref=e587]:
            - button "Open" [ref=e588] [cursor=pointer]:
              - img [ref=e589]
            - button "Close" [ref=e593] [cursor=pointer]:
              - img [ref=e594]
        - generic [ref=e601]:
          - img [ref=e602]
          - paragraph [ref=e605]: Meshery Broker controller unavailable
          - group [ref=e607]:
            - button "Open" [ref=e608] [cursor=pointer]:
              - img [ref=e609]
            - button "Close" [ref=e613] [cursor=pointer]:
              - img [ref=e614]
        - generic [ref=e621]:
          - img [ref=e622]
          - paragraph [ref=e625]: MeshSync data handler broker is nil
          - group [ref=e627]:
            - button "Open" [ref=e628] [cursor=pointer]:
              - img [ref=e629]
            - button "Close" [ref=e633] [cursor=pointer]:
              - img [ref=e634]
        - generic [ref=e641]:
          - img [ref=e642]
          - paragraph [ref=e645]: Meshery Broker controller unavailable
          - group [ref=e647]:
            - button "Open" [ref=e648] [cursor=pointer]:
              - img [ref=e649]
            - button "Close" [ref=e653] [cursor=pointer]:
              - img [ref=e654]
        - generic [ref=e661]:
          - img [ref=e662]
          - paragraph [ref=e665]: MeshSync data handler broker is nil
          - group [ref=e667]:
            - button "Open" [ref=e668] [cursor=pointer]:
              - img [ref=e669]
            - button "Close" [ref=e673] [cursor=pointer]:
              - img [ref=e674]
  - alert [ref=e677]: Extensions | Meshery
```

# Test source

```ts
  127 |     const navigatorExtensions = capabilities?.extensions?.navigator;
  128 |     return (
  129 |       Array.isArray(navigatorExtensions) &&
  130 |       navigatorExtensions.some((item: { show?: boolean } | null | undefined) => Boolean(item?.show))
  131 |     );
  132 |   }
  133 | 
  134 |   async hasPerformanceAnalysis(): Promise<boolean> {
  135 |     return (await this.performanceHeading.count()) > 0;
  136 |   }
  137 | 
  138 |   async hasDockerExtension(): Promise<boolean> {
  139 |     return (await this.dockerExtensionHeading.count()) > 0;
  140 |   }
  141 | 
  142 |   async hasDesignEmbed(): Promise<boolean> {
  143 |     return (await this.designEmbedLearnMoreBtn.count()) > 0;
  144 |   }
  145 | 
  146 |   async hasIstioAdapterDocs(): Promise<boolean> {
  147 |     return (await this.adapterDocsIstioLink.count()) > 0;
  148 |   }
  149 | 
  150 |   async verifyPerformanceAnalysisDetails(): Promise<void> {
  151 |     await expect(this.performanceHeading).toBeVisible();
  152 |     await expect(this.performanceEnableBtn).toBeVisible();
  153 |     await expect(this.performanceEnableBtn).toBeEnabled();
  154 |   }
  155 | 
  156 |   async getCatalogPreference(): Promise<boolean | undefined> {
  157 |     const response = await this.page.request.get(USER_PREFERENCES_PATH);
  158 |     await expect(response).toBeOK();
  159 |     const preferences = await response.json();
  160 |     return preferences?.usersExtensionPreferences?.catalogContent;
  161 |   }
  162 | 
  163 |   async toggleCatalog(checked: boolean): Promise<void> {
  164 |     const preferencesUrl = new URL(USER_PREFERENCES_PATH, this.page.url()).href;
  165 |     const { promise: write, resolve, reject } = Promise.withResolvers<Response>();
  166 |     const onWriteSettled = (request: Request) => {
  167 |       if (
  168 |         request.url() === preferencesUrl &&
  169 |         request.method() === 'POST' &&
  170 |         request.postDataJSON()?.usersExtensionPreferences?.catalogContent === checked
  171 |       ) {
  172 |         void waitForPreferenceWrite(request).then(resolve, reject);
  173 |       }
  174 |     };
  175 | 
  176 |     this.page.on('requestfinished', onWriteSettled);
  177 |     this.page.on('requestfailed', onWriteSettled);
  178 |     const timeout = setTimeout(() => {
  179 |       reject(new Error(`Timed out waiting for the Catalog preference write to ${checked}`));
  180 |     }, CATALOG_WRITE_TIMEOUT);
  181 |     const [response] = await Promise.all([
  182 |       write,
  183 |       this.catalogToggleSwitch.click({ timeout: CATALOG_WRITE_TIMEOUT }),
  184 |     ]).finally(() => {
  185 |       clearTimeout(timeout);
  186 |       this.page.off('requestfinished', onWriteSettled);
  187 |       this.page.off('requestfailed', onWriteSettled);
  188 |     });
  189 | 
  190 |     expect(response.ok(), `Catalog preference write returned HTTP ${response.status()}`).toBe(true);
  191 |     const preferences = await response.json();
  192 |     expect(preferences?.usersExtensionPreferences?.catalogContent).toBe(checked);
  193 |     await expect(this.catalogToggleSwitch).toBeChecked({ checked, timeout: CATALOG_WRITE_TIMEOUT });
  194 |   }
  195 | 
  196 |   async verifyExtensionNavItemsUseTopLevelLayout(): Promise<void> {
  197 |     await expect(this.extensionNavRegion).toBeVisible();
  198 |     await expect(this.extensionRootNavItems.first()).toBeVisible();
  199 |     await expect(this.extensionRegionTopLevelLists).toHaveCount(0);
  200 |   }
  201 | 
  202 |   normalizeUrl(url: string): string {
  203 |     const parsedUrl = new URL(url);
  204 |     const normalizedPath = parsedUrl.pathname.replace(/\/+$/, '') || '/';
  205 |     return `${parsedUrl.origin}${normalizedPath}${parsedUrl.search}${parsedUrl.hash}`;
  206 |   }
  207 | 
  208 |   async verifyNewTab(locator: Locator, expectedUrl: string): Promise<void> {
  209 |     const href = await locator.getAttribute('href');
  210 | 
  211 |     if (href) {
  212 |       expect(href).not.toBe('');
  213 |       expect(this.normalizeUrl(href)).toBe(this.normalizeUrl(expectedUrl));
  214 |       return;
  215 |     }
  216 | 
  217 |     await this.page.evaluate(() => {
  218 |       window.__mesheryOpenedUrl = null;
  219 |       // Save original window.open so it can be restored after the check.
  220 |       window.__mesheryOriginalOpen = window.open;
  221 |       window.open = (...args) => {
  222 |         window.__mesheryOpenedUrl = args[0] != null ? String(args[0]) : null;
  223 |         return null;
  224 |       };
  225 |     });
  226 | 
> 227 |     await locator.click();
      |                   ^ Error: locator.click: Test timeout of 180000ms exceeded.
  228 | 
  229 |     try {
  230 |       await expect
  231 |         .poll(async () => {
  232 |           const openedUrl = await this.page.evaluate(() => window.__mesheryOpenedUrl ?? null);
  233 |           return openedUrl ? this.normalizeUrl(openedUrl) : null;
  234 |         })
  235 |         .toBe(this.normalizeUrl(expectedUrl));
  236 |     } finally {
  237 |       await this.page.evaluate(() => {
  238 |         if (window.__mesheryOriginalOpen) {
  239 |           window.open = window.__mesheryOriginalOpen;
  240 |           delete window.__mesheryOriginalOpen;
  241 |         }
  242 |       });
  243 |     }
  244 |   }
  245 | }
  246 | 
```