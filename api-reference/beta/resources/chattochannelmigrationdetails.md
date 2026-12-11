---
title: "chatToChannelMigrationDetails resource type"
description: "Represents details about the migration of a chat to a channel, including the destination, migration time, and initiator."
author: "mehakagarwal"
ms.date: 11/09/2026
ms.localizationpriority: medium
ms.subservice: "teams"
doc_type: resourcePageType
toc.title: "Chat-to-channel migration details"
---

# chatToChannelMigrationDetails resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents details about the migration of a chat to a channel, including the destination, migration time, and initiator. This type is returned in the **channelMigrationDetails** property of the source [chat](../resources/chat.md) after the migration.

Use the **targetChannel** property to identify the destination channel and the team that contains it, **migratedAtDateTime** to determine when the migration occurred, and **initiator** to identify the user who initiated it. These details are read-only.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|initiator|[identitySet](../resources/identityset.md)|Identity of the user who initiated the migration. Read-only.|
|migratedAtDateTime|DateTimeOffset|Date and time when the chat was migrated, in UTC. The timestamp uses ISO 8601 format. Read-only.|
|targetChannel|[channelIdentity](../resources/channelidentity.md)|Identity of the channel that the chat was migrated to, and the team that contains it. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.chatToChannelMigrationDetails"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.chatToChannelMigrationDetails",
  "targetChannel": {
    "@odata.type": "microsoft.graph.channelIdentity"
  },
  "migratedAtDateTime": "String (timestamp)",
  "initiator": {
    "@odata.type": "microsoft.graph.identitySet"
  }
}
```
