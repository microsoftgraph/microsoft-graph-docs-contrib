---
title: "mailClusterEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a mail cluster entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# mailClusterEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a mail cluster entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate at least one of **countByDeliveryLocationColumn**, **countByDeliveryStatusColumn**, **countByProtectionStatusColumn**, **countByThreatTypeColumn**, **emailClusterIdColumn**, **mailCountColumn**, **networkMessageIdsColumn**, **queryColumn**, or **sourceColumn**. Other properties are optional. Multiple column mappings on the same object describe the same mail cluster.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|clusterGroupColumn|String|Name of the detection query column that maps to the cluster group of the alert entity.|
|clusterQueryEndTimeColumn|String|Name of the detection query column that maps to the cluster query end time of the alert entity.|
|clusterQueryStartTimeColumn|String|Name of the detection query column that maps to the cluster query start time of the alert entity.|
|clusterSourceIdentifierColumn|String|Name of the detection query column that maps to the cluster source identifier of the alert entity.|
|clusterSourceTypeColumn|String|Name of the detection query column that maps to the cluster source type of the alert entity.|
|countByDeliveryLocationColumn|String|Name of the detection query column that maps to the message counts by delivery location of the alert entity.|
|countByDeliveryStatusColumn|String|Name of the detection query column that maps to the message counts by delivery status of the alert entity.|
|countByProtectionStatusColumn|String|Name of the detection query column that maps to the message counts by protection status of the alert entity.|
|countByThreatTypeColumn|String|Name of the detection query column that maps to the message counts by threat type of the alert entity.|
|emailClusterIdColumn|String|Name of the detection query column that maps to the email cluster ID of the alert entity.|
|isVolumeAnomalyColumn|String|Name of the detection query column that maps to the volume anomaly indicator of the alert entity.|
|mailCountColumn|String|Name of the detection query column that maps to the mail count of the alert entity.|
|networkMessageIdsColumn|String|Name of the detection query column that maps to the network message IDs of the alert entity.|
|queryColumn|String|Name of the detection query column that maps to the query of the alert entity.|
|queryTimeColumn|String|Name of the detection query column that maps to the query time of the alert entity.|
|sourceColumn|String|Name of the detection query column that maps to the source of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.mailClusterEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.mailClusterEntityMapping",
  "clusterGroupColumn": "String",
  "clusterQueryEndTimeColumn": "String",
  "clusterQueryStartTimeColumn": "String",
  "clusterSourceIdentifierColumn": "String",
  "clusterSourceTypeColumn": "String",
  "countByDeliveryLocationColumn": "String",
  "countByDeliveryStatusColumn": "String",
  "countByProtectionStatusColumn": "String",
  "countByThreatTypeColumn": "String",
  "emailClusterIdColumn": "String",
  "isVolumeAnomalyColumn": "String",
  "mailCountColumn": "String",
  "networkMessageIdsColumn": "String",
  "queryColumn": "String",
  "queryTimeColumn": "String",
  "sourceColumn": "String"
}
```
