---
title: "registryKeyEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a registry key entity that is attached to the resulting alert."
author: "rubaasbihat-oss"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 12/03/2026
---

# registryKeyEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a registry key entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Configure this type in the **registryKeys** collection of an [entityMappingConfiguration](../resources/security-entitymappingconfiguration.md). Each property contains a query result column name, not a literal entity value. Populate at least one of **hiveColumn** or **keyColumn**. Either property alone identifies the entity; both can be supplied on the same mapping.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|hiveColumn|String|Name of the detection query column that maps to the registry hive.|
|keyColumn|String|Name of the detection query column that maps to the registry key path.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.registryKeyEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.registryKeyEntityMapping",
  "hiveColumn": "String",
  "keyColumn": "String"
}
```
