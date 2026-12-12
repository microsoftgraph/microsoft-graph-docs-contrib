---
title: "riskAnalysisViolation resource type"
description: "Represents a provider-reported separation-of-duties finding."
author: "v-kumapanka-microsoft"
ms.date: 11/20/2026
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: resourcePageType
---

# riskAnalysisViolation resource type

Namespace: microsoft.graph

Represents a provider-reported separation-of-duties (SoD) finding in the **violations** property of a [riskAnalysisResult](../resources/riskanalysisresult.md).

This complex type contains read-only, service-generated values returned as part of an [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md). It has no independent identifier, endpoint, or mutation operations.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|description|String|The human-readable description of the finding. Read-only. Nullable.|
|level|String|The provider-defined level of the finding, for example, `Medium` or `High`. This string isn't an enumeration or a normalized severity scale. Read-only. Nullable.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.riskAnalysisViolation"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.riskAnalysisViolation",
  "description": "String",
  "level": "String"
}
```
