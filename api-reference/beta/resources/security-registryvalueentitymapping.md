---
title: "registryValueEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a registry value entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# registryValueEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a registry value entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate **keyColumn** or **valueNameColumn**. Other properties are optional. Multiple column mappings on the same object describe the same registry value.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|keyColumn|String|Name of the detection query column that maps to the registry key of the alert entity.|
|valueColumn|String|Name of the detection query column that maps to the registry value data of the alert entity.|
|valueNameColumn|String|Name of the detection query column that maps to the value name of the alert entity.|
|valueTypeColumn|String|Name of the detection query column that maps to the registry value type of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.registryValueEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.registryValueEntityMapping",
  "keyColumn": "String",
  "valueColumn": "String",
  "valueNameColumn": "String",
  "valueTypeColumn": "String"
}
```
