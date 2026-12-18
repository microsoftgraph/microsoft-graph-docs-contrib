---
title: "googleCloudResourceEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a Google Cloud resource entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# googleCloudResourceEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a Google Cloud resource entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate **fullResourceNameColumn** or **resourceNameColumn**. Other properties are optional. Multiple column mappings on the same object describe the same Google Cloud resource.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|fullResourceNameColumn|String|Name of the detection query column that maps to the full resource name of the alert entity.|
|locationColumn|String|Name of the detection query column that maps to the location of the alert entity.|
|locationTypeColumn|String|Name of the detection query column that maps to the location type of the alert entity.|
|projectIdColumn|String|Name of the detection query column that maps to the Google Cloud project ID of the alert entity.|
|projectNumberColumn|String|Name of the detection query column that maps to the Google Cloud project number of the alert entity.|
|resourceNameColumn|String|Name of the detection query column that maps to the resource name of the alert entity.|
|resourceTypeColumn|String|Name of the detection query column that maps to the resource type of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.googleCloudResourceEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.googleCloudResourceEntityMapping",
  "fullResourceNameColumn": "String",
  "locationColumn": "String",
  "locationTypeColumn": "String",
  "projectIdColumn": "String",
  "projectNumberColumn": "String",
  "resourceNameColumn": "String",
  "resourceTypeColumn": "String"
}
```
