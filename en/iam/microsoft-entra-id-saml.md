---
sidebar_position: 4
title: "Microsoft Entra ID (SAML)"
sidebar_label: "Microsoft Entra ID (SAML)"
---

# Microsoft Entra ID single sign-on with SAML

Your users sign in to SecureAI with their Microsoft work account, from the SecureAI sign-in page or from the SecureAI tile in My Apps. You add SecureAI as an enterprise application in your Microsoft Entra tenant and paste three values from Entra into SecureAI.

Estimated time: 15 minutes.

If you prefer OpenID Connect with an app registration, follow [Microsoft Entra ID (SSO)](/en/iam/microsoft-entra-id) instead. Use one of the two methods, not both.

## Prerequisites

- In Microsoft Entra ID: the **Cloud Application Administrator**, **Application Administrator** or **Global Administrator** role.
- In SecureAI: a system administrator account. Saving identity settings asks for your second factor.
- Every person who signs in with SAML needs an active SecureAI account with the same email as their Entra account. SecureAI does not create accounts on first sign-in. To create and deactivate accounts from Entra, set up [SCIM provisioning](#optional-provision-users-with-scim).

## How it works

- SecureAI is the service provider and supports **SP-initiated** sign-in. The SecureAI tile in My Apps also starts an SP-initiated sign-in through the Sign on URL.
- Entra signs every SAML assertion. SecureAI checks the signature against the certificate you upload, plus the issuer, audience, recipient and validity window, and accepts each assertion once.
- On the first SAML sign-in, SecureAI links the account to the user's Entra **object ID** (the `objectidentifier` claim). From then on, only that Entra user can sign in to that account, even if someone else later gets the same email address.

## Step 1: Copy the SecureAI values

1. Sign in to SecureAI as an administrator.
2. Go to **Admin → Identity and access**.
3. In the **SAML single sign-on** row, click **Edit**.
4. Under **In your identity provider**, copy the three values. They look like this, with your instance's domain:

| SecureAI value | Example |
|---|---|
| Identifier (Entity ID) | `https://<your-company>.hiperai.ai/saml/metadata` |
| Reply URL (Assertion Consumer Service URL) | `https://<your-company>.hiperai.ai/api/auth/saml/acs` |
| Sign on URL | `https://<your-company>.hiperai.ai/api/auth/saml/login` |

Always use the values your instance shows. Entra compares them character by character.

Keep this window open: you come back in step 5.

## Step 2: Add SecureAI to Microsoft Entra ID

1. Open the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Go to **Identity → Applications → Enterprise applications** and click **New application**.
3. Search for **SecureAI** in the gallery and select it. If your tenant does not show it yet, click **Create your own application**, name it `SecureAI`, choose **Integrate any other application you don't find in the gallery (Non-gallery)** and click **Create**.
4. In the application, open **Single sign-on** and choose **SAML**.

## Step 3: Fill in the Basic SAML Configuration

1. In the **Basic SAML Configuration** box, click **Edit**.
2. Paste the values from step 1:
   - **Identifier (Entity ID)**: the SecureAI Identifier. Mark it as **Default**.
   - **Reply URL (Assertion Consumer Service URL)**: the SecureAI Reply URL.
   - **Sign on URL**: the SecureAI Sign on URL.
3. Leave **Relay State** and **Logout URL** empty and click **Save**.

## Step 4: Check the claims and download the certificate

1. In **Attributes & Claims**, keep the default claims. SecureAI reads:
   - the email from `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` (`user.mail` by default);
   - the object ID from `http://schemas.microsoft.com/identity/claims/objectidentifier`, which Entra always sends.

   If your users have no `mail` attribute, edit the emailaddress claim and set its source to `user.userprincipalname`, as long as the UPN is the email address of their SecureAI account.
2. In **SAML Certificates**, download **Certificate (Base64)**.
3. In **Set up SecureAI**, copy **Login URL** and **Microsoft Entra Identifier**.
4. In **Users and groups**, assign the users or groups that may sign in to SecureAI.

## Step 5: Paste the Entra values into SecureAI

1. Back in the SecureAI **SAML single sign-on** panel, under **From your identity provider**, fill in:
   - **Identity provider identifier**: the **Microsoft Entra Identifier** (`https://sts.windows.net/<tenant-id>/`).
   - **Sign-on URL**: the **Login URL** (`https://login.microsoftonline.com/<tenant-id>/saml2`).
   - **Signing certificate**: open the downloaded `.cer` file in a text editor and paste all of it, including the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines.
2. Click **Save** and confirm your second factor.
3. Turn on the **SAML single sign-on** switch in the row.

## Step 6: Test the sign-in

1. Open SecureAI in a private browser window.
2. Click **Continue with your organization (SSO)**. You can also open the SecureAI tile in [My Apps](https://myapps.microsoft.com), or click **Test** in the Entra single sign-on page.
3. Sign in with an assigned Entra user. SecureAI opens with that user's account.

## Rotate the certificate

Entra signing certificates expire, three years after creation by default. Before the date shown in the SecureAI row:

1. In Entra, under **SAML Certificates**, create a new certificate and download its **Certificate (Base64)**.
2. In SecureAI, paste the new certificate in the **SAML single sign-on** panel and save.
3. In Entra, make the new certificate active.

Do steps 2 and 3 one after the other: SecureAI trusts one certificate at a time. With an expired certificate, SecureAI refuses SAML sign-ins until you upload a valid one.

## Optional: provision users with SCIM

SCIM creates, updates and deactivates SecureAI accounts from Entra. In SecureAI, open **Admin → Identity and access → SCIM provisioning**, create a token and copy the **Tenant URL**. In the Entra enterprise application, open **Provisioning**, set the mode to **Automatic**, and paste the Tenant URL and the token as **Secret Token**.

## Troubleshooting

| Message in SecureAI | Cause and fix |
|---|---|
| This sign-in method is not enabled for your organization. | The SAML switch is off, a value is missing, or the certificate expired. Open the SAML panel and check the three Entra values and the certificate date. |
| Single sign-on could not be completed. | SecureAI rejected the assertion. Check that the Identifier and Reply URL in Entra match the SecureAI values exactly and that the certificate in SecureAI is the active one in Entra. |
| The sign-in session expired or was not started from this browser. | The sign-in took longer than 10 minutes or started in another browser. Start again from the SecureAI sign-in page or the My Apps tile. |
| User not found in SecureAI database. | The user has no SecureAI account with that email. Create it, or set up SCIM. |
| This SecureAI account is linked to a different user in your identity provider. | Another Entra user signed in to this account before. If the account changed owners on purpose, ask Hiper AI support to clear the link. |

Entra errors such as `AADSTS50105` (user not assigned) or `AADSTS50011` (reply URL mismatch) appear on the Microsoft page before the user reaches SecureAI. Fix them in the enterprise application.
