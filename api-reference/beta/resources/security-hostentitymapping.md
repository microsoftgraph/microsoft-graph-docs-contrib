---
title: "hostEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a host entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# hostEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a host entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate at least one of **azureIdColumn**, **deviceIdColumn**, **deviceIpColumn**, **fullNameColumn**, **nameColumn**, **netBiosNameColumn**, or **omsAgentIdColumn**. Other properties are optional. Multiple column mappings on the same object describe the same host.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|azureIdColumn|String|Name of the detection query column that maps to the Azure device identifier of the alert entity.|
|deviceIdColumn|String|Name of the detection query column that maps to the device ID of the alert entity.|
|deviceIpColumn|String|Name of the detection query column that maps to the IP address of the alert entity.|
|dnsDomainColumn|String|Name of the detection query column that maps to the DNS domain of the alert entity.|
|fullNameColumn|String|Name of the detection query column that maps to the full host name of the alert entity.|
|isDomainJoinedColumn|String|Name of the detection query column that maps to the domain-joined status of the alert entity.|
|nameColumn|String|Name of the detection query column that maps to the name of the alert entity.|
|netBiosNameColumn|String|Name of the detection query column that maps to the NetBIOS name of the alert entity.|
|ntDomainColumn|String|Name of the detection query column that maps to the NT domain of the alert entity.|
|omsAgentIdColumn|String|Name of the detection query column that maps to the OMS agent identifier of the alert entity.|
|osFamilyColumn|String|Name of the detection query column that maps to the operating system family of the alert entity.|
|osVersionColumn|String|Name of the detection query column that maps to the operating system version of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.hostEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.hostEntityMapping",
  "azureIdColumn": "String",
  "deviceIdColumn": "String",
  "deviceIpColumn": "String",
  "dnsDomainColumn": "String",
  "fullNameColumn": "String",
  "isDomainJoinedColumn": "String",
  "nameColumn": "String",
  "netBiosNameColumn": "String",
  "ntDomainColumn": "String",
  "omsAgentIdColumn": "String",
  "osFamilyColumn": "String",
  "osVersionColumn": "String"
}
```
