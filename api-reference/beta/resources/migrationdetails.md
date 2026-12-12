---
title: "migrationDetails resource type"
description: "Represents details of a migration that a chat message took part in."
author: "mehakagarwal"
ms.date: 11/09/2026
ms.localizationpriority: medium
ms.subservice: "teams"
doc_type: resourcePageType
---

# migrationDetails resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents details of a migration that a [chatMessage](../resources/chatmessage.md) took part in. For example, when a chat is converted to a channel, each message copied into the channel identifies the source chat in **migrationSource**.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|migratedAtDateTime|DateTimeOffset|Date and time of the migration, in UTC. The timestamp uses ISO 8601 format. Read-only.|
|migrationReason|chatMessageMigrationReason|The reason for the migration. The possible values are: `chatToChannelConversion`, `import`, `moveToChannel`, `unknownFutureValue`. Read-only.|
|migrationSource|[migrationSource](../resources/migrationsource.md)|The source of the migration. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.migrationDetails"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.migrationDetails",
  "migrationReason": "String",
  "migrationSource": {
    "@odata.type": "microsoft.graph.migrationSource"
  },
  "migratedAtDateTime": "String (timestamp)"
}
```
