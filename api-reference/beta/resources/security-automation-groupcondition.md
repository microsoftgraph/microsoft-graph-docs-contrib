---
title: "groupCondition resource type"
description: "Represents nested rule conditions combined by a Boolean operator."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# groupCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents nested [ruleCondition](../resources/security-automation-rulecondition.md) objects combined by a Boolean operator. This type can be used in the **conditions** property of a [rule](../resources/security-automation-rule.md) or in the **innerConditions** property of another groupCondition.


Inherits from [microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|innerConditions|[microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md) collection|The nested conditions combined by the group operator. At least one condition is required.|
|operator|microsoft.graph.security.automation.booleanConditionOperator|The Boolean operator for the group. Defaults to `and` when omitted during create. The possible values are: `and`, `or`, `unknownFutureValue` (don't send this value in requests).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.groupCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.groupCondition",
  "operator": "String",
  "innerConditions": [
    {
      "@odata.type": "microsoft.graph.security.automation.groupCondition"
    }
  ]
}
```
