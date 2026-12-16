This page collects the reference information for the [MNotify API](api-reference.md) that does not directly describe its operations and structures: enumeration values, data validation rules and message content rules.

## Reference values

### Priority

| Member | Description |
|--------|-------------|
| Medium | The notification does not have any specific importance. |
| Low | The importance of the notification is low. |
| High | The importance of the notification is high. |

### NotificationStatus

| Member | Description |
|--------|-------------|
| Pending | The notification request was enqueued for sending. |
| Resolving | The final recipients are being identified, and their preferences are being read. |
| Sending | The final notification is ready to be sent to the resolved recipient and the identified Notification Channel. |
| Sent | The notification was sent to the Notification Channel. |
| Delivered | Notification Channel acknowledged notification delivery. |
| Read | The recipient confirms notification was read. |
| Cancelling | The notification request is in the process of being cancelled. |
| Cancelled | The notification request was successfully canceled. |
| Failed | The notification request was not sent to all recipient channels (except the EVO cabinet channel). Failed notification request failed, and failure code is included in the notification status response. |

### Channel

| Member | Description |
|--------|-------------|
| Email | The notification delivery channel is e-mail. |
| Web push | The notification delivery channel is browser(web push). |
| EVO app | The notification delivery channel is a push notification to the EVO app. Not all institutions are allowed to send push notifications. |
| Telegram | The notification delivery channel is Telegram. |
| MCabinet | The notification is sent to EVO cabinet. |

## Validation rules

| Field name | Validation conditions |
|------------|----------------------|
| IDNP | strictly 13 digits |
| Mail address | caracter@caracter.caracter<br>addresses in the .ru domain are not allowed |
| Attachments per message | maximum 20 |
| Attachment size | maximum 10 MB per attachment |
| Message field lengths (campaign name, subject, body, push title and text) | See [Message content rules](#message-content-rules) |
| Cancel the notification request | the notification request can not be canceled if:<br>- the notification channel does not support it<br>- the notification was already delivered |

## Message content rules

These rules apply to notification requests (`POST /api/Notification`) and to templates (`POST /api/Template`, `PUT /api/Template/{id}`).

### Length limits

| Field | Limit |
|-------|-------|
| Campaign name | 60 characters |
| Subject | 41 characters |
| Body | 4000 characters |
| BodyShort | 800 characters |
| Push notification title (web push, EVO app) | 40 characters |
| Push notification text (web push, EVO app) | 400 characters |

### HTML in the message body

The `Body` field accepts HTML. Use only the tags listed below.

| Category | Tags |
|----------|------|
| Text and structure | `<p>`, `<br>`, `<div>`, `<span>`, `<blockquote>`, `<hr>` |
| Formatting | `<strong>`, `<b>`, `<em>`, `<i>`, `<u>`, `<s>` |
| Headings | `<h1>`, `<h2>`, `<h3>`, `<h4>`, `<h5>`, `<h6>` |
| Lists | `<ul>`, `<ol>`, `<li>` |
| Links | `<a>` |
| Tables | `<table>`, `<caption>`, `<colgroup>`, `<col>`, `<thead>`, `<tbody>`, `<tfoot>`, `<tr>`, `<th>`, `<td>` |

!!! warning "No inline CSS"
    Do not use inline CSS. Every `style` attribute is stripped from the message before delivery, so colours, fonts, spacing and any layout that depends on them will not appear to the recipient. Format content only with the tags above.
