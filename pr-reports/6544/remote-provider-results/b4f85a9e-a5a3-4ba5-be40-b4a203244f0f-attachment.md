# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: auth/passkey-settings.spec.ts >> passkey settings — canonical host actions >> a failed remove stays on the passkey list with the error
- Location: e2e/auth/passkey-settings.spec.ts:211:7

# Error details

```
Test timeout of 60000ms exceeded.
```

```
Error: page.goto: Test timeout of 60000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/security/passkeys?flow=flow-id-1", waiting until "networkidle"

```

# Page snapshot

```yaml
- generic [active] [ref=e1]:
  - generic [ref=e3]:
    - banner [ref=e4]:
      - generic [ref=e7]:
        - link [ref=e9] [cursor=pointer]:
          - /url: /
          - paragraph [ref=e10]:
            - img "logo" [ref=e12]
        - generic [ref=e15] [cursor=pointer]
        - button "Login" [ref=e27] [cursor=pointer]
    - generic [ref=e29]:
      - heading [level=1]
      - tablist "scrollable auto tabs example" [ref=e32]:
        - tab "Overview" [ref=e33] [cursor=pointer]
        - tab "Tokens" [disabled] [ref=e40]
        - tab "Sessions" [disabled] [ref=e43]
        - tab "Credentials" [disabled] [ref=e47]
        - tab "Keys" [ref=e50] [cursor=pointer]
        - tab "Keychains" [disabled] [ref=e53]
    - generic [ref=e58]:
      - paragraph [ref=e59]: Passkeys let you sign in with your device instead of typing a password. Your password still works.
      - form "Authentication form" [ref=e60]:
        - button "Register passkey" [ref=e61]
        - generic [ref=e64]:
          - text: MacBook Pro
          - generic [ref=e65]: Added Nov 10, 2026
          - button "Remove passkey" [ref=e66]
        - generic [ref=e67]:
          - text: iPhone
          - generic [ref=e68]: Added Nov 12, 2026
          - button "Remove passkey" [disabled] [ref=e69]
  - alert [ref=e70]
```

# Test source

