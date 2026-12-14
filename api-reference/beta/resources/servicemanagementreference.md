---
title: "serviceManagementReference resource type"
description: "Represents a reference to a Service Tree object associated with an access package catalog."
author: "simoolchandaney"
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: resourcePageType
ms.date: 12/14/2026
---

# serviceManagementReference resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a reference to a Service Tree object associated with an [accessPackageCatalog](../resources/accesspackagecatalog.md). Used by the **serviceManagementReference** property of the catalog.

## Properties

| Property | Type | Description |
|:---------|:-----|:------------|
| id | String | The identifier of the Service Tree object. |
| type | String | The type of the Service Tree object, such as `service` or `teamGroup`. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.serviceManagementReference"
} -->

```json
{
  "@odata.type": "#microsoft.graph.serviceManagementReference",
  "id": "String",
  "type": "String"
}
```
