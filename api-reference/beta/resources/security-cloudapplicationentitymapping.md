---
title: "cloudApplicationEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a cloud application entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# cloudApplicationEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a cloud application entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate at least one of **appIdColumn**, **nameColumn**, or **saasIdColumn**. Other properties are optional. Multiple column mappings on the same object describe the same cloud application.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|appIdColumn|String|Name of the detection query column that maps to the application ID of the alert entity.|
|instanceNameColumn|String|Name of the detection query column that maps to the cloud application instance name of the alert entity.|
|nameColumn|String|Name of the detection query column that maps to the name of the alert entity.|
|saasIdColumn|String|Name of the detection query column that maps to the SaaS application identifier of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.cloudApplicationEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.cloudApplicationEntityMapping",
  "appIdColumn": "String",
  "instanceNameColumn": "String",
  "nameColumn": "String",
  "saasIdColumn": "String"
}
```
