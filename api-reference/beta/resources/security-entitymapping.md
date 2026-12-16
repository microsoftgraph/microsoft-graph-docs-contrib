---
title: "entityMapping resource type"
description: "Abstract base type for entity mappings that translate detection query columns into alert entities."
author: "mmekler"
ms.date: 06/17/2026
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
---

# entityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

This type is abstract and can't be instantiated directly. It's the base type for the following entity mapping types:

- [accountEntityMapping](../resources/security-accountentitymapping.md)
- [aiAgentEntityMapping](../resources/security-aiagententitymapping.md)
- [amazonResourceEntityMapping](../resources/security-amazonresourceentitymapping.md)
- [azureResourceEntityMapping](../resources/security-azureresourceentitymapping.md)
- [cloudApplicationEntityMapping](../resources/security-cloudapplicationentitymapping.md)
- [dnsEntityMapping](../resources/security-dnsentitymapping.md)
- [fileEntityMapping](../resources/security-fileentitymapping.md)
- [googleCloudResourceEntityMapping](../resources/security-googlecloudresourceentitymapping.md)
- [hostEntityMapping](../resources/security-hostentitymapping.md)
- [ipEntityMapping](../resources/security-ipentitymapping.md)
- [mailboxEntityMapping](../resources/security-mailboxentitymapping.md)
- [mailClusterEntityMapping](../resources/security-mailclusterentitymapping.md)
- [mailMessageEntityMapping](../resources/security-mailmessageentitymapping.md)
- [oAuthApplicationEntityMapping](../resources/security-oauthapplicationentitymapping.md)
- [processEntityMapping](../resources/security-processentitymapping.md)
- [registryKeyEntityMapping](../resources/security-registrykeyentitymapping.md)
- [registryValueEntityMapping](../resources/security-registryvalueentitymapping.md)
- [securityGroupEntityMapping](../resources/security-securitygroupentitymapping.md)
- [teamsMessageEntityMapping](../resources/security-teamsmessageentitymapping.md)
- [urlEntityMapping](../resources/security-urlentitymapping.md)

Each mapping property contains the non-empty name of a column returned by the detection query, not a literal identifier value. For example, `"deviceIdColumn": "DeviceId"` maps the query's `DeviceId` column to a host's device identifier.

To map multiple identifiers to the same entity, set multiple properties on one mapping object rather than creating a separate object for each identifier. Each mapping must supply all the properties in at least one supported identifier group for its type. The groups are alternatives; properties within a group are required together. Other properties are optional enrichment and don't satisfy the identifier requirement on their own. See the derived type topics for the supported groups.

## Properties

None.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.entityMapping",
  "abstract": true
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.entityMapping"
}
```
