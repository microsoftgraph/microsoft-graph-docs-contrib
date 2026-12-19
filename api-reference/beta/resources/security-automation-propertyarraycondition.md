---
title: "propertyArrayCondition resource type"
description: "Compares values in an array-valued rule property with literal values."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# propertyArrayCondition resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this condition to check whether a list contains a value, such as a tag on an incident case. Comparisons are case-insensitive and don't correlate fields within the same alert or evidence item. Use this type in the **conditions** property of a [rule](../resources/security-automation-rule.md).


Inherits from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|operator|microsoft.graph.security.automation.conditionOperator|The comparison operator. Use `isAnyOf` or `isNoneOf`. Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|property|microsoft.graph.security.automation.propertyConditionSupportedProperty|The property to evaluate. See the [supported properties and operators](../resources/security-automation-rule-condition-reference.md). Inherited from [microsoft.graph.security.automation.propertyConditionBase](../resources/security-automation-propertyconditionbase.md).|
|propertyValues|String collection|The nonblank literal values to compare with the property's values. At least one value is required. An empty or missing actual-value list doesn't match, including for negative comparisons.|

### Values by property

For `caseIncidentCategories`, known values include `Reconnaissance`, `ResourceDevelopment`, `InitialAccess`, `Execution`, `Persistence`, `PrivilegeEscalation`, `DefenseEvasion`, `CredentialAccess`, `Discovery`, `LateralMovement`, `Collection`, `CommandAndControl`, `Exfiltration`, `Impact`, `Exploit`, `Evasion`, `ImpairProcessControl`, `InhibitResponseFunction`, `SuspiciousActivity`, and the legacy value `PreAttack`.

For tags and evidence, use values from your incident data. For `caseAlertProductName`, use the product name, for example `Microsoft Defender for Endpoint`.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.propertyArrayCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.propertyArrayCondition",
  "operator": "String",
  "property": "String",
  "propertyValues": [
    "String"
  ]
}
```
