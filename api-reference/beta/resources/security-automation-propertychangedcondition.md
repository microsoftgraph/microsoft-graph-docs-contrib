---
title: "propertyChangedCondition resource type"
description: "Evaluates whether a supported rule property changed."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyChangedCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check whether a case field changed, rather than whether it currently has a particular value. In the **conditions** property of a [rule](../resources/security-automation-rule.md), use this type only with a case update trigger.


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|changeType|microsoft.graph.security.automation.propertyChangedConditionChangeType|The type of property change to evaluate. The possible values are: `changed`, `changedFrom`, `changedTo`, `unknownFutureValue` (don't send this value in requests).|
|operator|microsoft.graph.security.automation.conditionOperator|Use `is`. **changeType** specifies the change to check. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|propertyValues|String collection|The case-insensitive exact values to compare when **changeType** is `changedFrom` or `changedTo`. Supply at least one nonblank value for those modes. The collection must be empty for `changed`.|

For `changedFrom` and `changedTo`, see [Values by property](../resources/security-automation-propertycondition.md#values-by-property). For `casePriority` on a `Default` case, use priority names, not numeric strings. For example, to match a change to high priority, set **changeType** to `changedTo` and **propertyValues** to `["high"]`.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyChangedCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyChangedCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ],
  "changeType": "String"
}
```
