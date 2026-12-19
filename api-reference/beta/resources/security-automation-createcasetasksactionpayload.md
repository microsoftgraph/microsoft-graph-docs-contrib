---
title: "createCaseTasksActionPayload resource type"
description: "Defines the tasks to create for a security automation case action."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# createCaseTasksActionPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this payload to add investigation tasks to the case that triggered the rule.

Set the [rule action's](../resources/security-automation-ruleaction.md) **actionType** to `createCaseTasks` and use this type in **actionRequestPayload**. To add **Review related alerts** and **Record initial findings**, include both in the same **tasks** collection. See [Add two investigation tasks when an incident case opens](../resources/security-automation-rules-overview.md#add-two-investigation-tasks-when-an-incident-case-opens).

Inherits from [microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|tasks|[microsoft.graph.security.automation.caseTask](../resources/security-automation-casetask.md) collection|The non-null tasks to create on the case. Provide between 1 and 10 tasks.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.createCaseTasksActionPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.createCaseTasksActionPayload",
  "tasks": [
    {
      "@odata.type": "microsoft.graph.security.automation.caseTask"
    }
  ]
}
```
