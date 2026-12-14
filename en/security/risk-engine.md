---
sidebar_position: 4
title: "Risk engine for AI agent actions"
sidebar_label: "Risk engine"
description: "The risk engine decides whether an AI agent's action goes through, gets recorded, waits for a person's approval or is blocked, with one policy across the endpoint, the browser extension, the MCP gateway and the chat."
---

# Risk engine for AI agent actions

An AI agent with tools can pay, delete cloud resources, grant permissions or send email. The risk engine looks at each of those actions before it runs and answers one of four things:

| Verdict | What happens |
|---|---|
| Allow | The action runs. |
| Record | The action runs and the decision goes to the audit log. |
| Ask for approval | The action waits until a person approves it. |
| Block | The action does not run, and the agent gets the reason. |

You write the policy once and it applies on every surface.

<Note>
The risk engine is in **beta** since version v26.12.14. Turn it on in **Security › Protections**; it starts in **Monitor only**, logging what it would decide without stopping any action until you change the mode.
</Note>

## Where it decides

| Surface | What it does when approval is needed |
|---|---|
| Endpoint agent ([SecureAI OS Agent](/en/agent/overview)) | Asks for approval on the user's phone ([Phone approval](/en/agent/phone-approval)). |
| Browser extension | The same, for example before an agent pays on a site. |
| MCP gateway | Opens the console's human review, even if the agent's autonomy level does not require it. |
| Chat tools and connectors | The same as the gateway. Without an agent to send the review to, the call does not run. |

The engine only adds controls. With the engine off (the default), or if the policy cannot be read, each surface decides as it did before.

### Monitor mode

To turn it on without stopping anyone, choose **Monitor only**. The engine decides as usual and records in Decisions what it would have done, marked as monitored, but lets every action through: no phone gets a request and nothing is blocked. Above **Decisions**, a card sums up how many actions would have asked for approval or been blocked in the last 30 days, by category, and filters the table to those decisions. Review them, tune the policy, then switch to **Apply**.

## How it decides

The decision comes from four layers:

| Layer | Type | What it looks at |
|---|---|---|
| Rules | Deterministic | The action alone: whether it is sensitive, whether it moves money, whether it is a bulk operation, and your company's rules. |
| Sequences | Deterministic | What the session did before: it read a secret and then sends data out, it read outside content (an email, a web page) and then deletes or sends, too many actions of one kind in a short time. |
| Anomaly | Probabilistic | How far the action is from the user's usual activity and, for a registered agent, from its own baseline. |
| Intent | Probabilistic | Whether the action fits the task the agent was given. Off by default. |

Each layer adds a score from 0 to 100 and can impose a verdict. The default thresholds are 25 to record, 70 to ask for approval and 95 to block. A deterministic layer can block on its own. A probabilistic layer can at most ask for approval, unless you allow it to block.

If a deterministic layer fails or takes too long, the decision is to ask for approval. You can change that to block.

### Sensitive actions

The engine recognizes these categories:

| Category | Default verdict |
|---|---|
| Payment | Ask for approval |
| Purchase | Ask for approval |
| Cloud deletion | Ask for approval |
| Permissions (IAM) | Ask for approval |
| Secret read | Ask for approval |
| Bulk send | Ask for approval |
| Code publishing | Ask for approval |
| Data export | Record |

The endpoint and the extension bring the category from their own catalogs. The MCP gateway and the chat only know the tool's name, and the engine infers the category from it with a verb and an object of the same family: `delete_repository` is a cloud deletion, `get_secret` is a secret read, `rotate_api_key` is permissions. A tool whose name the engine does not recognize gets no category. For those, write your own rule on the tool's name.

### Sequences

| Setting | Default |
|---|---|
| How long the session remembers a secret or outside content | 120 minutes |
| Secret, then data going out | Ask for approval |
| Outside content, secret and data going out | Ask for approval |
| Velocity window | 60 seconds |
| More writes than this in the window asks for approval | 30 |
| More deletions than this in the window asks for approval | 10 |
| More sends than this in the window asks for approval | 10 |

The engine does not block on velocity unless you set a limit to block.

### Agents with nobody in front

