# Proof Inspector — Contributor Guide

> **Scope:** This document covers the proof inspector modal, the provenance inspector, and the provenance data layer.  
> It is intentionally limited to the existing files listed below. Do not introduce new tool folders or new product scope when working here.

---

## Files a contributor must understand

| File | What it does |
|---|---|
| `src/features/proof-inspector/ProofInspectorModal.tsx` | Full-screen search modal for auditing cryptographic mail metadata. Owns the search UX, loading state, result layout, copy actions, and the "Open Message" footer CTA. |
| `src/features/proof-inspector/utils.ts` | Generates **demo-only** `MockProofRecord` objects from `Email` objects; validates query formats (Stellar address, 32-byte hash, UUID); filters records by query. No live data or real crypto. |
| `src/features/proof-inspector/index.ts` | Public barrel export. Only `ProofInspectorModal` is exported. |
| `src/components/mail/provenance.ts` | Derives a full `ProvenanceDetails` tree from a single `Email`. All hashes, keys, and on-chain identifiers are **deterministic fictions** calculated from the email's `id` and `body` fields — none are real ledger values. |
| `src/components/mail/ProvenanceInspector.tsx` | Read-only modal that renders a `ProvenanceItemDetails` object (one of six inspector sections) with a key-value table and raw JSON viewer. Triggered from `ProvenancePanel`. |
| `src/components/mail/ProvenancePanel.tsx` | Timeline + inspector list rendered in the right panel of the mail view. Consumes `getEmailProvenance()`. |
| `src/components/mail/provenance-a11y.ts` | Pure helpers that produce ARIA labels for provenance UI states. No side effects. |

### Supporting data types

| Type | Defined in | Consumer |
|---|---|---|
| `MockProofRecord` | `utils.ts` | `ProofInspectorModal` |
| `ProvenanceDetails` | `provenance.ts` | `ProvenancePanel`, `ProvenanceInspector` |
| `ProvenanceItemDetails` | `provenance.ts` | `ProvenanceInspector` |
| `ProvenanceTimelineItem` | `provenance.ts` | `ProvenancePanel` |
| `Email` | `src/components/mail/data.ts` | Everything above |

---

## Data contracts

### `MockProofRecord` (utils.ts)

All fields are **derived deterministically from `Email`**. No field reflects live blockchain state.

```ts
{
  emailId: string;          // = email.id
  messageHash: string;      // 0x-prefixed hex, padded from email.id — FAKE
  paymentHash: string;      // 0x-prefixed hex, padded from email.id — FAKE
  diagnosticId: string;     // UUID-shaped, seeded from email.id — FAKE
  contractAddress: string;  // CB... address, padded — FAKE
  relayNode: string;        // hardcoded "relay-us-east-1.stealth.network"
  latency: string;          // derived from email.from.length
  signature: string;        // Ed25519 label + padded hex — FAKE
  deliveredAt: string;      // formatted from email.time
  readAt: string | null;    // null if email.unread, else "Delivered + Read"
  postageAmount: string;    // stroops as string (10^-7 XLM); falls back to "10000000"
  postageStatus: "pending" | "settled" | "refunded"; // derived from email.folder
  senderRule: "allow" | "block" | "default";          // derived from email.senderPolicy
  email: Email;             // full Email object — EXCLUDED from clipboard payload
}
```

**Key privacy rule:** the `email` field is stripped to `undefined` before being serialised into the "Copy Proof Diagnostic Report" clipboard payload. Never include raw `email` in shareable output.

### `ProvenanceDetails` (provenance.ts)

Six named sections (`senderIdentity`, `relaySource`, `messageHash`, `payloadCommitment`, `postageRecord`, `receiptRecord`) plus a `timeline` array of five steps. Every value is fabricated by `getDeterministicHash` or `getDeterministicStellarAddress` seeded from `email.id`. None of these are verifiable on the real Stellar network unless they happen to collide with a real transaction (astronomically unlikely by design).

---

## User-facing states

