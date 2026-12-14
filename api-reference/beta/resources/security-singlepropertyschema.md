---
title: "singlePropertySchema resource type"
description: "The schema of one property from the results of hunting query API"
author: "BenAlfasi"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 07/22/2024
---

# singlePropertySchema resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Describes one column in the [huntingQueryResults](../resources/security-huntingqueryresults.md) schema, including the column name and data type.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|name|String|The column name that appears as a property in a [result row](../resources/security-huntingrowresult.md).|
|type|String|The data type of the result column.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.singlePropertySchema"
}
-->
``` json
{
    "name": "Timestamp",
    "type": "DateTime"
}
```
