---
id: splunk-security
title: "Splunk Security Integration"
sidebarTitle: "Splunk"
icon: "/img/icons/splunk.svg"
sidebar_label: "Splunk Security"
description: "Integration Guide: Connecting Splunk SIEM with HiperAI via HTTP Event Collector (HEC)"
---



# Splunk Security Integration

Integration Guide: Connecting Splunk SIEM with HiperAI

This guide describes the necessary steps to configure Splunk to receive security logs from HiperAI via the HTTP Event Collector (HEC).

## Choose How to Integrate

You can integrate Splunk with SecureAI in two ways. In both, SecureAI sends events to your Splunk HTTP Event Collector (HEC), so you always complete steps 1 to 6 of this guide. The difference is what Splunk does with those events.

<Tabs>
<Tab title="Option 1: Official app (recommended)">

Install the [HiperAI SecureAI](https://splunkbase.splunk.com/app/10907) app from Splunkbase. Hiper AI publishes it, it is free, and it runs on Splunk Enterprise and Splunk Cloud, versions 9.0 to 10.6. The app adds:

- Field extraction for every `secureai:*` sourcetype.
- CIM mapping (Authentication, Alerts, Data Loss Prevention and Change data models), so Splunk Enterprise Security picks up SecureAI findings.
- The **SecureAI Overview** dashboard: security findings, DLP blocks, failed sign-ins, SMLTP gateway decisions, AI usage by user and endpoint agent activity.
- Three example alerts, shipped disabled.

<div class="mac-window">
  ![HiperAI SecureAI app on Splunkbase](/img/splunk%20images/0%20-%20Splunkbase%20listing.png)
</div>

To install it, go to **Apps > Find More Apps** in Splunk, search for `HiperAI SecureAI` and click **Install**. You can also download the package from [Splunkbase](https://splunkbase.splunk.com/app/10907) and upload it under **Apps > Manage Apps > Install app from file**.

The app searches the `secureai_logs` index; if you use another one, change the `secureai_index` macro under **Settings > Advanced search > Search macros**.

Then follow steps 1 to 6 to configure HEC.

</Tab>
<Tab title="Option 2: HEC only">

You install nothing in Splunk. Events land in the index as JSON and you can search them with SPL, but with no CIM mapping, no dashboard and no example alerts.

Follow steps 1 to 6 to configure HEC. If you install the app later, it picks up the events already in the index.

</Tab>
</Tabs>

## Step 1: Create a New Index

First, we will create a dedicated space to store the application's logs.

### A. From the Splunk home screen, navigate to Settings > Indexes.

<div class="mac-window">
  ![Splunk Settings Indexes](/img/splunk%20images/1%20-%20Splunk%20Integration.png)
</div>

### B. Click the New Index button in the top-right corner.

### C. Configure the index:

- **Index Name**: `secureai_logs` (the default in the SecureAI console and in the app; the screenshots show a different name)
- Leave all other options with their default values for a standard configuration.
- Click **Save**.

<div class="mac-window">
  ![Splunk Index Configuration](/img/splunk%20images/2%20-%20Splunk%20Integration.png)
</div>

Your new index is now created and ready to receive data.

## Step 2: Enable the HTTP Event Collector (HEC)

Next, we will ensure that Splunk is listening for incoming data requests.

### A. Go to Settings > Data Inputs.

<div class="mac-window">
  ![Splunk Data Inputs](/img/splunk%20images/3%20-%20Splunk%20Integration.png)
</div>

### B. Under "Local inputs," click on HTTP Event Collector.

<div class="mac-window">
  ![Splunk HTTP Event Collector](/img/splunk%20images/4%20-%20Splunk%20Integration.png)
</div>

### C. In the top-right corner, click Global Settings.

### D. Verify the following configuration:

- **All Tokens**: Must be Enabled.
- **Enable SSL**: (Optional) This is recommended for production environments but can be disabled for initial testing.
- **HTTP Port Number**: Ensure the port is 8088.
- Click **Save**.

<div class="mac-window">
  ![Splunk HEC Global Settings](/img/splunk%20images/5%20-%20Splunk%20Integration.png)
</div>

## Step 3: Create the HEC Token

The token is the secure access key that our application will use to authenticate with Splunk.

### A. Return to the HTTP Event Collector page (Settings > Data Inputs > HTTP Event Collector).

### B. Click the New Token button.

<div class="mac-window">
  ![Splunk New Token Button](/img/splunk%20images/6%20-%20Splunk%20Integration.png)
</div>

### C. Token Configuration (Tab 1):

- **Name**: `token_secureai_app`
- **Description**: (Optional) Add a brief description.
- **Enable indexer acknowledgment**: **IMPORTANT**: Ensure this checkbox is unchecked.
- Click **Next**.

<div class="mac-window">
  ![Splunk Token Configuration](/img/splunk%20images/7%20-%20Splunk%20Integration.png)
</div>

### D. Input Settings (Tab 2):

- **Source Type**: Click Select. In the search field, type `_json` and select it from the list. This tells Splunk to expect data in JSON format.
- **Allowed Indexes**: In the "Available indexes" column, find the index we created (`secureai_logs`) and click it to move it to the "Selected indexes" column.
- **Default Index**: Select `secureai_logs` from the dropdown menu.

<div class="mac-window">
  ![Splunk Input Settings](/img/splunk%20images/8%20-%20Splunk%20Integration.png)
</div>

- Click **Review** and then **Submit**.

<div class="mac-window">
  ![Splunk Review and Submit](/img/splunk%20images/9%20-%20Splunk%20Integration.png)
</div>

### E. Copy the Token Value!

Splunk will now display the token value. Copy it immediately and save it in a secure location. This is the token you will need to configure in our application.

<div class="mac-window">
  ![Splunk Token Value](/img/splunk%20images/10%20-%20Splunk%20Integration.png)
</div>

## Step 4: Finalize and Share Information

You're almost done. Just one final step.

### A. Gather the Information

To complete the integration, the application needs the following three pieces of information:

1. **HEC URL**: The address of your Splunk server and the HEC port (e.g., `http://splunk.yourcompany.com:8088/services/collector`).
2. **The HEC Token**: The value you copied in the previous step.
3. **The Index Name**: The name of the index you created (`secureai_logs`).

<div class="mac-window">
  ![Splunk Index Information](/img/splunk%20images/11%20-%20Splunk%20Integration.png)
</div>

### B. Review Firewall Rules

Ensure that any firewall between the application server and your Splunk server allows traffic on the HEC port (typically TCP 8088).

## Step 5: Note on Data Format (Sourcetype)

SecureAI sets the sourcetype of each event from its event type: `secureai:<event_type>`, for example `secureai:policy_violation` or `secureai:audit_log`. That value overrides the `_json` sourcetype you selected for the token, so you don't need to do anything else.

To search every SecureAI event, use `sourcetype="secureai:*"`, or the `` `secureai_events` `` macro if you installed the app. Each event carries its own time in `_time` (when it happened, not when it arrived) and the index you entered in the console.

## Step 6: Verify the Integration

Once you have entered the integration details into the SecureAI application, you can verify that the connection is working correctly.

### A. Test the Connection

Use the "Test Connection" button within our application. This will send a test event to your Splunk index.

<div class="mac-window">
  ![Splunk Test Connection](/img/splunk%20images/12%20-%20Splunk%20Integration.png)
</div>

You will see a success message if the event was sent correctly or an error message if any of the provided data is incorrect.

### B. Find the Test Event in Splunk

To see if the event arrived in Splunk, go to the Search & Reporting app.

In the search bar, run a search for your index (e.g., `index="secureai_logs"`).

Set the Time Range to "Last 24 hours". You should see the test log appear in the results.

<div class="mac-window">
  ![Splunk Search Results](/img/splunk%20images/13%20-%20Splunk%20Integration.png)
</div>

**Note**: Depending on network traffic and system load, it can sometimes take up to 10 minutes for logs to appear in Splunk.

## Done!

With these steps, your Splunk instance is fully configured to integrate with SecureAI 😎.
