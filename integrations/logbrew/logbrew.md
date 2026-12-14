---
title: LogBrew
title_category: LogBrew + SIGNL4 Integration
parent: Integrations
description: Send LogBrew alerts to SIGNL4 for mobile notifications, on-call routing, and automated escalation.
permalink: /integrations/logbrew/
redirect_from:
  - /integrations/logbrew/logbrew.html
  - /integrations/logbrew/logbrew
---

# SIGNL4 Integration with LogBrew

[LogBrew](https://logbrew.co/) is an observability platform that groups application errors into issues and links them to logs, traces, and releases. Its generic webhooks can forward selected project alerts to SIGNL4.

SIGNL4 routes alerts to the on-call team via mobile app push, SMS, or voice calls. Responders can acknowledge alerts from their phones, and SIGNL4 escalates unacknowledged alerts according to the team's escalation policy.

Typical use cases include:

- Page the on-call engineer when a resolved checkout error returns after a release.
- Escalate a spike in production API errors when a LogBrew event count rule fires.
- Notify the owner of a critical background service when it stops sending telemetry.

## Prerequisites

- A [SIGNL4](https://www.signl4.com/) account with a team and an incoming webhook URL.
- A LogBrew project receiving telemetry and permission to manage project webhooks (`project_access_manage`).
- For rule-based paging, a LogBrew alert rule for the relevant service and environment.

## How to Integrate

### 1. Get your SIGNL4 webhook URL

Copy the incoming webhook URL for your SIGNL4 team or integration. It has the following format.

```text
https://connect.signl4.com/webhook/{teamSecret}
```

The URL contains the credential used to authenticate requests to SIGNL4. Store it as a secret and redact it from screenshots and logs. See the [SIGNL4 webhook documentation](https://docs.signl4.com/integrations/webhook/).

### 2. Add a generic webhook in LogBrew

Add a project webhook named **SIGNL4**, select the **Generic** format, and use your SIGNL4 webhook URL as the destination. Choose which LogBrew events should page the team.

| LogBrew event | When to use it |
| --- | --- |
| `new_issue` | Page when a new grouped issue appears in the project. |
| `regressed_issue` | Page when a resolved issue occurs again. |
| `alert_rule` | Page on rules you configure, such as a production error spike or a missed heartbeat. Set `rule_ids` to limit delivery to specific rules. An empty list selects all project rules. |

For a given condition, choose either the issue event or the corresponding alert rule. Subscribing to both can produce two deliveries for the same issue.

You can also create the webhook with the LogBrew API. In the example below, set `LOGBREW_PROJECT_ID`, `LOGBREW_API_TOKEN`, and `SIGNL4_WEBHOOK_URL` first. Use a LogBrew API token authorized to manage the project's webhooks. This example subscribes only to regressions.

```bash
jq -n --arg url "$SIGNL4_WEBHOOK_URL" \
  '{name: "SIGNL4", format: "generic", url: $url, events: ["regressed_issue"]}' |
  curl --fail-with-body --silent --show-error \
    -X POST "https://api.logbrew.co/api/projects/${LOGBREW_PROJECT_ID}/webhooks" \
    -H "Authorization: Bearer ${LOGBREW_API_TOKEN}" \
    -H "Content-Type: application/json" \
    --data-binary @-
```

LogBrew returns the webhook ID and shows its signing secret once. The direct connection uses the secret in the SIGNL4 URL for authentication. If your deployment requires verification of LogBrew's HMAC signature, send the webhook to a relay that verifies it before forwarding the event to SIGNL4. See the [LogBrew webhook reference](https://docs.logbrew.co/reference/webhooks).

### 3. Test the integration

1. Use LogBrew's test-delivery endpoint for the webhook. Set `LOGBREW_WEBHOOK_ID` to the ID returned when you created it. This can create a real SIGNL4 alert, so use a test team or coordinate the test with the on-call responder.

   ```bash
   curl --fail-with-body --silent --show-error \
     -X POST "https://api.logbrew.co/api/projects/${LOGBREW_PROJECT_ID}/webhooks/${LOGBREW_WEBHOOK_ID}/test" \
     -H "Authorization: Bearer ${LOGBREW_API_TOKEN}"
   ```

2. Check that LogBrew reports a successful delivery and that the on-call responder receives and can acknowledge the alert in SIGNL4.
3. Trigger a matching event in a test project to verify the subscription itself. For the regression example, resolve a test issue in LogBrew and send another occurrence of the same error. Allow a few minutes for LogBrew to evaluate the event and deliver the webhook.

## Example

A checkout error returns after a deployment. LogBrew sends a `regressed_issue` webhook with a summary in `text`, the affected project and issue, and a `url` for opening the issue in LogBrew. SIGNL4 pages the on-call engineer, who acknowledges the alert and follows the link to investigate.

The integration sends events from LogBrew to SIGNL4. Acknowledge and close the SIGNL4 alert in SIGNL4, and manage the application issue in LogBrew.

The alert in SIGNL4 might look like this.

![SIGNL4 Alert](https://docs.signl4.com/assets/images/signl4-alert.png)

## Troubleshooting

- **No delivery in LogBrew.** Check that the webhook is active, the event is subscribed, and any selected rule matches the service, environment, and event conditions. Check delivery history for the last HTTP status.
- **Delivery succeeded but nobody was notified.** Confirm the webhook points to the intended SIGNL4 team. Check that team's event history, filtering, on-call schedule, and notification settings.
- **Two alerts for one issue.** Check for overlapping issue-event and alert-rule subscriptions or multiple webhooks pointing to the same team.

## References

- [LogBrew alerting guide](https://logbrew.co/en/guides/alerting)
- [LogBrew webhook reference](https://docs.logbrew.co/reference/webhooks)
- [LogBrew on GitHub](https://github.com/LogBrewCo)
- [LogBrew documentation source](https://github.com/LogBrewCo/docs)
- [SIGNL4 webhook documentation](https://docs.signl4.com/integrations/webhook/)
