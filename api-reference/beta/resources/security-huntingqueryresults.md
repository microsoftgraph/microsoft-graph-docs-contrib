---
title: "huntingQueryResults resource type"
description: "The results of the hunting query API"
author: "BenAlfasi"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 07/22/2024
---

# huntingQueryResults resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

The results of running an advanced hunting query, returned by either the [runHuntingQuery](../api/security-security-runhuntingquery.md) action or the [getRunHuntingQuery](../api/security-security-getrunhuntingquery.md) function.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|results|[microsoft.graph.security.huntingRowResult](../resources/security-huntingrowresult.md) collection|The rows returned by the query.|
|schema|[microsoft.graph.security.singlePropertySchema](../resources/security-singlepropertyschema.md) collection|The name and data type of each result column.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type. Use the `schema` collection to interpret the columns in each row of `results`.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.huntingQueryResults"
}
-->
``` json
{
    "schema": [{"@odata.type": "microsoft.graph.security.singlePropertySchema"}],
    "results": [{"@odata.type": "microsoft.graph.security.huntingRowResult"}]
}
```
