# How PinMe was built with Kiro

Everything here can be checked in [`.kiro/`](.kiro).

## At a glance

| Kiro feature | Where | What it did |
| --- | --- | --- |
| Spec (requirements-first) | [`.kiro/specs/pinme-burnable-pin-messenger/`](.kiro/specs/pinme-burnable-pin-messenger) | 25 requirements with 227 acceptance criteria, a design with 39 correctness properties, and 117 tasks across 14 steps, all done |
| Steering | [`.kiro/steering/`](.kiro/steering) (6 files) | Security, crypto, protocol, Durable Object, Cloudflare and UI rules, each loaded only where it applies |
| Agent hooks | [`.kiro/hooks/pinme-guards.json`](.kiro/hooks/pinme-guards.json) (4 hooks) | Property tests, a security review, protocol drift checks and lint, run automatically while the agent works |
| Property-based testing | 30 `*.property.test.ts` files (fast-check) | Each correctness property in the design is a test run against generated inputs |

## The spec

The spec is requirements-first (`.config.kiro`).

**Requirements** (`requirements.md`) open with a glossary, so words like `PinMailbox`, `Burned_PIN`, `Signed_Request` and `Delivery_Marker` mean exactly one thing everywhere after. The 25 requirements have 227 acceptance criteria written as WHEN/IF ... THE ... SHALL statements. Several of them limit what the server is allowed to know, not only what the app does. For example: no data may link two PINs of the same person, and the server deletes ciphertext after delivery. Requirements 21 to 24 (groups, forward secrecy, encrypted backup, installable app) were marked optional so the core shipped first. Requirement 25 describes the two-window demo flow in testable terms.

**Design** (`design.md`) starts with a research summary that cites Cloudflare, libsodium, Drizzle and TanStack docs. Hibernating WebSockets, DO-to-DO calls and Ed25519 in WebCrypto were looked up before any code was written. A decisions table gives the reason for each choice, and 39 numbered correctness properties each trace back to acceptance criteria.

**Tasks** (`tasks.md`) follow the build order: scaffold and echo Durable Object, shared protocol, Neon directory, onboarding, crypto, handshake, invites, chat, receipts and typing, PING, status and broadcast, burn, barcodes, polish. Every task cites the acceptance criteria it covers. Checkpoints after steps 5, 8, 12 and 14 run the whole suite before work continues.

Kiro ran all 117 tasks in one session on 8 November 2026, from 16:45 to 19:04 UTC. Its own record of every task run and property-test result is in `tasks.meta.json`.

## Steering

The spec's own task 1.4 wrote the steering files, so every later task ran with them in place. Each file is scoped to the code it governs:

| File | Included | Rules |
| --- | --- | --- |
| `security.md` | always | Private keys never leave IndexedDB, server code logs only through `safeLog`, fail closed, no phone or email fields, nothing links two PINs of one owner |
| `protocol.md` | `src/{shared,durable,server}/**` | Exactly eleven message types, every size and rate limit, every error code |
| `durable-objects.md` | `src/{durable/**,worker.ts}` | Hibernation API, state in socket attachments and storage, alarms, contacts-only relay |
| `crypto.md` | `src/client/crypto/**` | libsodium only here, fresh 24-byte nonces, Ed25519 signing, no key logging |
| `bbm-ui.md` | `src/{routes,components}/**` | BBM-style layout, 4.5:1 contrast, 320 to 1920 px, reduced motion for the burn ghost, no BlackBerry artwork |
| `cloudflare.md` | auto, by description | Wrangler bindings and migrations, secrets, Neon on Workers |

Task 1.5 then made the most important rules machine-checked. ESLint's `no-restricted-imports` allows libsodium only in `src/client/crypto` and IndexedDB only in `src/client/storage`, and `no-console` covers server code. A steering rule tells the agent what to do. A lint rule fails the build when it doesn't.

## Agent hooks

[`.kiro/hooks/pinme-guards.json`](.kiro/hooks/pinme-guards.json):

| Hook | Trigger | Action |
| --- | --- | --- |
| Property tests on shared logic | agent saves `src/shared` or `src/client/crypto` | runs those unit and property tests |
| Security guard | agent saves `src/server`, `src/durable`, `src/db` or `src/worker.ts` | asks the agent to review the edit against `security.md` and `protocol.md` and fix what it finds |
| Protocol and spec stay in sync | agent saves `protocol.ts` or `limits.ts` | asks the agent to reconcile the code, the steering doc and the design |
| Lint before finishing | agent stops | runs `pnpm lint` |

## Property-based testing

Each of the 39 design properties became a property-test task, and Kiro recorded all 39 as passing. Some examples:

- `protocol.roundtrip`: serialize then parse returns an equal value for every message type
- `tamper`: changing any byte of a signed request makes verification fail
- `burn.idempotence`: burning a PIN twice leaves the same state as burning it once
- `ratelimit`: the sliding window never lets more than the limit through in any window
- `encryption` and `nonce`: decryption round-trips and nonces never repeat

`pnpm test` runs 369 tests in 94 files. `pnpm test:e2e` runs the Requirement 25 demo flow in two real browser windows. It then checks that no message text or PIN label appears anywhere in the captured network traffic or in the database.

## After the spec

The optional requirements (installable app, encrypted backup, groups, forward secrecy) and a redesign were built afterwards in Kiro chat sessions. They sit on the extension points the design left for them, under the same steering.
