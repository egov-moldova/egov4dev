This page lists the values of the enumerations (`Priority`, `NotificationStatus`, `Channel`) used by fields in the [API reference](api-reference.md#structures).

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
| MCabinet | The notification is sent to EVO cabinet. |
