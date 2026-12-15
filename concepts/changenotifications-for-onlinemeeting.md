---
title: "Get change notifications for Microsoft Teams meeting call updates"
description: "Use change notifications in Microsoft Graph to subscribe to call started, call ended, and roster updates for Microsoft Teams online meetings, channels, and ad hoc calls, including per-participant changes."
author: "benlee-msft"
ms.localizationpriority: high
ms.subservice: "cloud-communications"
ms.custom: scenarios:getting-started
ms.date: 11/30/2026
ms.topic: how-to
---

# Get change notifications for Microsoft Teams meeting call event updates

Change notifications in Microsoft Graph enable you to subscribe to call-started, call-ended, and roster-updated events for Microsoft Teams online meetings, channels, and ad hoc calls. Change notifications provide a low-latency model by allowing you to maintain a subscription. You can also get the resource data in the notifications and therefore avoid calling the API to get the payload. 

A subscription has a maximum expiry period of three days. To persist the subscription for more than this period, a subscription renewal request must be made. For more information, see [Update subscription](/graph/api/subscription-update). Alternatively, a user can wait for the subscription to expire and create a new subscription with the same meeting resource.

This resource supports notifications with resource data. For more information about setting up notifications with resource data, see [Set up change notifications that include resource data](/graph/change-notifications-with-resource-data).

