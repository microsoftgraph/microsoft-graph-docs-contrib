---
title: "migrationSource resource type"
description: "An abstract type that represents the source of a migration."
author: "mehakagarwal"
ms.date: 11/09/2026
ms.localizationpriority: medium
ms.subservice: "teams"
doc_type: resourcePageType
---

# migrationSource resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

An abstract type that represents the source of a migration.

Base type of [chatMigrationSource](../resources/chatmigrationsource.md).

## Properties

|Property|Type|Description|
|:---|:---|:---|
|tenantId|String|ID of the tenant that contains the source. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.migrationSource"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.migrationSource",
  "tenantId": "String"
}
```
