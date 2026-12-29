---
title: "playbookExecutionError resource type"
description: "Represents failure details returned in the **error** property of a failed [playbookExecution](../resources/security-automation-playbookexecution.md)."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# playbookExecutionError resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents failure details returned in the **error** property of a failed [playbookExecution](../resources/security-automation-playbookexecution.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|code|String|A stable error code for programmatic handling. Read-only.|
|message|String|A human-readable description of the execution failure. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.playbookExecutionError"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.playbookExecutionError",
  "code": "String",
  "message": "String"
}
```
