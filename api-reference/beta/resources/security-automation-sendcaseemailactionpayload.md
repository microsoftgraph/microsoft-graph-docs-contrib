---
title: "sendCaseEmailActionPayload resource type"
description: "Defines email recipients for a security automation case action."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# sendCaseEmailActionPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this payload to notify the response team about the case that triggered the rule.

Set the [rule action's](../resources/security-automation-ruleaction.md) **actionType** to `sendCaseEmail` and use this type in **actionRequestPayload**. List the addresses to notify in **recipients**; the action doesn't change the case.

Inherits from [microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|recipients|String collection|The valid, nonblank email addresses to notify about the case. Provide between 1 and 50 recipients.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.sendCaseEmailActionPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.sendCaseEmailActionPayload",
  "recipients": [
    "String"
  ]
}
```
