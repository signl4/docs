---
title: Priva
title_category: Priva + SIGNL4 Integration
parent: Integrations
description: Route Priva alarms to SIGNL4 via email or the Building Automation Notification API for on-call alerting via app push, SMS, and voice calls.
permalink: /integrations/priva/
redirect_from:
  - /integrations/priva/priva.html
  - /integrations/priva/priva
---
# SIGNL4 Integration with Priva

[Priva](https://www.priva.com/) provides climate control, irrigation, and building automation solutions. Its Notification Center brings together alarms from greenhouse and building management systems.

With [SIGNL4](https://www.signl4.com/), an alarm can reach the technician on duty via app push, SMS, or voice call. The technician can acknowledge it on their phone, and SIGNL4 escalates according to the team's configuration if no one responds.

* **Greenhouse climate:** Alert the grower on duty when a greenhouse compartment exceeds its temperature limit.
* **Irrigation:** Notify the responsible technician if low water pressure interrupts an irrigation cycle.
* **Building automation:** Escalate an after-hours air-handling unit fault to the facilities team.

## Prerequisites

* A SIGNL4 account and a team with its on-call schedule and escalation policy configured.
* A Priva site with alarms available in Notification Center.
* **Email:** A Priva user who receives alarm emails for the site, access to configure mail forwarding, and the SIGNL4 team's email address.
* **Webhook:** Access to Priva's Building Automation Notification API, permission to register a callback and subscribe to the relevant sites and alarm groups, and an HTTPS endpoint to receive the callbacks. See [Priva Building Automation API services](https://support.priva.com/hc/en-us/articles/11886166906396-What-are-Building-Automation-API-services).

![Priva Notification Center](priva-notification-center.png)

## How to Integrate

| Option | Priva source | Delivery to SIGNL4 |
| --- | --- | --- |
| [Email](#option-1-email) | Notification Center for horticulture or building automation | Forward selected alarm emails to the SIGNL4 team address. |
| [Webhook](#option-2-webhook) | Building Automation Notification API | Receive structured callbacks and map them to the SIGNL4 webhook, with optional automatic resolution. |

### Option 1: Email

1. Copy your team's SIGNL4 email address, which has the format `{teamsecret}@mail.signl4.com`. See [SIGNL4 Email Integration](https://docs.signl4.com/integrations/email/).
2. In Priva Notification Center, open **Notification preferences** and enable email for the recipient who will forward the alarms. Check that personal and organizational rules allow the alarms you want to send. If Building Automation scheduling is active, verify that the recipient is covered whenever SIGNL4 should receive those alarms. See [Priva email notifications](https://support.priva.com/hc/en-us/articles/5173125789714-How-to-receive-notifications-email-SMS-text-message) and [Priva notification rules](https://support.priva.com/hc/en-us/articles/4402991349778-How-to-set-up-rules).
3. In the recipient's mailbox or mail gateway, create a rule that forwards the selected Priva alarm emails to the SIGNL4 address. Use a real Priva message to check the sender and subject before setting the rule. Preserve the subject and body so the responder can see the alarm details. If the mailbox receives recovery emails, filter them out unless you have configured a separate rule to format them as SIGNL4 resolution events.
4. Trigger a test alarm in Priva. Verify that the mailbox receives it, the rule forwards it, and SIGNL4 alerts the technician on duty.

### Option 2: Webhook

Priva's Building Automation Notification API sends HTTP callbacks for subscribed sites and alarm groups. An HTTPS receiver, such as an Azure Function or a workflow with an HTTP trigger, can handle Priva's callback requirements and turn each relevant event into a SIGNL4 request. For registration and callback details, see the [Priva API portal](https://apiportal.priva.com/).

1. Deploy an HTTPS receiver and configure it to handle callback validation and authentication according to the Priva API documentation.
2. In the Priva Notification API, register the receiver URL and subscribe it to the sites and alarm groups you want to monitor.
3. Trigger a test alarm and inspect the callback. Map the alarm description, site, and other available details to SIGNL4. If you want automatic resolution, identify a stable alarm identifier shared by activation and clear callbacks. Include the site identifier in the correlation value if the alarm ID is only unique within a site.
4. Configure the receiver to send an HTTP POST with `Content-Type: application/json` to your team webhook. Store the webhook URL as a secret in the receiver. See [SIGNL4 Webhook Integration](https://docs.signl4.com/integrations/webhook/).

   ```text
   https://connect.signl4.com/webhook/{teamSecret}
   ```

For an alarm activation, the receiver could send this JSON to SIGNL4. The example uses illustrative values and the SIGNL4 field names.

```json
{
  "Title": "Priva: Air-handling unit fault",
  "Message": "AHU-02 reported a supply fan fault at West Campus.",
  "Site": "West Campus",
  "Equipment": "AHU-02",
  "X-S4-ExternalID": "west-campus:ahu-02-supply-fan-fault",
  "X-S4-Status": "new"
}
```

If Priva delivers a clear callback for the same alarm and the receiver can match it to the same external ID, send the following payload to resolve the SIGNL4 alert.

```json
{
  "X-S4-ExternalID": "west-campus:ahu-02-supply-fan-fault",
  "X-S4-Status": "resolved"
}
```

![Example SIGNL4 IoT alert](https://docs.signl4.com/assets/images/signl4-iot.png)

## Test the Integration

1. Trigger a test alarm for a site and alarm group covered by your setup. Confirm that SIGNL4 displays enough detail to identify the site and equipment and notifies the intended on-call team member.
2. Acknowledge the alert in SIGNL4. If you are testing escalation, let a test alert go unacknowledged until the next configured escalation step.
3. If webhook resolution is configured, clear the Priva alarm and confirm the same SIGNL4 alert closes. If both delivery methods are enabled, check for duplicate alerts and route each alarm group through one method where possible.
