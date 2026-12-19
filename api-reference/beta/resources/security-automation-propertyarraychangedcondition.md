---
title: "propertyArrayChangedCondition resource type"
description: "Evaluates changes to an array-valued rule property."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyArrayChangedCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check whether any tag was added to an incident case. Comparisons are case-insensitive; reordering or removal alone doesn't match. This type doesn't check for a particular tag. Use it in the **conditions** property of a [rule](../resources/security-automation-rule.md) with a case update trigger.


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|changeType|microsoft.graph.security.automation.propertyArrayChangedChangeType|The type of array change to evaluate. The possible values are: `added`, `unknownFutureValue` (don't send this value in requests).|
|operator|microsoft.graph.security.automation.conditionOperator|Use `is`. **changeType** specifies the change to check. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyArrayChangedCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyArrayChangedCondition",
  "operator": "String",
  "property": "String",
  "changeType": "String"
}
```
