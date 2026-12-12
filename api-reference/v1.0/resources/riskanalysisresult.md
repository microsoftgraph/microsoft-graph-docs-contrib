---
title: "riskAnalysisResult resource type"
description: "Represents a provider's separation-of-duties analysis result and its associated violations."
author: "v-kumapanka-microsoft"
ms.date: 11/20/2026
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: resourcePageType
---

# riskAnalysisResult resource type

Namespace: microsoft.graph

Represents a provider's separation-of-duties (SoD) analysis result in the **riskAnalysisResults** property of a [resourceRoleRiskAnalysisResult](../resources/resourceroleriskanalysisresult.md).

This complex type contains read-only, service-generated values returned as part of an [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md). It has no independent identifier, endpoint, or mutation operations. Missing, empty, reduced, or withheld results don't establish that access is free of SoD conflicts.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|externalReferenceUrl|String|The URL of the originating system's analysis report, if available. The originating system independently controls access to the report. Read-only. Nullable.|
|violations|[riskAnalysisViolation](../resources/riskanalysisviolation.md) collection|The stored findings for this analysis result. Read-only. Non-nullable. The returned collection might not represent all conflicts; don't use its size as a complete conflict count.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.riskAnalysisResult"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.riskAnalysisResult",
  "externalReferenceUrl": "String",
  "violations": [
    {
      "@odata.type": "microsoft.graph.riskAnalysisViolation"
    }
  ]
}
```
