---
title: Webhook
title_category: Webhook + SIGNL4 Integration
parent: Integrations
description: Integrate Webhook with SIGNL4 for mobile alerting, on-call scheduling, acknowledgements and automated escalation.
permalink: /integrations/webhook/
redirect_from:
  - /integrations/webhook/webhook.html
  - /integrations/webhook/webhook
---

# SIGNL4 Integration with Webhook

The SIGNL4 webhook allows you to send events to your SIGNL4 team from external systems or applications. The base URL of the webhook is https://connect.signl4.com/webhook/. Other than the SIGNL4 REST API, authentication is based on a team / integration secret which is encoded in the request URL such as https://connect.signl4.com/webhook/{teamSecret}, where {teamSecret} is your SIGNL4 team or integration secret.

You can find more information about the SIGNL4 webhook API [here](https://connect.signl4.com/webhook/docs/).

## Any Payload

The SIGNL4 webhook API accepts a wide range of payload formats, allowing you to pass parameters based on your requirements or the data provided by your source system. SIGNL4 automatically interprets the payload and displays the resulting alert in an appropriate format.

For example, you can pass JSON payload but also plain text or XML are supported. Here are some examples:

JSON:
```
POST https://connect.signl4.com/webhook/{teamSecret}
Content-Type: application/json

{
    "Title": "Temperature Alert",
    "Message": "Temperature in stable too high.",
    "Temperature": "32,4 °C"
}
```

Text:
```
POST https://connect.signl4.com/webhook/{teamSecret}

Hello world.
```

XML:
```
POST https://connect.signl4.com/webhook/{teamSecret}
Content-Type: application/xml

<alert>
  <title>Test Alert 2</title>
  <message>High  utilization on  A1.</message>
</alert>
```

There are some reserved parameters ("X-S4-..."). For more information, see below.

## Trigger Alerts

The following is a sample payload to trigger an alert.

```json
{
    "Gate Id": "Gate Id",
    "Message": "Aggressive passenger",
    "Source": "Gate agent",
    "Type": "Security alert",
    "X-S4-Service": "Security",
    "X-S4-Location": "40.6413111,-73.7781391",
    "X-S4-AlertingScenario": "multi_ack",
    "X-S4-ExternalID": "INC091210"
}
```

### Special Parameters

The following parameters will enrich your alert or to influence its processing as follows:

**X-S4-Service**: Assigns the alert to the service/system category with the specified name.  
  
**X-S4-Location**: Transmit location information ('latitude, longitude') with your event and display a map in the mobile app.  
  
**X-S4-AlertingScenario**: If this event triggers an alert, allows to control how SIGNL4 notifies the team.
- **single_ack**  
    Only one person needs to acknowledge this alert.  
- **multi_ack**  
    The alert must be confirmed by the number of people who are on duty at the time this alert is created.  
- **emergency**  
    All people in the team are notified regardless of their duty status and must acknowledge the alert, which is also assigned to the built-in emergency category.
  
**X-S4-ExternalID**: If the event originates from a record in a 3rd party system, use this parameter to pass the unique ID of that record. That ID will be communicated in outbound webhook notifications from SIGNL4, which is great for correlation/synchronization of that record with the alert.  
  
**X-S4-Filtering**: Specify a boolean value of true or false to apply event filtering for this event, or not. If set to true, the event will only trigger a notification to the team, if it contains at least one keyword from one of your services and system categories (i.e. it is whitelisted).  
  
**X-S4-Status**: If you want to resolve an existing alert by an external id (X-S4-ExternalID), you can add this status parameter. It has three possible values:
- **new**  
    Default value which means that this event triggers a new alert.  
- **acknowledged**  
    If you want to acknowledge a previously triggered alert (e.g. someone responded in the 3rd party system and not in the mobile app during business hours), set the X-S4-Status to 'acknowledged' and provide an external ID via the 'X-S4-ExternalID' parameter for the alert you want to acknowledge. It is only possible to acknowledge an alert with a provided external id that initially triggered it.  
- **resolved**  
    If you want to resolve a previously triggered alert (e.g. monitoring system has auto-closed the event), make sure to set the X-S4-Status to 'resolved' and provide an external ID via the 'X-S4-ExternalID' parameter for the alert(s) you want to resolve. It is only possible to resolve a alert with a provided external id that initially triggered it.  

### Title and Message

To control your alert title and message you can use parameter names like "subject" or "title" for the alert title and "message" or "body" for the alert message.

### URL Query Parameters

Use these query parameters to match incoming events to existing SIGNL4 alerts and acknowledge or resolve them based on the status in your system.

- `ExtIdParam` specifies the payload field containing the event ID used to match the alert.
- `ExtStatusParam` specifies the payload field containing the event status.
- `ResolvedStatus` specifies the status value that resolves the alert.
- `AckStatus` specifies the status value that acknowledges the alert.

For nested JSON fields, use dot notation in `ExtIdParam` or `ExtStatusParam`, for example `level1.level2`.

Example:
```text
https://connect.signl4.com/webhook/teamsecret?ExtIdParam=Id&ExtStatusParam=Status&ResolvedStatus=UP&AckStatus=PENDING
```

> When you map the event ID and status using webhook URL query parameters, SIGNL4 processes the mapping without adding X-S4-ExternalID or X-S4-Status to the event details. In ExtIdParam and ExtStatusParam, use the exact field path and capitalization from the original JSON payload, such as alarmCase.id even if SIGNL4 displays it as Alarmcase.Id.

### Custom Payload

You can use your own JSON parameters as appropriate, e.g. HostName, SensorId, etc. SIGNL4 will try to display them in a nice format. 

You can try these steps out at the following URL:
[https://connect.signl4.com/webhook/docs/](https://connect.signl4.com/webhook/docs/)

- Open the description by clicking the "POST" button.
- Enter in Your Team Secret.
- Enter in the event data.
- Click "Try it Out".

![SIGNL4 Alert](https://docs.signl4.com/assets/images/signl4-alert.png)

## Close Alerts

In June 2020 we introduce the ability to use the webhook to update the status of an alert from the originating 3rd party system. Read more here: [https://www.signl4.com/blog/update-july-2020-resolve-alerts/](https://www.signl4.com/blog/update-july-2020-resolve-alerts/)

## Authentication and Security

The webhook uses a unique key, the so-called secret, for authentication. This secret is also a fixed part of its URL.  
Since the webhook is only accessible via TLS, the secret itself can never be read in plain text during data transmission (it is located in layer 7 of the OSI model, TLS encryption already takes effect from layer 4 of the OSI model).  
It is not possible to delete data via the SIGNL4 webhook. It is only used for event creation and can modify existing alarms. The URL should nevertheless be treated as highly confidential and only made accessible to authorized persons.

## Outbound Webhook

In addition to the inbound webhook used to trigger and update alerts (your tool -> SIGNL4), SIGNL4 also supports an outbound webhook. This outbound webhook can send status updates – such as acknowledgements, closures, annotations, and escalations – back to your tool.

You can find more information about the outbound webhook [here](https://docs.signl4.com/integrations/outbound-webhook/outbound-webhook.html). 

## Samples

### Simple curl Call

```bash
curl -d '{"Alert": "Hi.", "X-S4-ExternalId": "-1234", "X-S4-Status": "new"}' -H 'Content-Type: application/json'
https://connect.signl4.com/webhook/{team-secret}
```

### Trigger Alert

Trigger an alert.

```json
POST https://devconnect.signl4.com/webhook/{team-secret}
Content-Type: application/json

{
    "Title": "Test",
    "Message": "Alert",
    "X-S4-ExternalID": "sensor-id-1",
    "X-S4-Status": "new"
}
```

### Close Alert

Resolve (close) the previously triggered alert.

```json
POST https://devconnect.signl4.com/webhook/{team-secret}
Content-Type: application/json

{
    "X-S4-ExternalID": "sensor-id-1",
    "X-S4-Status": "resolved"
}
```

## Content-Types for Text, Images and Audio

Besides JSON, SIGNL4 also supports other content types for the HTTP POST requests.

Here is an example of x-www-form-urlencoded:

```

    POST The URL will be generated after creation. HTTP/1.1
    Host: connect.signl4.com
    Content-Type: application/x-www-form-urlencoded
    Content-Length: 73

    Title=Fire%20alert&Message=Fire%20alert&Param1=Value%201&Param2=Value%202

```

If you want to also submit a file with the webhook, you can use the content type multipart/formdata. The example below sends an content file with an icon as content with the event to your team. The content needs to be encoded in Base64, but can also be send in Binary format.

The following file formats are supported.

| Attachment type | Supported file format(s)            |
|-----------------|-------------------------------------|
| Image           | png, tiff, tif, jpeg, jpg, gif, bmp |
| Sound           | mp3, wav, aiff, m4a                 |
| Text            | txt                                 |
| Document        | pdf                                 |
| Video           | mov, mp4                            |

Each attachment may be maximum 4 MB in size.

Here is a sample request:

```

    POST The URL will be generated after creation. HTTP/1.1
    Host: connect.signl4.com
    Content-Type: multipart/form-data; boundary=----RandomGeneratedBoundary
    Content-Length: 2286

    ------RandomGeneratedBoundary
    Content-Disposition: form-data; name="Title"

    Fire alert
    ------RandomGeneratedBoundary
    Content-Disposition: form-data; name="Message"

    Fire alert
    ------RandomGeneratedBoundary
    Content-Disposition: form-data; name="Param1"

    Value 1
    ------RandomGeneratedBoundary
    Content-Disposition: form-data; name="Param2"

    Value 2
    ------RandomGeneratedBoundary
    Content-Disposition: form-data; name="Logo"; filename="S4_Icon_32.png"
    Content-Type: image/png
    Content-Transfer-Encoding: base64

    iVBORw0KGgoAAAANSUhEUgAAACAAAAAgCAIAAAD8GO2jAAAAAXNSR0IArs4c6QAAAARnQU1BAACx
    jwv8YQUAAAAJcEhZcwAADsEAAA7BAbiRa+0AAASBSURBVEhL1ZVdaFxFFIDPmXvv7r13b/Yn2d2S
    pEna1NY0tBF/qaAggi+l/kGliIKgPigqgqggIigiivTRVlBonxR81AQi9MGiIIgKjeBPbVDapEmz
    2W6yu9m/+zeeuXd2s+luMELy4Mche+bOzDlnzpw5gf89SEi1jfATzYQK58Dpb6D/V250wBAUBBVB
    Y6AypCFZ9zh3fCDxhC5XbhFkZCOEC9Nk11AhpqGlCkVl4HNoeLDmwJoLNYc3fHD9YH2Xk3dh3QED
    iCgQUzEVhayBGQNSUdQVcDmUbMjXeK7Gr9eh7PC6Jz5uESVIg8i2xtBUsc/AIYuNpdhEHwmOp9ge
    C9MGeUIO6HBKFFKufE5hiV3/Koo4QaBS+IkIDsTg5iS7I4P3TOw78tzbB594Zf99x/o1W8tdIutV
    VwhljHQ90Tvy5GvpR57vOXS3szDrlFdE0jpEUegMAYYCFP5IDx7uZfceHpl4d9I4cESJ96uZvcm7
    HkxBuXzx50IDig6vuojxzNDJc/bEA96uUdh7i3X/4/VfvvNWroWm2qHMC+hHVUSKknQIE0ePv6gk
    BgE0+iwEI9mHXh5OG2kdLU0ks/fRl2qpoXAvwXUrfuL1roVM4Yv8kAdRnQx0FawIGEPjcr4Ji2WT
    2YyhUSZRXMdNt8uJJtrIuDAWJr5N5A2TUMI4R4+jTUWydFnua8Lr5fpKgQqUqpYj1pfm5EQTN3dF
    7F+3LIXJ2wDxgqjGSw7k6rA4eRoalWCjZO382av5yqoNtaBG17465ds1OSeeul/68lRQj+vXG4qi
    0iUHusLolWFUAap9tZKPX/3JHDzArJRfzpe//mjmsw9nrvuXirBQhSK5KSxXf/tBSe9mEd2Z/7Nw
    5i37x2kR8AbjgehRuklBhEGPJp7YHgvGUjiWoAcBcSNi2+5i1Z8t8d9X+GyJHPDVhjiH6E4E5cD3
    19tBB6jr0oECInZLAyqVfhP6TUzroltQ3snitZownatR+FSmIktbfMtoGBGpclFFUQamCnEN4hGM
    qaAp4lZrrribks2pHdVd0fWE9U2D3gCaLQcBot+RKMITNT46OtmiQ9i+eMCkbD32EIyZUam2QXZ1
    w8oefYrtv9NdWVqdPlu58ocoUDkviPYkM8eeZSOHnOX5wtSn9aXLXY/U3YEaNYbfn6r0HwyHzG0U
    Tj7dmPkmHBLRRN/AB9PV5O5wyBqV/DvHnb9nwmE7shFtBFJHn2lZJ3w1ap54gxQ5j5B8+IWWdcKP
    xszHXhVF2YHsRRtBPnqrVJuoA6OgyHqjTPF9t0m9iTo8Tv/7OpG96AZpLC/I+SZeYYl71EWDBQzr
    uXk50cRdnqO6alloSdcUYXX6E79SlFsDypMfN/u6oDp1mtsNORe8OGoerc7fjkIvWeRuo0C1XLtw
    HpO7WCzhLP5V/Pw979svxPbmAl7M13/9HvsGmR5z5i6unnnTv3BOmG8zIiURN8MoOvF9n5orcj8M
    TX5dh3se9ykNmy4QYHJzB9tCs13vmHQt0+0EU4mYVHeGnU9Rx5dtFYB/AC0uoeMjRAaUAAAAAElF
    TkSuQmCC

    ------RandomGeneratedBoundary--
```

## Tips and Tricks

### Use API Key

You might want to use the webhook with an API key in the HTTP header for extra security. In this case you can use the endpoint **POST /v2/events/{webhookIdOrTeamId}** of the [SIGNL4 REST API](https://connect.signl4.com/api/docs/index.html?urls.primaryName=SIGNL4%20API%20V2).

The JSON content can be the same as for the SIGNL4 webhook API. Here is a sample call:

```
POST https://connect.signl4.com/api/v2/events/team-secret
X-S4-Api-Key: api-key
Content-Type: application/json

{
    "Title": "Test Alert",
    "Message": "Hello world"
}
```

## Code Snippets

You can find some sample code snippets [here](https://github.com/signl4/code-snippets).


