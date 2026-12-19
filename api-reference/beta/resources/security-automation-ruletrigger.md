---
title: "ruleTrigger resource type"
description: "Defines the resource and lifecycle event that cause a security automation rule to run."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# ruleTrigger resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Defines the resource and lifecycle event that cause a [rule](../resources/security-automation-rule.md) to run. This type is used by the **trigger** property of the rule.

Use `created` for alert rules. Use `created` or `updated` for case rules.

## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|expirationDateTime|DateTimeOffset|The optional date and time after which the rule no longer runs. When provided, the value must be later than the current UTC time.|
|isEnabled|Boolean|Indicates whether the rule is active.|
|triggersOn|microsoft.graph.security.automation.resourceType|The resource type that causes the rule to run and determines the supported event and scopes. The possible values are: `alert`, `case`, `unknownFutureValue` (don't send this value in requests).|
|triggersWhen|microsoft.graph.security.automation.triggerEventType|The lifecycle event that causes the rule to run. The possible values are: `created`, `updated`, `unknownFutureValue` (don't send this value in requests).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.ruleTrigger"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.ruleTrigger",
  "isEnabled": "Boolean",
  "expirationDateTime": "String (timestamp)",
  "triggersOn": "String",
  "triggersWhen": "String"
}
```
