---
title: "propertyDynamicCondition resource type"
description: "Compares the current value of a configured case custom field with specified values."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyDynamicCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check the current value of a configured custom field. In the **conditions** property of a [rule](../resources/security-automation-rule.md), select one case type and use **propertyPath** to identify the field. To check whether the value changed instead, use [propertyDynamicChangedCondition](../resources/security-automation-propertydynamicchangedcondition.md).


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|operator|microsoft.graph.security.automation.conditionOperator|The comparison operator for the configured field type. Defaults to `is` when omitted during create. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|propertyPath|String|The path in `<fieldId>.value` format. Get the field ID for the selected case type by using [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md).|
|propertyValues|String collection|The nonblank literal values to compare with the resolved property. For an options field, use the values configured for that field. At least one value is required. `isBefore` and `isAfter` require exactly one parseable timestamp.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyDynamicCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyDynamicCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ],
  "propertyPath": "String"
}
```
