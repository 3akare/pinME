# How Kiro built PinMe

Everything below can be checked in [`.kiro/`](.kiro). This page explains how each part was used.

## At a glance

| Kiro feature | In this repo | What it did for PinMe |
| --- | --- | --- |
| Spec, requirements-first | [`.kiro/specs/pinme-burnable-pin-messenger/`](.kiro/specs/pinme-burnable-pin-messenger) | 25 EARS-style requirements → design with 39 correctness properties → 117 tasks, all checked off |
| Steering | [`.kiro/steering/`](.kiro/steering) (6 files) | Crypto, protocol, security, Cloudflare, Durable Object and UI rules added to the prompts that need them |
| Agent hooks | [`.kiro/hooks/`](.kiro/hooks) (3 hooks) | Security review, property-test runs and spec drift checks when sensitive files change |
| Property-based testing | 30 `*.property.test.ts` files with fast-check | Each correctness property in the design is a test that runs against generated inputs |

## Spec-driven development

The spec is requirements-first (`.config.kiro`: `"workflowType": "requirements-first"`).

1. **Requirements** (`requirements.md`, 444 lines). There is a glossary first, so terms like `PinMailbox`, `Burned_PIN`, `Signed_Request` and `Delivery_Marker` mean exactly one thing in every later prompt. Then come 25 requirements with numbered acceptance criteria. They include requirements against what the server is allowed to know ("No data may link PINs owned by the same user"), not just features. Requirements 21 to 24 (groups, forward secrecy, backup, PWA) were marked optional and kept out of the MVP, so the core shipped first.
2. **Design** (`design.md`, 688 lines). This part has a research summary, a table of key decisions with the reason for each, data models, and **39 numbered correctness properties**. Each property traces back to acceptance criteria. Example: *Property 16, encryption round trip*, and *Property 17, nonce freshness*.
3. **Tasks** (`tasks.md`, 117 tasks). The tasks follow the build order: scaffold and echo DO → shared protocol → Neon directory → onboarding → crypto → handshake → invites → chat → receipts → PING → broadcast → burn → barcodes → polish. Every task cites the requirement numbers it satisfies. Checkpoints after tasks 5, 8, 12 and 14 run the full test suite before work continues.

The design keeps pure logic in small modules (`src/shared`, Durable Object helpers, client helpers) with injected clocks and storage. That choice is what made the properties testable.

## Steering

Steering files are scoped so each prompt gets only the rules it needs:

- `security.md` and `crypto.md` are **always** included. They say that private keys never leave IndexedDB, the server logs only through `safeLog`, the code fails closed, there are no phone or email fields, and nothing links two PINs of one owner.
- `protocol.md` is included when **`src/{shared,durable,server}/**`** is open. It fixes the set of exactly eleven message types, every limit and every error code, so generated server code can't invent a twelfth type or an ad-hoc error.
- `bbm-ui.md` is included when **`src/{routes,components}/**`** is open. It covers the BBM-style layout, 4.5:1 contrast, the 320 px to 1920 px range, `prefers-reduced-motion` for the burn ghost, and no BlackBerry trademarks.
- `cloudflare.md` and `durable-objects.md` cover Workers and the Hibernation API.

<!-- TODO(author): the one steering strategy that made the biggest difference, in your own words. -->

## Agent hooks

| Hook | Fires on | Does |
| --- | --- | --- |
| `security-guard` | edits to `src/server`, `src/durable`, `src/db`, `src/worker.ts` | Reviews the edit against `security.md` and `protocol.md` for key or ciphertext leaks in logs, a missing `safeLog`, phone or email fields, PIN linkage and fail-open paths |
| `property-tests` | edits to `src/shared`, `src/client/crypto` | Runs those unit and property tests. When a property fails, it reports the shrunk counterexample and names the design property |
| `protocol-sync` | edits to `protocol.ts` or `limits.ts` | Checks that the code, the steering doc and the design spec still agree |

## Property-based testing

Properties from the design became fast-check tests, for example:

- `protocol.roundtrip`: serialize then parse returns a deeply equal value for every message type
- `tamper`: changing any byte of a signed request makes it fail verification
- `burn.idempotence`: burning twice gives the same state as burning once
- `ratelimit`: the sliding window never allows more than N messages in any window
- `encryption` / `nonce`: decryption round-trips and no nonce is reused

`pnpm test` runs 369 tests in 94 files. 30 of those files are property tests.

<!-- TODO(author): a bug PBT caught that unit tests missed (the counterexample and the fix). Judges ask for this specifically. -->

## Which Kiro apps, MCP, powers

<!-- TODO(author): IDE / CLI / Web / Crew, any MCP servers or powers, and how spec-driven work compared to vibe coding for you. Only list what you really used. -->