> [!NOTE]
> Effective June 30 2024, to get changes that occurred to an active meeting call, we recommend that you subscribe to [rich notifications](#rich-notifications).

## Permissions

The following permissions apply to the **meetingCallEvents** subscription. For **getAllCallEvents** and **getAllMembers** subscriptions, see the permissions tables in [Subscribe to call events across meetings, channels, and calls](#subscribe-to-call-events-across-meetings-channels-and-calls) and [Subscribe to per-participant changes by using getAllCallEvents/getAllMembers](#subscribe-to-per-participant-changes-by-using-getallcalleventsgetallmembers).

|Permission type      | Permissions (from least to most privileged)              | Supported versions |
|:--------------------|:---------------------------------------------------------|:-------------------|
|Delegated (work or school account) | Not supported. | Not supported. |
|Delegated (personal Microsoft account) | Not supported.    | Not supported. |
|Application | OnlineMeetings.Read.All, OnlineMeetings.ReadWrite.All | beta, v1.0  |

## Subscribe to online meeting call events

To get change notifications for the call events for a meeting, subscribe to `/communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents`, where the `joinWebUrl` is the URL-encoded value of the meeting join URL.

For example, the `joinWebUrl` in the following URL must be acquired for an online meeting. 

`https://teams.microsoft.com/l/meetup-join/19%3ameeting_ZmYwZTEyYjctZjA5MS00OTkzLWJhNzEtYzFiZDVjNGE0OGFj%40thread.v2/0?context=%7b%22Tid%22%3a%22909c6581-5130-43e9-88f3-fcb3582cde37%22%2c%22Oid%22%3a%22048c94fb-dda6-48b8-9fc8-6740ee418fb9%22%7d`

To park a subscription, the argument must be URL encoded and used as the `joinWebUrl` in the resource property, as shown in the following example.

`https%3A%2F%2Fteams.microsoft.com%2Fl%2Fmeetup-join%2F19%253ameeting_ZmYwZTEyYjctZjA5MS00OTkzLWJhNzEtYzFiZDVjNGE0OGFj%2540thread.v2%2F0%3Fcontext%3D%257b%2522Tid%2522%253a%2522909c6581-5130-43e9-88f3-fcb3582cde37%2522%252c%2522Oid%2522%253a%2522048c94fb-dda6-48b8-9fc8-6740ee418fb9%2522%257d`

> [!NOTE]
> Replace `{JoinWebUrl}` with the actual URL-encoded value when you specifiy the resource. The JoinWebURL for the meeting is included in the **joinWebUrl** property of the [onlineMeeting](/graph/api/resources/onlineMeeting) resource, or in the Teams client for a meeting.

Set `includeResourceData` to `true` and provide appropriate values for `encryptionCertificate` and `encryptionCertificateId` to subscribe to rich notifications.

### Subscription to rich notifications payload sample

```http
POST https://graph.microsoft.com/v1.0/subscriptions 
Content-Type: application/json

{
  "changeType": "updated",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "resource": "communications/onlineMeetings(joinWebUrl='https%3A%2F%2Fteams.microsoft.com%2Fl%2Fmeetup-join%2F19%253ameeting_ZmYwZTEyYjctZjA5MS00OTkzLWJhNzEtYzFiZDVjNGE0OGFj%2540thread.v2%2F0%3Fcontext%3D%257b%2522Tid%2522%253a%2522909c6581-5130-43e9-88f3-fcb3582cde37%2522%252c%2522Oid%2522%253a%2522048c94fb-dda6-48b8-9fc8-6740ee418fb9%2522%257d')/meetingCallEvents",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2021-02-01T11:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

> [!NOTE]
> Subscriptions to basic notifications are available for change notifications for meeting calls. However, because basic notifications only contain the resource ID and no other details, and an API that gets meeting call data with this ID isn't available, we recommend that subscribe to rich notifications for change notifications for meeting calls. For more information, see the [Rich notifications](#rich-notifications) section.

## Rich notifications
When you subscribe to rich notifications for change events in an active meeting call, details of the changes are encrypted in the notification payload.

### Rich notification payload example
```json
{
  "value": [{
    "subscriptionId": "{Subscription id}",
    "clientState": "{secretClientState}",
    "changeType": "updated",
    "tenantId": "{Organization/Tenant id}",
    "resource": "communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
    "subscriptionExpirationDateTime": "2022-02-28T00:00:00.0000000Z",
    "resourceData": {
      "@odata.id": "communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
      "@odata.type": "#microsoft.graph.callevent",
      "id": "{notificationId}'"
    },
    "organizationId": "{Organization/Tenant id}",
    "encryptedContent": {
      "data": "{Encrypted content}",
      "dataSignature": "{Encrypted data signature}",
      "dataKey": "{Encrypted data key for encrypting content}",
      "encryptionCertificateId": "{User specified id of encryption certificate}",
      "encryptionCertificateThumbprint": "{Encrpytion certification thumbprint}"
    }
  }],
  "validationTokens": ["{Validation Tokens}"]
}
```

#### Event notifications types

The following are the supported meeting events:
- callStarted - Events for when the meeting call started.
- callEnded - Events for when the meeting call ended.
- rosterUpdated - Events for when a participant joins and exits the call or lobby.
  - The **rosterUpdated** event contains a collection of meeting call participant changes in **participants@delta**. This collection depicts user participant changes in the meeting call roster. Participants with the **removedState** property represent participants who exited the collection. For more information, see [participant](/graph/api/resources/participant).
#### Decrypted payload examples

#### CallStarted
```json
{
  "@odata.type":"#microsoft.graph.callevent",
  "@odata.id":"communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
  "id":"{notificationId}'",
  "eventType":"callStarted",
  "eventDateTime":"2022-02-28T00:00:00.0000000Z",
}

```
#### CallEnded
```json
{
  "@odata.type":"#microsoft.graph.callevent",
  "@odata.id":"communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
  "id":"{notificationId}",
  "eventType":"callEnded",
  "eventDateTime":"2022-02-28T00:00:00.0000000Z",
}
```

#### RosterUpdated - Participant joins into call or lobby modality
```json
{
  "@odata.type": "#microsoft.graph.callevent",
  "@odata.id": "communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
  "id": "{notificationId}",
  "eventType": "rosterUpdated",
  "eventDateTime": "2022-02-28T00:00:00.0000000Z",
  "participants@delta": [
    {
      "info": {
        "identity": {
          "user": {
            "id": "f3ce5e01-0724-43c7-ae4d-80ca18703a96",
            "displayName": "A user roster update in the call",
            "tenantId": "f69f5191-20ae-4093-8dae-3ec09edeb253"
          }
        }
      },
      "isInLobby": false,
      "id": "e1018298-976a-4956-93e8-f58e43b0016c"
    },
    {
      "info": {
        "identity": {
          "user": {
            "id": "e8bbbe0e-6e3d-42db-9082-213abbe8ee5c",
            "displayName": "User roster update in the lobby of the call",
            "tenantId": "f69f5191-20ae-4093-8dae-3ec09edeb253"
          }
        }
      },
      "isInLobby": true,
      "id": "a7cc3ddb-a469-410d-8057-44dba3b0c073"
    }
  ]
}
```

#### RosterUpdated - Participant enters an inactive state (not in lobby or Call)
```json
{
  "@odata.type": "#microsoft.graph.callevent",
  "@odata.id": "communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
  "id": "{notificationId}",
  "eventType": "rosterUpdated",
  "eventDateTime": "2022-02-28T00:00:00.0000000Z",
  "participants@delta": [
    {
      "info": {
        "identity": {
          "user": {
            "id": "f3ce5e01-0724-43c7-ae4d-80ca18703a96",
            "displayName": "A user change within the meeting call",
            "tenantId": "f69f5191-20ae-4093-8dae-3ec09edeb253"
          }
        }
      },
      "isInLobby": false,
      "removedState": {
        "reason": "Participant has entered an inactive state in the roster."
      },
      "id": "e1018298-976a-4956-93e8-f58e43b0016c"
    }
  ]
}
```

#### RosterUpdated - Participant exits the call
```json
{
  "@odata.type": "#microsoft.graph.callevent",
  "@odata.id": "communications/onlineMeetings(joinWebUrl='{joinWebUrl}')/meetingCallEvents",
  "id": "{notificationId}",
  "eventType": "rosterUpdated",
  "eventDateTime": "2022-02-28T00:00:00.0000000Z",
  "participants@delta": [
    {
      "info": {
        "identity": {
          "user": {
            "id": "e98eb11c-8385-445e-8b19-4a2f169ac5bc",
            "displayName": "User that is leaving the call",
            "tenantId": "f69f5191-20ae-4093-8dae-3ec09edeb253"
          }
        }
      },
      "isInLobby": false,
      "removedState": {
        "reason": "Participant has left the meeting call."
      },
      "id": "347040dd-aa51-4ada-8a44-510c65a3a2d3"
    }
  ]
}
```

## Subscribe to call events across meetings, channels, and calls

The [meetingCallEvents](#subscribe-to-online-meeting-call-events) subscription described previously targets a single online meeting. To subscribe to call started, call ended, and roster updated events across a broader scope, use the **getAllCallEvents** function. The function is bound to different resources so that you can scope a subscription to online meetings, channels, or ad hoc calls.

All **getAllCallEvents** subscriptions have the following characteristics:

- They are available on the **beta** endpoint and support only the `updated` change type. Other change types are rejected.
- They return [callEvent](/graph/api/resources/callevent) resources (`callStarted`, `callEnded`, and `rosterUpdated`). Set **includeResourceData** to `true` and provide **encryptionCertificate** and **encryptionCertificateId** to receive [rich notifications with resource data](/graph/change-notifications-with-resource-data).
- They have a maximum expiration of three days and must be renewed to persist beyond that period.

> [!NOTE]
> In delegated scenarios, the subscriber must have access to the resource for which the subscription is created. For user-scoped subscriptions, the user ID in the resource path must match the signed-in user. For channel-scoped subscriptions, channel access is validated. For chat-scoped subscriptions, chat membership is validated.

### Online meetings

Subscribe to online meeting call events across a broader scope than a single meeting:

- `users/{userId}/getAllCallEvents` — call events for online meetings *organized by* the specified user, including roster updates for other participants in those meetings.
- `teams/getAllCallEvents` — call events for all online meetings and calls across the tenant (application only).

|Permission type      | Permissions (from least to most privileged)              | Supported versions |
|:--------------------|:---------------------------------------------------------|:-------------------|
|Delegated (work or school account) | OnlineMeetings.Read, OnlineMeetings.ReadWrite | beta |
|Delegated (personal Microsoft account) | Not supported.    | Not supported. |
|Application | OnlineMeetings.Read.All, OnlineMeetings.ReadWrite.All | beta |

> [!NOTE]
> Delegated permissions apply only to `users/{userId}/getAllCallEvents`. The `teams/getAllCallEvents` path supports only application permissions.

```http
POST https://graph.microsoft.com/beta/subscriptions
Content-Type: application/json

{
  "changeType": "updated",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "resource": "users/{userId}/getAllCallEvents",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-12-03T00:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

### Channels

Subscribe to `teams/{teamId}/channels/{channelId}/getAllCallEvents` to get call events for meetings hosted in a specific channel. The channel is identified by its thread ID (for example, `19:...@thread.tacv2`). This scope requires the following permissions: `ChannelCallEvents.Read` (delegated) allows the app to read call events for channel meetings that the signed-in user can access, and `ChannelCallEvents.Read.All` (application) allows the app to read call events for channel meetings without a signed-in user.

|Permission type      | Permissions (from least to most privileged)              | Supported versions |
|:--------------------|:---------------------------------------------------------|:-------------------|
|Delegated (work or school account) | ChannelCallEvents.Read | beta |
|Delegated (personal Microsoft account) | Not supported.    | Not supported. |
|Application | ChannelCallEvents.Read.All | beta |

```http
POST https://graph.microsoft.com/beta/subscriptions
Content-Type: application/json

{
  "changeType": "updated",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "resource": "teams/{teamId}/channels/{channelId}/getAllCallEvents",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-12-03T00:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

> [!NOTE]
> In delegated context, the access of the subscriber to the channel is validated to ensure the signed-in user is a member of the channel.

### Ad hoc calls

Subscribe to `chats/{chatId}/getAllCallEvents` to get call events for 1:1 and group ad hoc calls associated with a chat. The chat is identified by its thread ID (for example, `19:...@thread.v2`). This scope requires the following permissions: `ChatCallEvents.Read` (delegated) allows the app to read call events for ad hoc calls in chats that the signed-in user is a member of, and `ChatCallEvents.Read.All` (application) allows the app to read call events for ad hoc calls in chats without a signed-in user.

|Permission type      | Permissions (from least to most privileged)              | Supported versions |
|:--------------------|:---------------------------------------------------------|:-------------------|
|Delegated (work or school account) | ChatCallEvents.Read | beta |
|Delegated (personal Microsoft account) | Not supported.    | Not supported. |
|Application | ChatCallEvents.Read.All | beta |

```http
POST https://graph.microsoft.com/beta/subscriptions
Content-Type: application/json

{
  "changeType": "updated",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "resource": "chats/{chatId}/getAllCallEvents",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-12-03T00:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

> [!NOTE]
> In delegated context, the membership of the subscriber in the chat is validated.

## Subscribe to per-participant changes by using getAllCallEvents/getAllMembers

A `rosterUpdated` [callEvent](/graph/api/resources/callevent) carries a batch of participant changes in its **participants** collection. To be notified *once per participant change* instead of once per batch, subscribe to the `getAllCallEvents/getAllMembers` resource. When a `rosterUpdated` event occurs, Microsoft Teams fans the batched roster delta out into one **callParticipantChange** notification per participant added or removed, so a subscriber (for example, a Power Automate flow) is triggered for each individual member change.

The `getAllCallEvents/getAllMembers` subscriptions have the following characteristics:

- They are a separate subscription from **getAllCallEvents**. A `getAllCallEvents/getAllMembers` subscriber receives *only* the per-participant **callParticipantChange** notifications, never the batched `callEvent`.
- They emit only participant (member) changes derived from `rosterUpdated`. Non-roster events (`callStarted` and `callEnded`) don't produce a **callParticipantChange**.
- They use the same permissions as the **getAllCallEvents** scope that they extend.
- They support only the `created` and `deleted` change types, which you can combine as `created,deleted`. The `updated` change type is rejected. A subscription that includes `created` receives a notification for each participant that joined, and a subscription that includes `deleted` receives a notification for each participant that left. To receive both, subscribe to `created,deleted`.

### Subscription resource paths

| Resource path | Description | Permissions |
|:--|:--|:--|
| `teams/getAllCallEvents/getAllMembers` | Per-participant changes across all meetings and ad hoc calls in the tenant | OnlineMeetings.Read.All, OnlineMeetings.ReadWrite.All (application) |
| `users/{userId}/getAllCallEvents/getAllMembers` | Per-participant changes for meetings organized by the user | OnlineMeetings.Read, OnlineMeetings.ReadWrite (delegated); OnlineMeetings.Read.All, OnlineMeetings.ReadWrite.All (application) |
| `teams/{teamId}/channels/{channelId}/getAllCallEvents/getAllMembers` | Per-participant changes for meetings in a channel | ChannelCallEvents.Read (delegated); ChannelCallEvents.Read.All (application) |
| `chats/{chatId}/getAllCallEvents/getAllMembers` | Per-participant changes for ad hoc calls in a chat | ChatCallEvents.Read (delegated); ChatCallEvents.Read.All (application) |

### Subscribe to per-participant changes

The following example shows how to create a subscription to receive notifications when participants join or leave a channel meeting.

```http
POST https://graph.microsoft.com/beta/subscriptions
Content-Type: application/json

{
  "changeType": "created,deleted",
  "notificationUrl": "https://webhook.azurewebsites.net/api/resourceNotifications",
  "resource": "teams/{teamId}/channels/{channelId}/getAllCallEvents/getAllMembers",
  "includeResourceData": true,
  "encryptionCertificate": "{base64encodedCertificate}",
  "encryptionCertificateId": "{customId}",
  "expirationDateTime": "2026-12-03T00:00:00.0000000Z",
  "clientState": "{secretClientState}"
}
```

### callParticipantChange notification

Each fanned-out notification uses the `#microsoft.teams.callParticipantChange` type and a deterministic **id** of `{callEventId}_{index}` (the parent `callEvent` ID plus the zero-based participant index), which subscribers can use to de-duplicate retries. The **changeType** property of the resource is `added` when the participant has no **removedState**, and `removed` when it does. The **changeType** of the notification itself is `created` for an added participant and `deleted` for a removed participant.

The **callParticipantChange** type is defined in the `microsoft.teams` namespace (not `microsoft.graph`) and has the following properties.

| Property | Type | Description |
|:--|:--|:--|
| callConversationId | String | The ID of the call conversation, copied from the parent **callEvent**. |
| callEventType | String | The type of the parent **callEvent**. Always `rosterUpdated`. |
| changeType | String | The participant change. Possible values are: `added`, `removed`. |
| eventDateTime | DateTimeOffset | The date and time of the parent **callEvent**. |
| chatInfo | [chatInfo](/graph/api/resources/chatinfo) | The chat information, copied from the parent **callEvent**. Present when the call is associated with an online meeting. |
| id | String | The deterministic ID of the change, in the format `{callEventId}_{index}`. |
| joinWebUrl | String | The meeting join URL, copied from the parent **callEvent**. Present when the call is associated with an online meeting. |
| participant | [participant](/graph/api/resources/participant) | The single participant that was added or removed. Includes **removedState** when the participant was removed. |

The following examples show the notification resource data for a scheduled online meeting. The **@odata.id** for an ad hoc call is `users('{organizerId}')/adhocCalls('{callId}')/callEvents('{callEventId}_{index}')`.

#### Participant added

The following example shows the notification resource data that you receive when a participant joins the meeting.

```json
{
  "@odata.type": "#microsoft.teams.callParticipantChange",
  "@odata.id": "users('{organizerId}')/onlineMeetings('{onlineMeetingId}')/callEvents('{callEventId}_0')",
  "id": "{callEventId}_0",
  "changeType": "added",
  "callEventType": "rosterUpdated",
  "eventDateTime": "2026-04-03T21:06:52.4750378Z",
  "callConversationId": "f278fe1f-6ebc-4bf4-8a5b-3e9400000faf",
  "participant": {
    "info": {
      "identity": {
        "user": {
          "id": "6b7b3b2a-2c4b-4175-8582-41c9e685c1b5"
        }
      }
    },
    "isInLobby": false,
    "id": "b189e2bc-2a7d-4b05-bd37-43feee122230"
  }
}
```

#### Participant removed

The following example shows the notification resource data that you receive when a participant leaves the meeting.

```json
{
  "@odata.type": "#microsoft.teams.callParticipantChange",
  "@odata.id": "users('{organizerId}')/onlineMeetings('{onlineMeetingId}')/callEvents('{callEventId}_1')",
  "id": "{callEventId}_1",
  "changeType": "removed",
  "callEventType": "rosterUpdated",
  "eventDateTime": "2026-04-03T21:12:12.7549903Z",
  "callConversationId": "f278fe1f-6ebc-4bf4-8a5b-3e9400000faf",
  "participant": {
    "info": {
      "identity": {
        "user": {
          "id": "c7cef0e1-e386-4880-83d6-ab39f6b938f2"
        }
      }
    },
    "isInLobby": false,
    "removedState": {},
    "id": "790bb522-964a-43b3-b96c-bb4a517747a2"
  }
}
```

## Related content

- [Microsoft Graph change notifications](/graph/change-notifications-overview)
- [Microsoft Teams API overview](/graph/teams-concept-overview)
- [Online meeting resource](/graph/api/resources/onlineMeeting)
- [Meeting notification C# sample](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/graph-meeting-notification/csharp)
- [Meeting notification Node.js sample](https://github.com/OfficeDev/Microsoft-Teams-Samples/blob/main/samples/graph-meeting-notification/csharp)
