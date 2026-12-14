---
title: "chatToChannelMigrationEventMessageDetail resource type"
description: "Represents details of a chat-to-channel migration event."
author: "mehakagarwal"
ms.date: 11/09/2026
ms.localizationpriority: medium
ms.subservice: "teams"
doc_type: resourcePageType
toc.title: "Chat-to-channel migration event message detail"
---

# chatToChannelMigrationEventMessageDetail resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents details of a chat-to-channel migration event. This type is returned on the system event message in the source [chat](../resources/chat.md) that records the migration, and on the system event message in the destination [channel](../resources/channel.md) that records its creation from the chat.

Inherits from [eventMessageDetail](../resources/eventmessagedetail.md).

## Properties

|Property|Type|Description|
|:---|:---|:---|
|initiator|[identitySet](../resources/identityset.md)|Identity of the user who initiated the migration. Read-only.|
|migratedAtDateTime|DateTimeOffset|Date and time when the chat was migrated, in UTC. The timestamp uses ISO 8601 format. Read-only.|
|sourceChatId|String|ID of the chat that was migrated. Read-only.|
|targetChannel|[channelIdentity](../resources/channelidentity.md)|Identity of the channel that the chat was migrated to, and the team that contains it. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.chatToChannelMigrationEventMessageDetail"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.chatToChannelMigrationEventMessageDetail",
  "sourceChatId": "String",
  "targetChannel": {
    "@odata.type": "microsoft.graph.channelIdentity"
  },
  "migratedAtDateTime": "String (timestamp)",
  "initiator": {
    "@odata.type": "microsoft.graph.identitySet"
  }
}
```


## Related content
- [Example response for an event message about a chat-to-channel migration](/graph/system-messages/#chat-to-channel-migration)
- For more information about other types of events, see [System messages](/graph/system-messages).