An agent that runs on its own (a pipeline, a scheduled task) has nobody watching the screen. The person who launched it cannot approve its actions either: that would be approving their own request.

You choose who receives the requests from those agents: a user, an on-call group from your directory or the device owner. You set it for the whole organization, for a device group or for one device. If you choose nobody, the engine denies the action. The person who launched the run and the users linked to that device cannot approve it.

Each run has an approval budget over a 240-minute window:

| Limit per run | Default |
|---|---|
| Approved actions | 5 |
| Distinct destinations | 3 |
| Writes | 3 |

Past a limit, the engine denies the rest of the run. A rejection also ends it. Each approval covers one action: it leaves no 15-minute grant and the engine does not learn from it.

The endpoint agent declares that a run is unattended. An earlier agent version does not declare it, and the engine treats its runs as attended.

## Your own rules

Each rule matches on surface, action type, category, tool, MCP server, agent (Claude Code, Cursor…), destination host or a pattern over the command, and sets a verdict or adds score. When several match, the strictest wins. A policy holds up to 200 rules, and each pattern up to 200 characters. On save, the server tests each pattern under a time limit and rejects one that could hang.

A rule on the agent compares against the name the surface reports: `claude_code`, `cursor` or `codex` on the endpoint, `agent:<id>` on the gateway, `agent:<id>` or `chat` in the chat. It can be exact or a prefix ending in `*`, up to 64 characters, and `claude-code` and `claude_code` count as the same. The surface reports that name and it does not prove who the agent is: use it to narrow a rule that stops actions, never to exempt an agent.

A rule set to **Monitor only** records in Decisions what it would have done and stops nothing, while the rest of the policy keeps applying. Use it to try a new rule on real traffic before turning it on. The agent and the phone never see that rule's reasons. The rule list shows how many times each rule matched in the last 30 days.

## In the console

In **Inventory › Risk engine**:

- **Policy**: turn the engine on, apply or monitor only, the thresholds, the layers, the verdict for each sensitive action, from how many items an action counts as bulk (25 by default), the sequence limits and your own rules.
- **Try an action**: runs the policy you are editing on a sample action, with what the session did before, and shows the verdict, the score and the reasons. If the saved policy would decide something else, it shows that too. Nothing is saved or recorded.
- **Export and import**: the policy as a JSON file, for example to move a policy tested in another environment to production. Importing loads the draft; nothing changes until you save.
- **Decisions**: every decision other than allow from the last 90 days, with the user, the reasons, the host and whether a person approved or rejected the request. You can download them as CSV.
- **Approval requests**: how many requests for each reason were approved in the last 30 days and how many got no answer. A reason that is almost always approved adds friction without stopping anything. With 90 % approvals over 10 or more requests, the console offers to lower that category to record. It never offers it for payments, purchases, cloud deletion or permissions.

Viewing the policy and the decisions requires read access to the inventory. Changing the policy requires administrator access and a recent second factor.

## What is stored

Each decision other than allow is kept for 90 days with the reason codes, their measures (counts, minutes, a host), the surface, the score and the person's answer. Ask for approval and block also go to the activity logs. The engine never stores the command, the full destination or the call's arguments: from a URL it keeps only the host, and from the action, a hash that never leaves through the API or the CSV.

## Limits

- On the MCP gateway and in the chat, the category comes from the tool's name. The engine infers it conservatively: when in doubt, it sets no category. Your own rules cover what the name does not say.
- The probabilistic layers do not replace the rules. By default they only ask for approval.
- The engine decides on what the surfaces show it. An agent that calls an API directly, without going through the endpoint, the extension, the gateway or the chat, is out of its reach.
- A token on disk or in an environment variable bypasses the MCP gateway. The agent that reads it calls the service without going through SecureAI. [Short-lived cloud credentials](/en/security/cloud-credentials) cover that case for AWS, Google Cloud and Azure, once you remove the old credentials from the device.
- A local administrator can turn off the endpoint agent. From then on the engine does not see that device's actions.
- The endpoint agent declares that a run is unattended. The engine has no other way to check it.

## Related

- [Short-lived cloud credentials](/en/security/cloud-credentials)
- [Verifiable approval receipts](/en/security/approval-receipts)