| State | Where rendered | Notes |
|---|---|---|
| Empty / idle | `ProofInspectorModal` | Shows up to 4 quick-shortcut buttons derived from the first 4 demo records |
| Searching (loading) | `ProofInspectorModal` | 400 ms `setTimeout` simulates async lookup |
| Record found | `ProofInspectorModal` | Shows Diagnostic Mode banner + 4 metadata sections + copy/open actions |
| Record not found | `ProofInspectorModal` | Shows `Proof Record Not Found` with 3 next-steps |
| Provenance timeline | `ProvenancePanel` | 5-step timeline; steps are `complete`, `pending`, or `skipped` |
| Inspector detail | `ProvenanceInspector` | Key-value table + raw JSON viewer for a single section |

### Diagnostic Mode banner

When a record is found, a grey info banner reads:

> **Diagnostic Mode:** Plaintext payload body and sensitive email attachments are omitted for privacy. Use the "Open Message" button to view and decrypt the message content securely.

This banner **must not be removed** without a security review. Its purpose is to prevent contributors from accidentally exposing full message body content in the inspector surface.

---

## Safety and privacy boundaries

1. **All data in this module is fake demo data.** `generateMockProofRecords` and `getEmailProvenance` never call any network, wallet, or crypto API. They are pure functions that perform arithmetic on strings.

2. **No real private keys, secrets, or live user mail appear in this module.** The `Email` type in `data.ts` is populated from static fixture arrays — see `src/components/mail/data.ts`.

3. **The `email` field must not appear in clipboard payloads.** The copy action in `ProofInspectorModal` explicitly sets `email: undefined` in the serialised JSON. Any refactor that changes this serialisation must preserve that exclusion.

4. **The Stellar.Expert external link uses the `paymentHash` field.** Because `paymentHash` is fake, this link will not resolve to a real transaction. This is intentional for demo mode. If live ledger lookup is added in future, the link construction logic must be guarded by an environment/feature flag.

5. **No analytics events are fired from this module.** If you add instrumentation, follow the pattern in `src/services/analytics.ts` and ensure no proof field values (hashes, addresses) are sent as event properties.

6. **`getEmailProvenance` is deterministic but not cryptographically sound.** `getDeterministicHash` is a simple LCG — it is not SHA-256. Do not use it for any production cryptographic purpose.

---

## QA checklist (lightweight)

Before merging changes to any file in this area, verify:

- [ ] **Unit tests pass:** `bun test tests/unit/mail/proof-inspector.test.ts tests/unit/mail/provenance.test.ts tests/unit/mail/provenance-a11y.test.ts`
- [ ] **E2E smoke tests pass:** `bunx playwright test tests/e2e/proof-inspector.spec.ts`
- [ ] **No real data introduced:** grep for any hardcoded email addresses, keys, or seeds that look like real user data before committing.
- [ ] **`email` field still excluded from clipboard:** confirm the `JSON.stringify` in `ProofInspectorModal.tsx` still sets `email: undefined`.
- [ ] **Diagnostic Mode banner is present:** when a search returns a result, the info banner must be visible.
- [ ] **TypeScript clean:** `bun x tsc --noEmit` exits 0.
- [ ] **Lint clean:** `bun run lint` exits 0.
- [ ] **Modal closes on backdrop click and Escape:** check the two close paths in the e2e spec.

---

## Local tests and files to link

- Unit tests: [`tests/unit/mail/proof-inspector.test.ts`](../../../../tests/unit/mail/proof-inspector.test.ts)
- Unit tests: [`tests/unit/mail/provenance.test.ts`](../../../../tests/unit/mail/provenance.test.ts)
- Unit tests: [`tests/unit/mail/provenance-a11y.test.ts`](../../../../tests/unit/mail/provenance-a11y.test.ts)
- E2E tests: [`tests/e2e/proof-inspector.spec.ts`](../../../../tests/e2e/proof-inspector.spec.ts)
- Mail component docs: [`src/components/mail/README.md`](../../components/mail/README.md)
- Security policy: [`docs/security/metadata-policy.md`](../../../../docs/security/metadata-policy.md)

---

## What is out of scope for this module

- Adding new standalone tools or V1/V2 tool folders.
- Connecting to a real Stellar node, wallet, or relay API.
- Displaying live user email content inside the proof inspector surface.
- Storing proof records in persistent state or sending them off-device.
