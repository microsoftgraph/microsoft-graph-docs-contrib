---
title: "ruleCondition resource type (security automation)"
description: "Provides the abstract base type for conditions evaluated by a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# ruleCondition resource type (security automation)

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides the abstract base type for the condition tree in the **conditions** property of a [rule](../resources/security-automation-rule.md). This type can't be instantiated directly. Use the `@odata.type` property to specify one of the following concrete types:

- [groupCondition](../resources/security-automation-groupcondition.md)
- [propertyArrayChangedCondition](../resources/security-automation-propertyarraychangedcondition.md)
- [propertyArrayCondition](../resources/security-automation-propertyarraycondition.md)
- [propertyChangedCondition](../resources/security-automation-propertychangedcondition.md)
- [propertyCondition](../resources/security-automation-propertycondition.md)
- [propertyDynamicChangedCondition](../resources/security-automation-propertydynamicchangedcondition.md)
- [propertyDynamicCondition](../resources/security-automation-propertydynamiccondition.md)

The condition tree can contain at most 50 nodes with a maximum depth of 3.

For case rules, include one case-type check, even if you don't need other filters. See [Supported properties and operators for security automation rule conditions](../resources/security-automation-rule-condition-reference.md).

## Methods
None.

## Properties
None.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.ruleCondition"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.ruleCondition"
}
```
