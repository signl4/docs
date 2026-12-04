---
title: SigNoz
title_category: SigNoz + SIGNL4 Integration
parent: Integrations
description: Route SigNoz observability alerts to SIGNL4 for on-call notification via app push, SMS, and voice calls, and close alerts automatically when the monitored condition recovers.
permalink: /integrations/signoz/
redirect_from:
  - /integrations/signoz/signoz.html
  - /integrations/signoz/signoz
---
# SIGNL4 Integration with SigNoz

[SigNoz](https://signoz.io/) is an OpenTelemetry-native observability platform that brings metrics, logs, and traces together. SigNoz alert rules can detect issues such as rising API latency, elevated error rates, or resource saturation.

With [SIGNL4](https://www.signl4.com/), SigNoz can notify the engineer on duty via app push, SMS, or voice call. Responders can acknowledge alerts on their phones. If no one responds, SIGNL4 escalates according to the team's configuration.

Typical use cases include:

* **API latency:** Page the on-call engineer when p95 latency stays above a threshold.
* **Application errors:** Notify the responsible team when the error rate of a production service rises.
* **Infrastructure capacity:** Escalate sustained CPU or memory saturation before it impacts availability.

## Prerequisites

* A [SIGNL4](https://www.signl4.com/) account and a team or integration secret.
* A SigNoz Cloud or self-hosted workspace with permission to configure notification channels and alert rules.
* A metric or another data source already available in SigNoz for the test alert. A self-hosted deployment must be able to reach `connect.signl4.com` over HTTPS.

## How to Integrate

### Create the SIGNL4 notification channel

1. In SigNoz, open **Alerts → Configuration → Notification Channels** and select **New Channel**.
2. Enter **SIGNL4** as the channel name and select **Webhook** as the type.
3. Enter the following **Webhook URL** as a single line. Replace `<integration-secret>` with your SIGNL4 team or integration secret.

   ```text
   https://connect.signl4.com/webhook/<integration-secret>?ExtIDParam=groupKey&ExtStatusParam=status&ResolvedStatus=resolved
   ```

4. Under **Authentication**, select **None**. The SIGNL4 secret in the URL authenticates the request.
5. Keep **Send resolved alerts** enabled. This setting is on by default and is available when editing the channel.
6. Select **Test** and confirm that the notification arrives in SIGNL4. Save the channel.

![SigNoz SIGNL4 webhook channel](signoz-signl4-webhook.png)

### Route an alert rule to SIGNL4

1. Create or edit an alert rule in SigNoz. For example, use a metric-based rule that fires when the p95 request latency of a production service stays above your threshold.
2. In the rule's notification settings, select the **SIGNL4** channel.
3. Give the rule a descriptive name, such as **Checkout API latency high**. Add a summary with the affected service and the condition that triggered the alert.
4. Save the rule.

To create the channel programmatically, follow the [SigNoz webhook channel API example](https://signoz.io/docs/alerts-management/notification-channel/webhook/#configure-programmatically). Use the SIGNL4 webhook URL above and set `sendResolved` to `true`.

### How automatic resolution works

SigNoz sends an Alertmanager-style webhook payload. The URL parameters tell SIGNL4 which fields to use:

| URL parameter | Value | Purpose |
| --- | --- | --- |
| `ExtIDParam` | `groupKey` | Uses the SigNoz alert group key to correlate firing and recovery notifications. |
| `ExtStatusParam` | `status` | Reads the top-level status of the alert group. |
| `ResolvedStatus` | `resolved` | Closes matching SIGNL4 alerts when SigNoz reports the group as resolved. |

A webhook payload can contain several alert instances. Recovery is applied to the **group** and takes effect when SigNoz reports that group as resolved.

## Example

The checkout API starts responding slowly after a deployment. SigNoz detects that p95 latency exceeds the configured threshold and sends the alert to SIGNL4. SIGNL4 notifies the engineer on duty and escalates if the alert remains unacknowledged. When latency recovers and SigNoz sends a `resolved` notification for the same group, SIGNL4 closes the matching alert.

### Test It

1. Create a test rule using a metric you already collect. Set the threshold so the rule fires, then confirm that the on-call responder receives the SIGNL4 alert.
2. Bring the metric back within the threshold. Allow time for SigNoz to evaluate the rule and send the recovery notification.
3. Verify that the original alert closes in SIGNL4. This tests the recovery mapping in addition to the delivery checked by the channel's **Test** button.

The alert in SIGNL4 might look like this.

![SIGNL4 Alert](https://docs.signl4.com/assets/images/signl4-alert.png)

## Troubleshooting

* **No alert arrives:** Check the webhook URL and integration secret. Confirm that the alert rule uses the **SIGNL4** channel and that your SigNoz deployment can reach the webhook over HTTPS.
* **The alert stays open after recovery:** Verify that **Send resolved alerts** is enabled, that the webhook URL includes all three mapping parameters, and that SigNoz sends a top-level `status` of `resolved` with the same `groupKey` used for the firing notification.

## References

* [SigNoz webhook notification channel](https://signoz.io/docs/alerts-management/notification-channel/webhook/)
* [SigNoz metric-based alert rules](https://signoz.io/docs/alerts-management/metrics-based-alerts/)
* [SIGNL4 webhook integration](https://docs.signl4.com/integrations/webhook/)
* [SIGNL4 Prometheus Alertmanager integration](https://docs.signl4.com/integrations/prometheus/)
