---
title: "huntingRowResult resource type"
description: "One row results of hunting query API"
author: "BenAlfasi"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 07/22/2024
---

# huntingRowResult resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents one row in the [results](../resources/security-huntingqueryresults.md) returned by the [runHuntingQuery](../api/security-security-runhuntingquery.md) action or the [getRunHuntingQuery](../api/security-security-getrunhuntingquery.md) function.

This resource is an open type. Each property contains the value of a column returned by the [KQL query](/azure/data-explorer/kql-quick-reference).

## Properties
None.

## Relationships
None.

## JSON representation
The following JSON representation shows the open type. The properties in an actual response correspond to column names in the [result schema](../resources/security-huntingqueryresults.md).
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.huntingRowResult",
  "openType": true
}
-->
``` json
{
}
```
