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

Represents a row of the [results](../resources/security-huntingqueryresults.md) from running an [advanced hunting query](../api/security-security-runhuntingquery.md).

This resource is an open type that allows other properties to be passed in.

The content of the results is depended on the submitted KQL query, see [KQL quick reference](/azure/data-explorer/kql-quick-reference).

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
