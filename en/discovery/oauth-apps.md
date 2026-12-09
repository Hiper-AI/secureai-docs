---
sidebar_position: 5
title: "OAuth and SSO apps authorized in your identity provider"
sidebar_label: "OAuth apps"
description: "See which third-party apps, AI apps in particular, your people authorized in Microsoft Entra ID, Google Workspace or Okta, with which permissions, and revoke them from SecureAI."
---

# OAuth and SSO apps

An employee connects an AI to their mailbox or their Drive in two clicks: the app asks for permission, the employee accepts, and from then on the app reads their data from the provider's cloud. That access never goes through the browser or the company network.

**Inventory → OAuth apps** lists the apps your people authorized in your identity provider (IdP), marks the AI ones and those that ask for broad read access (mail, files, calendar, directory), and lets you revoke access for one person or for everyone. SecureAI reads Microsoft Entra ID, Google Workspace and Okta.

## What it shows

- **AI apps**, marked with the SecureAI catalog. An app counts as AI when its domain is in the catalog of AI sites or APIs, when an AI provider publishes it (OpenAI, Anthropic, Mistral, Perplexity and others) or, with low confidence, by its name. Apps from Google, Microsoft, Slack or Notion never count as AI just because of who publishes them.
- The **permissions** of each app, with broad read ones highlighted (for example `Mail.Read`, `Files.Read.All`, `gmail.readonly`, `drive`).
- The **people** who authorized it and since when. **Whole organization** means an administrator consented for everyone.
- **Access**: OAuth, SSO or both.

SecureAI syncs every 6 hours and when you press **Sync now** on the connector. If an IdP listing fails or comes back incomplete, SecureAI deletes nothing it already had.

## Connect the identity provider

Go to **Admin → Integrations**, category **IAM**, group **App access (OAuth and SSO)**, and open the card of your IdP. **Test connection** tells you which permissions are missing before you save. Saving the credentials asks for your second factor. Secrets are stored encrypted and never shown again.

Write permissions are only needed to revoke. Without them SecureAI shows the inventory, and a revoke fails with a notice naming the missing permission.

### Microsoft Entra ID

1. In the Entra admin center create a single-tenant **app registration** and generate a **client secret**.
2. Under **API permissions → Microsoft Graph → Application permissions** add:

| Permission | What for |
|---|---|
| `Application.Read.All` | List the apps (service principals) and leave Microsoft's own out. |
| `Directory.Read.All` | Resolve the users and groups that consented to or are assigned each app. |
| `DelegatedPermissionGrant.ReadWrite.All` | Read and delete user and admin consents. Needed to revoke. |
| `AppRoleAssignment.ReadWrite.All` | Read and remove SSO assignments and application permissions. Needed to revoke. |

3. Grant **admin consent**. It takes the **Privileged Role Administrator** or **Global Administrator** role.
4. In SecureAI enter the **Directory (tenant) ID**, the **Application (client) ID** and the **secret value**.

### Google Workspace

1. In Google Cloud create a **service account** and download its JSON key.
2. In the Google Admin console, **Security → Access and data control → API controls → Domain-wide delegation**, authorize the service account's **client ID** with these scopes:

| Scope | What for |
|---|---|
| `https://www.googleapis.com/auth/admin.directory.user.readonly` | List the users of the domain. |
| `https://www.googleapis.com/auth/admin.directory.user.security` | Read each user's OAuth tokens and revoke them. |

3. In SecureAI paste the JSON key, the email of a **super admin** (the service account acts on their behalf) and, if you have several, the Google Workspace **customer ID**.

Google does not publish SAML apps through its API, so for Google SecureAI shows OAuth apps only.

### Okta

1. Sign in to Okta as an administrator with the **Super Administrator** or **Application Administrator** role. An Okta API token inherits the permissions of the administrator who creates it.
2. Under **Security → API → Tokens** create a token.
3. In SecureAI enter your **org URL** (`https://<your-org>.okta.com`, also `oktapreview.com` or `okta-emea.com`) and the token. SecureAI accepts Okta domains only.

SecureAI reads the apps, who is assigned to them and the API grants each app received for the whole org.

## Revoke

From the table (**Revoke** revokes for everyone) or from the app detail (one person or everyone):

1. Write the **reason**. It is mandatory and goes to Activity Logs.
2. Confirm with your second factor if you have not used it in the last minutes.

SecureAI deletes the permission in the IdP and updates the inventory. Activity Logs gets an **identity_app_grant_revoked** event with the provider, the app, the person (or "everyone"), the reason and how many permissions were revoked.

What it deletes in each IdP:

| IdP | For one person | For everyone |
|---|---|---|
| Entra ID | Every consent and assignment of that person for the app | Also the admin consent and the application permissions |
| Google Workspace | That person's OAuth token | The token of each person who authorized it |
| Okta | That person's assignment | Every assignment and the app's API grants |

Limits:

- A consent given **for the whole organization** and an Entra **group assignment** can only be revoked for everyone: per person they would reach more people than the one you picked.
- The person can authorize the app again. To prevent it, restrict user consent in your IdP.
- If the IdP returned more users than SecureAI stores for an app, revoking for everyone does not report success and the notice asks you to check the app in the IdP.

## New AI app alert

The **Alert on AI apps authorized with broad read access** protection (Admin → Protections) alerts when someone authorizes an AI app that asks for broad read access, or when such an app gains a new person. It starts off. The first sync of a connector does not alert: it builds the baseline. The alert goes out through the AI risk alert channels (email, Slack, webhook) and lands in Activity Logs as **identity_ai_app_alert**.

## Related

- [NHI inventory](/en/discovery/nhi-inventory)
- [Microsoft Entra ID (SSO)](/en/iam/microsoft-entra-id)
- [Google Workspace (SSO)](/en/iam/google-workspace)
