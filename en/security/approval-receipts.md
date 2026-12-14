---
sidebar_position: 6
title: "Verifiable approval receipts"
sidebar_label: "Approval receipts"
description: "Each approval or rejection from the phone leaves a signed receipt your auditor verifies with a script, with no SecureAI account and without trusting the instance that issued it."
---

# Verifiable approval receipts

When a person approves or rejects an AI agent's action from their phone, SecureAI issues a receipt. With that receipt, a roots file and a Node script, your auditor checks what was approved, from which phone and at what time, and that nobody changed the record afterwards. The auditor needs no SecureAI account.

<Warning>
Verifiable receipts are **coming soon**. This page describes how they work once they reach the product.
</Warning>

## What a receipt holds

- The decision (approved, rejected or expired) and its times.
- A hash of the action and a hash of what the phone's card showed. The receipt carries neither the command nor its arguments.
- The phone's signature and its passkey's signature over that decision.
- The signature of your instance's anchoring key.
- The proof that the receipt is in a batch, and that batch's entry in Rekor, Sigstore's public transparency log.

Every hour SecureAI closes a batch with the new receipts and anchors its root in Rekor. Each linked phone and each key rotation are anchored too.

Rekor receives one hash and one signature per batch, per phone and per rotation. It receives no people, no actions and not your organization's name. Anyone who knows your instance's public key can count how many batches it closed and how many phones it linked.

## What the auditor needs

| What | Where it comes from |
|---|---|
| The receipt | You download it from the console, on each decided action. Each user can download their own. |
| The roots file | You download it once, at setup, and hand it to the auditor over a channel you both trust. Reading the key's fingerprint aloud is enough. |
| The log's key | Sigstore publishes it. The auditor does not get it from you. |
| The verifier | It is published in the public repository [Hiper-AI/smltp](https://github.com/Hiper-AI/smltp), under `verify/stepup-receipt`, with its `SHA256SUMS`. Your instance does not serve it: an instance that wanted to lie could serve a verifier that lies. |

The verifier is a single file with no dependencies, and it takes no key from the receipt it verifies.

```bash
node verify-stepup-receipt.mjs receipt.json --roots roots.json --rekor-key rekor.pub
```

| Result | What it means |
|---|---|
| Verified | Every check closed against the pinned roots. |
| Tampered | A check failed: the receipt changed, is forged or was anchored before the decision. |
| Incomplete | The batch has not reached Rekor yet, or the log's key is missing. |
| Anchored late | Rekor recorded the batch more than 3 hours after the decision. It can be an outage or a backdated record: the verifier shows the delay. |
| Unverifiable | The auditor pinned no anchoring key. |
| No person's signature | The decision expired or arrived through another channel. SecureAI recorded and anchored it, but no phone signed it. |

With a stretch of the chain, the verifier also checks that nobody deleted, reordered or duplicated receipts. Online, it searches Rekor for every entry signed by your instance's key and fails if one shows up that the stretch does not list. The auditor can keep a checkpoint of that search so each run reads only the new entries.

## What a verified receipt proves

- That the phone the person linked signed that decision over that action, at that time.
- That the person unlocked the passkey, with biometrics or a PIN, when deciding.
- That the record existed, unchanged, at most 3 hours after the decision.
- That the verified stretch is consistent with its anchors.

## Limits

- **The first pin is trust on first use.** The result is worth what the channel that delivered the roots to the auditor is worth. A roots file built by an attacker verifies against itself.
- **The receipt does not prove the phone belongs to the person.** Whoever controls the anchoring key can link a fake phone in someone's name, anchor that enrollment and sign with it: the verifier reports verified. To detect it, cross-check phone enrollments against your device inventory and your identity provider.
- **Offline, nothing proves that nobody rewrote the chain.** Whoever holds the anchoring key can redo the receipts and anchor them again. Past the 3 hours, the result is anchored late. Done right away, only the Rekor search exposes it.
- **The Rekor search depends on its index**, which Sigstore does not guarantee to be complete. A correct result means no unexplained entry showed up.
- **The anchoring key lives in your instance's database, encrypted.** Whoever controls both the backend and that encryption key can sign new receipts. They cannot change the anchored ones without Rekor showing it.
- **The receipt covers the decision.** It does not prove the agent then ran only that action, and it does not cover what an agent does outside SecureAI, for example with a credential that was already on the device.
- **The passkey's model is not certified.** The record stores the attestation, but the verifier does not validate it against the manufacturer.

## Related

- [Risk engine](/en/security/risk-engine)
- [Short-lived cloud credentials](/en/security/cloud-credentials)
- [Immutable logs](/en/security/immutable-logs)
