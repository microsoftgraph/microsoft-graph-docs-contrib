---
title: "aiAgentEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to an AI agent entity that is attached to the resulting alert."
author: "rubaasbihat-oss"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 12/03/2026
---

# aiAgentEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to an AI agent entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Configure this type in the **aiAgents** collection of an [entityMappingConfiguration](../resources/security-entitymappingconfiguration.md). Each property contains a query result column name, not a literal entity value. Populate **agentIdColumn** to identify the agent. All other properties are optional enrichment.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|agentIdColumn|String|Name of the detection query column that maps to the agent identifier.|
|agentIdTypeColumn|String|Name of the detection query column that maps to the agent identifier type.|
|agentNameColumn|String|Name of the detection query column that maps to the agent name.|
|hostingPlatformTypeColumn|String|Name of the detection query column that maps to the hosting platform type.|
|instructionsColumn|String|Name of the detection query column that maps to the agent instructions.|
|tenantIdColumn|String|Name of the detection query column that maps to the tenant identifier.|
|vendorColumn|String|Name of the detection query column that maps to the agent vendor.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.aiAgentEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.aiAgentEntityMapping",
  "agentIdColumn": "String",
  "agentIdTypeColumn": "String",
  "agentNameColumn": "String",
  "hostingPlatformTypeColumn": "String",
  "instructionsColumn": "String",
  "tenantIdColumn": "String",
  "vendorColumn": "String"
}
```
