# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: controllers-config.spec.ts >> Operator, MeshSync & Broker Settings >> Resolve each field through override, then server-wide default, then built-in
- Location: tests/e2e/controllers-config.spec.ts:523:7

# Error details

```
Error: Required-in-CI precondition failed: No connected Kubernetes connection could be registered.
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
     |           ^ Error: Required-in-CI precondition failed: No connected Kubernetes connection could be registered.
  20 |   }
  21 |   test.skip(true, reason);
  22 |   // test.skip(true, ...) always throws the skip signal; this only satisfies
  23 |   // the `never` return type if that ever changes.
  24 |   throw new Error(reason);
  25 | }
  26 | 
```