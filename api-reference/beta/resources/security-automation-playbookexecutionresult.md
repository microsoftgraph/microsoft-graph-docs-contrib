---
title: "playbookExecutionResult resource type"
description: "Represent execution metadata, excluding script output, returned in the result property of a playbookExecution."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# playbookExecutionResult resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents the execution metadata returned in the **result** property of a [playbookExecution](../resources/security-automation-playbookexecution.md). It doesn't contain the script output.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|executionId|String|The identifier of the underlying execution, when available. Read-only.|
|playbookName|String|The name of the playbook that ran, when available. Read-only.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.playbookExecutionResult"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.playbookExecutionResult",
  "executionId": "String",
  "playbookName": "String"
}
```
