---
title: "propertyConditionBase resource type"
description: "Provides the abstract base type for conditions that compare a supported property."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyConditionBase resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides the abstract base type for conditions that compare a supported property. This type can be used in the **conditions** property of a [rule](../resources/security-automation-rule.md), but it cannot be instantiated directly. Use a concrete derived condition type and specify it with `@odata.type`.


Inherits from [microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|operator|microsoft.graph.security.automation.conditionOperator|The operator for the selected condition and property. Defaults to `is` when omitted during create.|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyConditionBase"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyConditionBase",
  "operator": "String",
  "property": "String"
}
```
