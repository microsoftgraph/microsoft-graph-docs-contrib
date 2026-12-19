---
title: "propertyDynamicChangedCondition resource type"
description: "Checks changes to the value of a configured case field or service-level agreement policy status."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyDynamicChangedCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check whether a selected custom field or service-level agreement (SLA) policy status changed. A change to a different field doesn't match. In the **conditions** property of a [rule](../resources/security-automation-rule.md), use this type only with a case update trigger and one selected case type.


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|changeType|microsoft.graph.security.automation.propertyChangedConditionChangeType|The type of property change to evaluate. The possible values are: `changed`, `changedFrom`, `changedTo`, `unknownFutureValue` (don't send this value in requests).|
|operator|microsoft.graph.security.automation.conditionOperator|Use `is`. **changeType** specifies the change to check. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|propertyPath|String|The path that selects the value to check. Use `<fieldId>.value` for a custom field or `<policyId>.status` for an SLA policy configured for the selected case type. For custom field IDs, see [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md).|
|propertyValues|String collection|The case-insensitive exact values to compare when **changeType** is `changedFrom` or `changedTo`. Supply at least one nonblank value for those modes. The collection must be empty for `changed`.|

### SLA policy status values

For `caseSlaPolicyDictionary`, use `changedFrom` or `changedTo` and specify one or more of `Active`, `AtRisk`, `Breached`, `Paused`, `CompletedMet`, and `CompletedBreached` in **propertyValues**. For example, use `["Breached"]` with `changedTo` to match a transition to the breached status.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyDynamicChangedCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyDynamicChangedCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ],
  "changeType": "String",
  "propertyPath": "String"
}
```
