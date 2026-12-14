---
title: "resourceRoleRiskAnalysisResult resource type"
description: "Represents separation-of-duties risk analysis results grouped by resource role for an access package assignment request."
author: "v-kumapanka-microsoft"
ms.date: 11/20/2026
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: resourcePageType
---

# resourceRoleRiskAnalysisResult resource type

Namespace: microsoft.graph

Represents separation-of-duties (SoD) risk analysis results for a resource role in the **resourceRoleRiskAnalysisResults** property of an [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md).

This complex type contains read-only, service-generated values. It has no independent identifier or endpoint and can't be created, updated, or deleted separately from the request. Result visibility depends on the caller and the read path used to retrieve the request.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|riskAnalysisResults|[riskAnalysisResult](../resources/riskanalysisresult.md) collection|The stored analysis results for the resource role. Read-only. Non-nullable. An empty collection doesn't establish that access is free of SoD conflicts.|

## Relationships

|Relationship|Type|Description|
|:---|:---|:---|
|resourceRole|[accessPackageResourceRole](../resources/accesspackageresourcerole.md)|The existing resource role associated with the analysis results. Read-only. Nullable.|

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.resourceRoleRiskAnalysisResult"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.resourceRoleRiskAnalysisResult",
  "riskAnalysisResults": [
    {
      "@odata.type": "microsoft.graph.riskAnalysisResult"
    }
  ]
}
```
