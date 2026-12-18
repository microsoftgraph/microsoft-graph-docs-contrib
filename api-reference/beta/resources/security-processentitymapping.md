---
title: "processEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a process entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# processEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a process entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate at least one of **commandLineColumn**, **idColumn**, **sha1Column**, or **sha256Column**. Other properties are optional. Multiple column mappings on the same object describe the same process.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|commandLineColumn|String|Name of the detection query column that maps to the command line of the alert entity.|
|createdDateTimeColumn|String|Name of the detection query column that maps to the creation time in UTC of the alert entity.|
|elevationTokenColumn|String|Name of the detection query column that maps to the elevation token of the alert entity.|
|idColumn|String|Name of the detection query column that maps to the process ID of the alert entity.|
|sha1Column|String|Name of the detection query column that maps to the SHA-1 hash of the alert entity.|
|sha256Column|String|Name of the detection query column that maps to the SHA-256 hash of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.processEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.processEntityMapping",
  "commandLineColumn": "String",
  "createdDateTimeColumn": "String",
  "elevationTokenColumn": "String",
  "idColumn": "String",
  "sha1Column": "String",
  "sha256Column": "String"
}
```
