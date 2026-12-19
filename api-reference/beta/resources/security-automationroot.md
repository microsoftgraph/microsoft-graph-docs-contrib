---
title: "automationRoot resource type"
description: "Provides access to security automation rules for a tenant."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# automationRoot resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides access to a tenant's security automation resources at `/security/automation`.

## Methods
|Method|Return type|Description|
|:---|:---|:---|
|[List security automation rules](../api/security-automationroot-list-rules.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md) collection|Get the security automation rules defined for the tenant.|
|[Create rule](../api/security-automationroot-post-rules.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md)|Create a security automation rule.|

## Properties
None.

## Relationships
|Relationship|Type|Description|
|:---|:---|:---|
|rules|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md) collection|The security automation rules defined for the tenant. Supports `$filter`, `$orderby`, `$count`, `$skip`, `$select`, and `$top`. Doesn't support `$expand`. See [List security automation rules](../api/security-automationroot-list-rules.md) for limits.|

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automationRoot",
  "openType": false
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automationRoot"
}
```
