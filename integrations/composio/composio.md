---
title: Composio
title_category: Composio + SIGNL4 Integration
parent: Integrations
description: Connect AI agents to SIGNL4 through Composio for mobile alerting, on-call routing, and automated escalation.
permalink: /integrations/composio/
redirect_from:
  - /integrations/composio/composio.html
  - /integrations/composio/composio
---

# SIGNL4 Integration with Composio

[Composio](https://composio.dev/) is a platform that connects AI agents to external apps and APIs so they can perform actions such as sending a SIGNL4 alert.

An AI agent reviewing equipment readings can turn an exception into a mobile alert for the technician on duty. The [SIGNL4 toolkit in Composio](https://composio.dev/toolkits/signl4) gives the agent tools to look up teams, trigger alerts, and retrieve alert status. You can try the workflow in Composio Playground using a natural-language prompt.

[SIGNL4](https://www.signl4.com/) routes the alert according to the team's on-call schedule and notification settings. Responders can receive app push notifications, SMS, or voice calls and acknowledge alerts in the mobile app. If an alert goes unacknowledged, SIGNL4 can escalate it according to the team's policy.

Typical use cases include paging maintenance when equipment readings exceed a threshold, handing off an after-hours service outage with a summary of the agent's findings, and checking whether a responder has acknowledged an alert.

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/gRr5rFwrRz8?si=VmfwRJxo-ourbfyZ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Prerequisites

* A Composio account and a **Platform** project with access to **Toolkits** and **Playground**.
* A SIGNL4 account and an API key with access to the team you want to alert.
* A SIGNL4 test team with an on-duty responder and app push notifications enabled for the test.

## How to Integrate

### 1. Connect SIGNL4 in Composio

1. In the SIGNL4 web portal, go to **Integrations → API Keys** and create an API key for the integration.
2. In the [Composio dashboard](https://dashboard.composio.dev/), open **Platform** and select the project you will use in Playground.
3. Go to **Toolkits**, search for **SIGNL4**, and open the toolkit. Use **Add to project** if the toolkit offers that option.
4. Under **Auth Configs**, open the SIGNL4 configuration. If one does not exist, select **Create Auth Config**, choose **SIGNL4** and **API Key**, and save the configuration.
5. Select **Connect Account** and enter the SIGNL4 API key in the connection form. Keep the key out of chat prompts and screenshots.

![SIGNL4 authentication configuration in Composio](composio-signl4-auth-config.png)

### 2. Verify the Connection in Playground

Open **Playground** in the same project. If the session shows **all toolkits enabled**, type directly into the **Preview** chat. If you have restricted the session, include the `signl4` toolkit and allow **List Teams** and **Trigger SIGNL**.

> Use the SIGNL4 toolkit to list my teams. If the account is not connected, give me the connection link.

If the agent returns a connection link, complete the connection there and repeat the prompt. Confirm that the test team appears in the results.

### 3. Send a Test Alert

In the same Playground chat, use the prompt below. Replace **Maintenance Demo** with the exact name of your SIGNL4 test team.

> This is a demo drill. Motor M-17 on packaging line 3 went from 76°C to 88°C to 97°C in four minutes. The paging threshold is 90°C, and the line is still running.
>
> If the latest reading is above 90°C, use SIGNL4 to send exactly one alert to the team named “Maintenance Demo”. Start the title with “[DEMO]”. Include the current reading, the threshold, and the request to inspect motor M-17. If you cannot find the exact team, stop and tell me. Return the alert ID if available.

![Composio Playground triggering a SIGNL4 alert](composio-signl4-playground.png)

Open the push notification in the SIGNL4 app and tap **Acknowledge**. To show the status back in Playground, allow **Get SIGNL** if you have restricted the tools, then ask the agent to check whether the alert was acknowledged. Provide the alert ID if the agent asks for it.

![SIGNL4 Alert](https://docs.signl4.com/assets/images/signl4-alert.png)

## Example

An alert generated from the demo prompt might look like this:

> **[DEMO] Line 3 motor overheating**  
> Motor M-17 reached 97°C, above the 90°C threshold. Packaging line 3 is still running. Please inspect motor M-17.

## Troubleshooting

* **The agent cannot find SIGNL4.** Check that the toolkit is available in the same Platform project and that any Playground toolkit or tool filters allow it.
* **The agent cannot see the test team.** Check the connected account and verify that the SIGNL4 API key has access to that team.
* **The alert exists but no push arrives.** Check the team's on-call schedule, the responder's notification profile, and the phone's notification permissions.

## References

* [Composio SIGNL4 toolkit and tool list](https://composio.dev/toolkits/signl4)
* [Composio authentication guide](https://docs.composio.dev/docs/authentication)
* [SIGNL4 REST API and API key setup](https://docs.signl4.com/samples/rest-api-ai/)
