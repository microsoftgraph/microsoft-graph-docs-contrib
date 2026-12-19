---
title: "caseTask resource type"
description: "Defines a task to create on a case."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# caseTask resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Defines a task in the **tasks** property of a [createCaseTasksActionPayload](../resources/security-automation-createcasetasksactionpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|assignedTo|String|The user to assign the task to. The maximum length is 150 characters.|
|closingNotes|String|The notes to record when completing the task. The maximum length is 5,000 characters.|
|description|String|The description of the task. The maximum length is 5,000 characters.|
|displayName|String|The nonblank display name of the task. The maximum length is 150 characters.|
|dueDateTime|DateTimeOffset|The due date and time of the task, in UTC.|
|priority|microsoft.graph.security.automation.caseTaskPriority|The priority of the task. The possible values are: `low`, `medium`, `high`, `unknownFutureValue` (don't send this value in requests).|
|status|microsoft.graph.security.automation.caseTaskStatus|The status of the task. The possible values are: `new`, `inProgress`, `failed`, `partiallyCompleted`, `skipped`, `completed`, `unknownFutureValue` (don't send this value in requests).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.caseTask"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.caseTask",
  "displayName": "String",
  "description": "String",
  "assignedTo": "String",
  "priority": "String",
  "status": "String",
  "dueDateTime": "String (timestamp)",
  "closingNotes": "String"
}
```
