---
title: "propertyCondition resource type"
description: "Compares a supported rule property with one or more literal values."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check the current value of a field, such as whether an alert has high severity. Use this type in the **conditions** property of a [rule](../resources/security-automation-rule.md).


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|operator|microsoft.graph.security.automation.conditionOperator|The comparison operator for the selected property. Defaults to `is` when omitted during create. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|propertyValues|String collection|The nonblank literal values to compare with the selected property. At least one value is required. `isBefore` and `isAfter` require exactly one parseable timestamp. For specific inputs, see [Values by property](#values-by-property).|

### Values by property

The strings to send in **propertyValues** depend on **property**. For example, set **property** to `alertSeverity`, **operator** to `is`, and **propertyValues** to `["high"]` to match high-severity alerts.

|Property|Values to send|
|:---|:---|
|alertSeverity|`informational`, `low`, `medium`, `high`. The comparison is case-insensitive.|
|alertStatus|`New`, `InProgress`, `Resolved`, `Dismissed`. These are condition values, not the values for the [updateAlert action](../resources/security-automation-updatealertactionpayload.md).|
|caseIncidentSeverity|`Informational`, `Low`, `Medium`, `High`. Applies to Incident cases.|
|casePriority|`veryLow`, `low`, `medium`, `high`, `critical`. Applies to `Default` cases.|
|caseStatus|The ID of a status configured for the selected case type, not its display name. To find the ID, use [List case statuses](../api/security-casemanagement-casetypeconfiguration-list-statuses.md).|
|caseType|`Default` for generic cases or `Incident` for incident cases. To match both, send each value once and use only properties and actions supported by both case types.|

For `alertProductName`, send the product name as a string, for example `Microsoft Defender for Endpoint`.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ]
}
```
