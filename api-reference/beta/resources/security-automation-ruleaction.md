---
title: "ruleAction resource type"
description: "Defines the action that a security automation rule runs."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# ruleAction resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use the **action** property of a [rule](../resources/security-automation-rule.md) to configure what the rule does when conditions match. Each rule configures one action type. That action can update multiple fields or add multiple tasks.

## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|actionProviderType|microsoft.graph.security.automation.actionProviderType|The provider that supplies the action. The possible values are: `microsoft`, `unknownFutureValue` (don't send this value in requests).|
|actionRequestPayload|[microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md)|The action-specific payload. The concrete `@odata.type` must correspond to the value of **actionType**.|
|actionType|microsoft.graph.security.automation.actionType|The action to run. The possible values are: `unknown`, `runPlaybook`, `updateAlert`, `sendCaseEmail`, `updateCase`, `createCaseTasks`, `unknownFutureValue` (don't send this value in requests).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.ruleAction"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.ruleAction",
  "actionProviderType": "String",
  "actionType": "String",
  "actionRequestPayload": {
    "@odata.type": "microsoft.graph.security.automation.actionRequestPayload"
  }
}
```
