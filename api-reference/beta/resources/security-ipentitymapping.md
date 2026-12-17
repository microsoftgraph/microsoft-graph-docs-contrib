---
title: "ipEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to an IP entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# ipEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to an IP entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate **addressColumn**. The **scopeColumn** property is optional; the address alone identifies the IP entity.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|addressColumn|String|Name of the detection query column that maps to the IP address of the alert entity.|
|scopeColumn|String|Name of the detection query column that maps to the scope of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.ipEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.ipEntityMapping",
  "addressColumn": "String",
  "scopeColumn": "String"
}
```
