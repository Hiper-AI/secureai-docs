---
title: "Buying through AWS Marketplace"
sidebarTitle: "AWS Marketplace"
description: "How to buy SecureAI with an AWS private offer, register your account, and what changes in billing and at contract end"
---

You can buy SecureAI through AWS Marketplace and pay for it on your AWS bill. The listing is limited and has no public
price: you buy with a **private offer** that Hiper AI prepares for your AWS account.

## 1. Get a private offer

Ask your Hiper AI contact for an offer, or write to [support@hiperai.com](mailto:support@hiperai.com). Include the
12-digit ID of the AWS account that will buy.

The offer lists your plan, the seats you buy on top of the ones the plan includes, any add-ons, and the contract
term. To change any of that later, you ask for a new offer.

## 2. Accept the offer and set up your account

1. Open the offer in AWS Marketplace and accept it.
2. Choose **Set up your account**. AWS sends your browser to `https://aws.hiperai.com/register`, which confirms the
   purchase with AWS and opens the registration form.
3. Fill in the form:

| Field | |
|---|---|
| **Work email** | Required. The email of the person who will administer SecureAI |
| **Full name** | Optional |
| **Company** | Optional |
| **Company domain** | Optional, for example `example.com` |
| **Preferred data region** | United States (`us-east-1`) or South America, São Paulo (`sa-east-1`) |

The form includes a human check from Cloudflare Turnstile. It never asks for payment details: AWS bills the
purchase.

If the page says the registration link expired or is not valid, go back to your purchase in AWS Marketplace and
choose **Set up your account** again. Once you send the form, opening the link again shows the confirmation page.

## 3. Hiper AI reviews and activates the account

Activation is not instant. A person at Hiper AI reviews each purchase, checks the plan and seats against what AWS
reports for your license, and creates your SecureAI tenant. The confirmation page says Hiper AI will contact you
within one business day.

When the tenant is ready, Hiper AI sends the work email from the form a link to choose a password. The link works
once and expires 10 minutes after Hiper AI generates it; if it no longer works, ask
[support@hiperai.com](mailto:support@hiperai.com) for a new one. After you set the password, you sign in with a
verification code sent to your email.

## Billing in the console

AWS sends the invoice. In the admin console, **Billing** shows:

- A notice that the subscription was purchased through AWS Marketplace, with your plan and, when AWS reports it, the
  contract end date.
- Seats in use against seats purchased.

The console does not take card payments for a Marketplace subscription. The wallet top-up is not offered, and the
API refuses it with `409` and the code `SAI-SEAT-014`. To add seats or add-ons, ask Hiper AI for a new private offer
on AWS.

## When the contract ends

AWS tells Hiper AI when your agreement ends or your license is withdrawn. Hiper AI then pauses your tenant: your users
can no longer use SecureAI. Pausing stops the service and keeps your data and configuration, so Hiper AI can resume
the tenant if you buy again.

A renewal does not end the contract: AWS replaces the old agreement with the new one and your tenant keeps running.

For how long Hiper AI keeps your data after the subscription ends and how it deletes it, see the
[Data Processing Addendum](https://hiperai.com/trust/dpa) and the [privacy page](https://hiperai.com/trust/privacy)
of the Trust Center.

## What Hiper AI stores about the purchase

Hiper AI keeps a record of each purchase in its own AWS account, in `us-east-1`: what you entered in the form, your
AWS account ID, and the license, agreement and entitlements AWS reports. Hiper AI uses it to review the purchase,
set up the tenant and act on the end of the contract. The service logs for this flow record IDs and states, not your
email or what you typed in the form.

## Support

- Questions about a purchase, an offer or your account: [support@hiperai.com](mailto:support@hiperai.com).
- Questions about the charges on your AWS invoice: the AWS Billing and Cost Management console of the buying
  account.
