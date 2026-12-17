---
title: "dnsEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a DNS entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# dnsEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a DNS entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate **domainNameColumn** to identify the DNS entity. The **hostIpAddressColumn**, **ipAddressColumn**, and **serverIpColumn** properties provide optional enrichment.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|domainNameColumn|String|Name of the detection query column that maps to the domain name of the alert entity.|
|hostIpAddressColumn|String|Name of the detection query column that maps to the host IP address of the alert entity.|
|ipAddressColumn|String|Name of the detection query column that maps to a single resolved IPv4 or IPv6 address for the DNS record, not a serialized list of addresses.|
|serverIpColumn|String|Name of the detection query column that maps to the server IP address of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.dnsEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.dnsEntityMapping",
  "domainNameColumn": "String",
  "hostIpAddressColumn": "String",
  "ipAddressColumn": "String",
  "serverIpColumn": "String"
}
```