```ts
  133 |     // option b), not follow the profile landing.
  134 |     await stubPostAuthLanding(page);
  135 |     await mockApi(page, createFallbackHandlers());
  136 |     await page.route("**/api/auth/flow**", async route => {
  137 |       const url = new URL(route.request().url());
  138 |       if (url.pathname === "/api/auth/flow" && route.request().method() === "GET") {
  139 |         const body = submitted
  140 |           ? mockAuthFlowResponse({
  141 |               type: "settings",
  142 |               flowId: "flow-id-1",
  143 |               nodes: [
  144 |                 csrfNode,
  145 |                 ...passkeySettingsNodes().filter(
  146 |                   n =>
  147 |                     !(
  148 |                       n.attributes.name === "passkey_remove" &&
  149 |                       n.attributes.value === "a1b2c3d4e5f6"
  150 |                     )
  151 |                 )
  152 |               ]
  153 |             })
  154 |           : mockAuthFlowResponse({
  155 |               type: "settings",
  156 |               flowId: "flow-id-1",
  157 |               withPasskeys: true
  158 |             });
  159 |         return route.fulfill({
  160 |           status: 200,
  161 |           contentType: "application/json",
  162 |           body: JSON.stringify(body)
  163 |         });
  164 |       }
  165 |       if (
  166 |         url.pathname === "/api/auth/flow/submit" &&
  167 |         route.request().method() === "POST"
  168 |       ) {
  169 |         submitLog.push({
  170 |           url: route.request().url(),
  171 |           method: route.request().method(),
  172 |           postData: route.request().postData(),
  173 |           headers: route.request().headers()
  174 |         });
  175 |         submitted = true;
  176 |         return route.fulfill({
  177 |           status: 303,
  178 |           contentType: "text/html",
  179 |           headers: { Location: "/account/profile" },
  180 |           body: ""
  181 |         });
  182 |       }
  183 |       return route.fulfill({ status: 404, body: "" });
  184 |     });
  185 | 
  186 |     await page.goto("/security/passkeys?flow=flow-id-1", {
  187 |       waitUntil: "networkidle"
  188 |     });
  189 | 
  190 |     await page.locator("button.passkey-remove-btn").first().click();
  191 | 
  192 |     // Still on the passkey list — not on /account/profile — with the
  193 |     // removed credential gone from the re-rendered list.
  194 |     await expect(page).toHaveURL(/\/security\/passkeys\?flow=flow-id-1$/);
  195 |     await expect(page.locator(".passkey-row")).toHaveCount(1);
  196 |     await expect(page.locator(".passkey-row-name")).toHaveText("iPhone");
  197 |     await expect(page.getByText("MacBook Pro")).toHaveCount(0);
  198 | 
  199 |     expect(submitLog).toHaveLength(1);
  200 |     const body = submitLog[0].postData ?? "";
  201 |     expect(body).toContain("method=passkey");
  202 |     expect(submitBodyParam(body, "passkey_remove")).toBe("a1b2c3d4e5f6");
  203 |     expect(body).toContain("csrf_token=test-csrf-token");
  204 |     expect(submitLog[0].url).toMatch(
  205 |       /\/api\/auth\/flow\/submit\?type=settings&id=flow-id-1$/
  206 |     );
  207 | 
  208 |     stopCapture();
  209 |   });
  210 | 
  211 |   test("a failed remove stays on the passkey list with the error", async ({ page }) => {
  212 |     const stopCapture = expectNoBrowserKratosRequest(page);
  213 |     const submitLog: SubmitLogEntry[] = [];
  214 |     const errorMessage = "The passkey could not be removed.";
  215 | 
  216 |     await stubPostAuthLanding(page);
  217 |     await mockApi(page, [
  218 |       ...createAuthFlowHandlers({
  219 |         type: "settings",
  220 |         withPasskeys: true,
  221 |         submitLog,
  222 |         submitErrorFlow: mockAuthFlowResponse({
  223 |           type: "settings",
  224 |           withPasskeys: true,
  225 |           messages: [{ id: 4000001, text: errorMessage, type: "error" }]
  226 |         }),
  227 |         // Kratos's settings ui_url is /reset, not this page.
  228 |         submitErrorPath: "reset"
  229 |       }),
  230 |       ...createFallbackHandlers()
  231 |     ]);
  232 | 
> 233 |     await page.goto("/security/passkeys?flow=flow-id-1", {
      |                ^ Error: page.goto: Test timeout of 60000ms exceeded.
  234 |       waitUntil: "networkidle"
  235 |     });
  236 | 
  237 |     await page.locator("button.passkey-remove-btn").first().click();
  238 | 
  239 |     // Still on the passkey list — not bounced to /reset — with the
  240 |     // flow's error message rendered in place.
  241 |     await expect(page).toHaveURL(/\/security\/passkeys\?flow=flow-id-1$/);
  242 |     await expect(page.getByText(errorMessage)).toBeVisible();
  243 |     expect(submitLog).toHaveLength(1);
  244 | 
  245 |     stopCapture();
  246 |   });
  247 | 
  248 |   test("add-a-passkey re-renders the list in place with the new credential", async ({
  249 |     page
  250 |   }) => {
  251 |     const stopCapture = expectNoBrowserKratosRequest(page);
  252 |     const submitLog: SubmitLogEntry[] = [];
  253 |     let submitted = false;
  254 | 
  255 |     await page.addInitScript(stubCreate());
  256 |     await stubPostAuthLanding(page);
  257 |     await mockApi(page, createFallbackHandlers());
  258 |     await page.route("**/api/auth/flow**", async route => {
  259 |       const url = new URL(route.request().url());
  260 |       if (url.pathname === "/api/auth/flow" && route.request().method() === "GET") {
  261 |         const body = submitted
  262 |           ? mockAuthFlowResponse({
  263 |               type: "settings",
  264 |               flowId: "flow-id-1",
  265 |               nodes: [
  266 |                 csrfNode,
  267 |                 ...passkeySettingsNodes(),
  268 |                 passkeyRemoveNode(
  269 |                   "Security Key",
  270 |                   "2026-11-19T10:00:00Z",
  271 |                   "beefcafe1234",
  272 |                   false
  273 |                 )
  274 |               ]
  275 |             })
  276 |           : mockAuthFlowResponse({
  277 |               type: "settings",
  278 |               flowId: "flow-id-1",
  279 |               withPasskeys: true
  280 |             });
  281 |         return route.fulfill({
  282 |           status: 200,
  283 |           contentType: "application/json",
  284 |           body: JSON.stringify(body)
  285 |         });
  286 |       }
  287 |       if (
  288 |         url.pathname === "/api/auth/flow/submit" &&
  289 |         route.request().method() === "POST"
  290 |       ) {
  291 |         submitLog.push({
  292 |           url: route.request().url(),
  293 |           method: route.request().method(),
  294 |           postData: route.request().postData(),
  295 |           headers: route.request().headers()
  296 |         });
  297 |         submitted = true;
  298 |         return route.fulfill({
  299 |           status: 303,
  300 |           contentType: "text/html",
  301 |           headers: { Location: "/account/profile" },
  302 |           body: ""
  303 |         });
  304 |       }
  305 |       return route.fulfill({ status: 404, body: "" });
  306 |     });
  307 | 
  308 |     await page.goto("/security/passkeys?flow=flow-id-1", {
  309 |       waitUntil: "networkidle"
  310 |     });
  311 | 
  312 |     await page.locator("button.passkey-btn").click();
  313 | 
  314 |     // Still on the passkey list — not on /account/profile — with the
  315 |     // new credential in the re-rendered list.
  316 |     await expect(page).toHaveURL(/\/security\/passkeys\?flow=flow-id-1$/);
  317 |     await expect(page.locator(".passkey-row")).toHaveCount(3);
  318 |     await expect(page.getByText("Security Key")).toBeVisible();
  319 | 
  320 |     expect(submitLog).toHaveLength(1);
  321 |     const body = submitLog[0].postData ?? "";
  322 |     expect(body).toContain("method=passkey");
  323 |     const credential = JSON.parse(
  324 |       submitBodyParam(body, "passkey_settings_register") ?? "null"
  325 |     ) as Record<string, unknown>;
  326 |     expect(credential.id).toBe("test-credential-id");
  327 |     expect((credential.response as Record<string, unknown>).attestationObject).toBe(
  328 |       "BgcI"
  329 |     );
  330 |     expect(body).toContain("csrf_token=test-csrf-token");
  331 | 
  332 |     stopCapture();
  333 |   });
```