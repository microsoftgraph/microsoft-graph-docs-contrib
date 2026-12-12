---
title: "chatMigrationSource resource type"
description: "Represents a chat that is the source of a migration."
author: "mehakagarwal"
ms.date: 11/09/2026
ms.localizationpriority: medium
ms.subservice: "teams"
doc_type: resourcePageType
---

# chatMigrationSource resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a [chat](../resources/chat.md) that is the source of a migration.

Inherits from [migrationSource](../resources/migrationsource.md).

## Properties

|Property|Type|Description|
|:---|:---|:---|
|chatId|String|ID of the source chat. Read-only.|
|tenantId|String|ID of the tenant that contains the source chat. Inherited from [migrationSource](../resources/migrationsource.md). Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.chatMigrationSource"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.chatMigrationSource",
  "tenantId": "String",
  "chatId": "String"
}
```
