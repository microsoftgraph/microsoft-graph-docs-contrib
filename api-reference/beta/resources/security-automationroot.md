---
title: "automationRoot resource type"
description: "Provides access to security automation integrations, playbooks, and rules for a tenant."
author: "idansabov"
ms.date: 12/29/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# automationRoot resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides access to a tenant's [security automation](../resources/security-automation-overview.md) integrations, playbooks, and rules. Use `/security/automation` as the starting path for these collections.

## Methods

None.

To list or create resources, use the corresponding collection under [Relationships](#relationships).

## Properties
None.

## Relationships
|Relationship|Type|Description|
|:---|:---|:---|
|integrations|[microsoft.graph.security.automation.integration](../resources/security-automation-integration.md) collection|Connections to external services. [List integrations](../api/security-automationroot-list-integrations.md) or [create an integration](../api/security-automationroot-post-integrations.md).|
|playbooks|[microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md) collection|Generated playbooks that run investigation scripts against alerts or cases. [List playbooks](../api/security-automationroot-list-playbooks.md) or [create a playbook](../api/security-automationroot-post-playbooks.md).|
|rules|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md) collection|Rules that automate responses to alerts and cases. [List rules](../api/security-automationroot-list-rules.md) or [create a rule](../api/security-automationroot-post-rules.md). The list operation supports `$filter`, `$orderby`, `$count`, `$skip`, `$select`, and `$top`, but not `$expand`.|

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
