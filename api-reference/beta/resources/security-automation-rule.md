---
title: "rule resource type"
description: "Represents a security automation rule that runs one configured action when an event matches."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# rule resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a security automation rule that runs one configured action when an event matches. See the [security automation rules overview](../resources/security-automation-rules-overview.md) for worked alert and case rules.


Inherits from [microsoft.graph.entity](../resources/entity.md).


## Methods
|Method|Return type|Description|
|:---|:---|:---|
|[List security automation rules](../api/security-automationroot-list-rules.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md) collection|Get the security automation rules defined for the tenant.|
|[Create rule](../api/security-automationroot-post-rules.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md)|Create a security automation rule.|
|[Get rule](../api/security-automation-rule-get.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md)|Get a security automation rule.|
|[Upsert rule](../api/security-automation-rule-update.md)|[microsoft.graph.security.automation.rule](../resources/security-automation-rule.md)|Create or update a security automation rule.|
|[Delete rule](../api/security-automation-rule-delete.md)|None|Delete a security automation rule.|

## Properties
|Property|Type|Description|
|:---|:---|:---|
|action|[microsoft.graph.security.automation.ruleAction](../resources/security-automation-ruleaction.md)|The single configured action. Supports `$filter` (operators depend on the nested property type) and `$orderby` on nested scalar paths. Use a fully qualified type cast to filter derived payload properties.|
|conditions|[microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md)|The condition tree evaluated before the action runs. A case rule must select the case type. An alert rule can omit conditions. The maximum depth is 3 and the maximum total node count is 50. Supports `$filter` (`eq` and `ne` for null checks); use a fully qualified type cast to filter derived condition properties. Supports `$orderby` on nested scalar paths.|
|createdBy|[microsoft.graph.security.automation.clientInfo](../resources/security-automation-clientinfo.md)|The identity that created the rule. Supports `$filter` (operators depend on the nested property type) and `$orderby` on nested scalar paths. Read-only.|
|createdDateTime|DateTimeOffset|The date and time when the rule was created, in UTC. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`) and `$orderby`. Read-only.|
|displayName|String|The nonempty display name of the rule. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`, `contains`, `startswith`, `endswith`) and `$orderby`.|
|eTag|String|Service-owned version tag for optimistic concurrency. To make a conditional write, send the HTTP `ETag` value returned by Graph unchanged in `If-Match`, not the JSON `eTag` value. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`, `contains`, `startswith`, `endswith`) and `$orderby`. Read-only.|
|id|String|The unique identifier for the rule. `POST` generates a 32-character globally unique identifier (GUID). Creating by `PATCH` requires a caller-chosen GUID in 32-character or hyphenated format. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`, `contains`, `startswith`, `endswith`) and `$orderby`. Inherited from [entity](../resources/entity.md).|
|lastModifiedBy|[microsoft.graph.security.automation.clientInfo](../resources/security-automation-clientinfo.md)|The identity that last modified the rule. Supports `$filter` (operators depend on the nested property type) and `$orderby` on nested scalar paths. Read-only.|
|lastModifiedDateTime|DateTimeOffset|The date and time when the rule was last modified, in UTC. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`) and `$orderby`. Read-only.|
|scopes|String collection|The resource scope identifiers to which the rule applies. For an alert trigger, provide unique workspace GUIDs, or an empty collection for tenant-wide scope when the caller has tenant-wide authorization. For a case trigger, provide an empty collection. Supports `$filter` (`any`, `all`).|
|tenantId|String|The identifier of the tenant that owns the rule. Supports `$filter` (`eq`, `ne`, `lt`, `le`, `gt`, `ge`, `contains`, `startswith`, `endswith`) and `$orderby`. Read-only.|
|trigger|[microsoft.graph.security.automation.ruleTrigger](../resources/security-automation-ruletrigger.md)|The resource and event that cause the rule to run. Supports `$filter` and `$orderby` on nested scalar paths such as `trigger/isEnabled`, which supports `eq` and `ne` filters.|

Use the [query parameters for listing security automation rules](../api/security-automationroot-list-rules.md#optional-query-parameters) for operator rules, sort limits, and nested paths. You can't sort by a collection or an entire complex value.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "keyProperty": "id",
  "@odata.type": "microsoft.graph.security.automation.rule",
  "baseType": "microsoft.graph.entity",
  "openType": false
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.rule",
  "id": "String (identifier)",
  "tenantId": "String",
  "displayName": "String",
  "trigger": {
    "@odata.type": "microsoft.graph.security.automation.ruleTrigger"
  },
  "conditions": {
    "@odata.type": "microsoft.graph.security.automation.ruleCondition"
  },
  "action": {
    "@odata.type": "microsoft.graph.security.automation.ruleAction"
  },
  "createdDateTime": "String (timestamp)",
  "createdBy": {
    "@odata.type": "microsoft.graph.security.automation.clientInfo"
  },
  "lastModifiedDateTime": "String (timestamp)",
  "lastModifiedBy": {
    "@odata.type": "microsoft.graph.security.automation.clientInfo"
  },
  "eTag": "String",
  "scopes": [
    "String"
  ]
}
```
