---
sidebar_position: 8
title: "Phone Approval for Risky Actions"
sidebar_label: "Phone Approval"
description: "SecureAI holds a coding agent's risky actions on the computer and lets them through only if the user approves them from their phone."
---

# Phone approval for risky actions

A coding agent in automatic mode (Claude Code and similar) runs shell commands and calls MCP tools without asking. With an authenticated cloud CLI, `az group delete`, `terraform destroy` or `az role assignment create` are one command away. If the agent makes a mistake, or someone injects an instruction into it, nobody sees it before it runs.

This feature holds those calls on the endpoint and asks the user to approve them from their phone. The computer the agent drives cannot give that approval: it takes the phone's passkey (Face ID, fingerprint or PIN) and a non-exportable key that stays on that device.

<Warning>
The console flow to link a phone and the card in the agent policies are **coming soon**. The steps in [Linking a phone](#linking-a-phone) depend on them. The hold on the endpoint, the preset and the phone web app are already in the product.
</Warning>

## What it holds

The endpoint agent ([SecureAI OS Agent](/en/agent/overview)) checks each call against the policy's per-tool rules. A rule with action `require_step_up` stops the call until the user answers. Two points stop it:

- The **PreToolUse hook** of the coding agents that support it.
- The agent's **local MCP proxy**, for MCP clients without hooks.

The request to the server carries the action's hash, a category (purchase, payment, permissions, cloud delete, secret read, mass send, code publish or other), the tool name and a short summary. It does not carry the call's arguments.

## Turning it on

The feature is **off by default**. The agent policy needs the switch and the rules.

### 1. The switch

Set `stepUp.enabled` to `true` in the agent policy. With the switch off, the agent treats `require_step_up` rules as `require_approval`: it **denies** the call.

Turning it on widens what the policy allows, because a call a rule used to deny can now run if the phone approves it. For that reason the change asks for additional verification and is written to the audit log.

### 2. The high-risk preset

Six shell rules added to the policy at once:

| Category | What it holds |
|---|---|
| Cloud delete | `az group delete` and `az vm delete` |
| Cloud delete | `terraform destroy` |
| Permissions | `az role assignment create` |
| Permissions | `aws iam attach-…`, `put-…` and `create-…` |
| Secret read | `az keyvault secret show` |
| Code publish | deleting a repository with `gh` |

Each rule searches for its pattern in the whole input of the shell tools (`Bash`, `PowerShell` and the Windows MCP PowerShell tool), so it applies the same in the hook and in the proxy.

The preset is short on purpose: each policy has a state budget for rules and the preset leaves more than half free for yours. It does not cover every cloud CLI.

### 3. Your own rules

For what the preset does not name (a Stripe refund, another CLI, an MCP tool with its own name), add per-tool rules with action `require_step_up`. Each rule names the tool, the field and the pattern to search for.

## Linking a phone

Each user links their own phone, up to 3 per user.

1. On the computer, open **Settings > Security > My phone** and generate the QR code *(coming soon in the console)*. The QR works once and expires after 10 minutes.
2. Scan it with the phone. The approvals web app (`/aprobar`) opens. If the phone has no session, sign in with the company account and open the QR link again.
3. Tap **Link with Face ID or fingerprint**. The phone creates a passkey and a non-exportable device key, and subscribes to notifications.
4. Wait for activation. A newly linked phone **cannot approve for 24 hours**. When it is linked, the user gets an email explaining how to revoke it if it was not them. The administrator can also require their own approval of the phone.

### iPhone

On iOS, web notifications only arrive if the web app is on the **home screen**:

1. Open the QR link in Safari.
2. Tap **Share > Add to Home Screen**.
3. Open the app from the new icon and link from there.

If you linked from Safari, open the app from the home screen and tap **Enable notifications**. Without notifications you can open `/aprobar` by hand, but you have to remember to while the agent waits.

On Android, Chrome is enough.

## What the user sees when approving

When a rule holds a call, the phone receives a notification with no content. When opened, the web app shows:

- the action's category;
- the target or tool name, and the amount and currency if any;
- the agent that asked, the server and the tool;
- when the request expires.

There are two buttons, **Approve** and **Deny**, and both ask for Face ID, fingerprint or PIN. The signature covers that request and that decision: it does not work for another action or to turn a denial into an approval.

An approval is used **once**. If the agent retries later, or with other arguments, it creates a new request.

## If the user does not answer

The agent denies everything that is not an explicit approval.

- The hook waits up to 60 seconds and the MCP proxy up to 45. After that, the agent gets a denial with a message to approve on the phone and retry. If the user approves afterwards, the retry of the same action goes through once.
- The request lives 10 minutes. After that it expires and the call stays denied.
- With no linked and active phone, the request is denied immediately and the message says how to link one.
- A server error, an invalid signature or an already-used approval is also denied.
- Limits against abuse: 6 requests per minute per device and 10 pending per user, so a looping agent cannot flood the phone with notifications.

Requests and decisions are written to the activity log. Server logs keep identifiers and counts, not the action summary.

## Limits

- **A raw token the AI already has.** If the agent has an API key or cloud token in its environment and calls the API directly, the call does not go through the shell or the MCP proxy, and there is nothing to hold.
- **An AI with administrator rights on the PC.** An agent with those rights can disable or bypass the endpoint agent. The feature assumes the endpoint agent keeps running.
- **What no rule describes.** Only what a rule names is held. A command the preset does not cover goes through unless you add your own rule.
- **Microsoft Authenticator and Google.** Those apps do not accept third-party pushes. Approval goes through the SecureAI web app.
- **iOS without the home screen.** With the web app not installed, notifications do not arrive.
- **A user who approves without reading.** The summary shows the target or the tool, not the full command.
- **A lost, unlocked phone.** Whoever holds it can approve until it is revoked.

## Related

- [Policies & Groups](/en/agent/policies-and-groups)
- [Endpoint Agent](/en/agent/overview)
- [Transparent Proxy](/en/agent/transparent-proxy)
