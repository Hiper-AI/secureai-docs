---
sidebar_position: 5
title: "Short-lived cloud credentials for AI agents"
sidebar_label: "Short-lived cloud credentials"
description: "SecureAI hands AWS, Google Cloud and Azure tools credentials that last minutes, issued to a named user, and can ask for a phone approval before handing them over."
---

# Short-lived cloud credentials for AI agents

`aws configure`, `gcloud auth login` and `az login` leave credentials in the developer's profile that last for months. An AI agent runs as that user: it can read them and call the cloud directly, past every SecureAI control.

With short-lived credentials, the cloud tool asks the endpoint agent for a credential each time it needs one. SecureAI issues one that lasts between 3 and 15 minutes, is tied to a user and can require a phone approval.

<Warning>
Short-lived cloud credentials are **coming soon**. This page describes how they work once they reach the product. The first version is configured through the API and runs on Windows.
</Warning>

## How it works

Your SecureAI instance acts as an OIDC issuer. You configure each cloud once to trust that issuer, and SecureAI stores no cloud secret.

| Cloud | What you configure in the cloud | What the tool receives |
|---|---|---|
| AWS | An IAM OIDC provider with the issuer URL and a role that trusts it | STS session credentials, through `credential_process` |
| Google Cloud | A workload identity pool with the issuer and a service account | An access token for that service account |
| Azure | An app registration with a federated credential | A token for `az login --federated-token` |

A **profile** is one identity in the cloud: `prod-read` and `prod-admin` are two profiles with two different roles. The cloud decides the permission, and the client cannot change it with a parameter.

A request follows this path:

1. The cloud tool runs the endpoint agent's helper.
2. The agent identifies the Windows user who asked and walks the process chain to find out whether a coding agent (Claude Code, Cursor, Codex) sits above it.
3. SecureAI decides. If the profile requires approval, or the request comes from a coding agent, it sends the request to the user's phone.
4. The credential goes back to the tool. The agent keeps it in memory only and drops it before it expires.

If SecureAI does not answer, no phone is linked or the person does not respond, the tool receives no credential.

## Who did it, in the cloud's logs

- **AWS**: each call carries `SourceIdentity` with the user's email, and CloudTrail shows it. With session tags turned on, the session also carries the user, the device, the profile and, when a coding agent asked, its name. A role can deny actions with a condition on that tag.
- **Google Cloud and Azure**: the cloud's logs show the service account or the application, and the profile. The user and the agent are in SecureAI's activity logs.

## Controls on AWS

Each AWS session carries a policy that denies creating identities, passing roles and opening resources to other accounts. A profile that requires approval must also have its own session policy, with what the task needs: the session gets the intersection of that policy and the role, never the sum.

When you save a Google Cloud or Azure profile, SecureAI asks the cloud whether that identity can grant itself something that lasts longer (create a service account key, add a secret to itself) and shows a warning for each permission of that kind. That check does not exist on AWS.

## Old credentials on the device

With the scan turned on, the agent checks the device's user profiles every hour and reports which kinds of long-lived credentials it found: AWS access keys, `az` sessions, `gcloud` credentials, persistent environment variables. It reports the kind and the count, never the path or the value. It is off by default.

## Limits

Read this section before you decide which profiles to create.

- **A long-lived credential on disk or in an environment variable bypasses all of this.** If `~/.aws/credentials` holds a key, or `AZURE_CLIENT_SECRET` is in the environment, the AI agent can use it without asking SecureAI for anything. Short-lived credentials replace those credentials: they work once you remove the old ones. The scan tells you where they remain.
- **A local administrator can turn off the endpoint agent.** Without the agent, the tool receives no short-lived credentials, but nothing stops the use of a credential already on the device.
- **The AI agent can run the helper.** It runs as the user, like the cloud CLI. What it gets is what the profile allows: minutes, a narrow role, tied to the user. If SecureAI sees a coding agent in the process chain, it asks the phone even when the profile does not require it. A determined agent can launch the command through a path that breaks that chain. Profiles that write should therefore require approval in every case.
- **The approval covers the profile, not one command.** The tool does not say what it wants the credential for. With mandatory approval, only the process that asked uses the approved credential.
- **Revoking does not cut what is already out.** Turning off a profile stops new issuance. An issued credential lives until it expires: 15 minutes at most on AWS and Google Cloud. On Azure, the access token `az` obtains lasts between 60 and 90 minutes, depending on your directory's policy.
- **The AWS policy is a list of denied actions.** It cannot name every service. A broad role can still escalate through a resource that already exists (a Lambda function, an instance with a higher profile) or move data to another account. The defense is a narrow role and a session policy with the minimum.
- **The instance needs a public https URL.** The clouds read the issuer's configuration from it. If the instance's domain changes, the issuer changes, and you have to update the trust in each cloud.
- **No console screen yet.** You load profiles and settings through the API.
- **Windows only.** On macOS the helper still denies every request. Credentials inside WSL are not scanned.

## Related

- [Risk engine](/en/security/risk-engine)
- [Verifiable approval receipts](/en/security/approval-receipts)
