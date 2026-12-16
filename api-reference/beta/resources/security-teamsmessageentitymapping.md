---
title: "teamsMessageEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a Teams message entity that is attached to the resulting alert."
author: "rubaasbihat-oss"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 12/03/2026
---

# teamsMessageEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a Teams message entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Configure this type in the **teamsMessages** collection of an [entityMappingConfiguration](../resources/security-entitymappingconfiguration.md). Each property contains a query result column name, not a literal entity value.

Populate at least one of **teamsMessageSourceIdColumn**, **threadIdColumn**, **messageIdColumn**, or **subjectColumn**. Each is an alternative identifier; **teamsMessageSourceIdColumn** can be omitted when another identifier is supplied. Multiple identifiers on one mapping describe the same message. The **deliveryActionColumn**, **deliveryLocationColumn**, and **senderFromAddressColumn** properties are optional enrichment and don't identify a message on their own.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|deliveryActionColumn|String|Name of the detection query column that maps to the message delivery action.|
|deliveryLocationColumn|String|Name of the detection query column that maps to the message delivery location.|
|messageIdColumn|String|Name of the detection query column that maps to the message identifier. One of the supported alternative identifiers.|
|senderFromAddressColumn|String|Name of the detection query column that maps to the sender address.|
|subjectColumn|String|Name of the detection query column that maps to the message subject. One of the supported alternative identifiers.|
|teamsMessageSourceIdColumn|String|Name of the detection query column that maps to the Teams message source identifier. One of the supported alternative identifiers.|
|threadIdColumn|String|Name of the detection query column that maps to the chat thread identifier. One of the supported alternative identifiers.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.teamsMessageEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.teamsMessageEntityMapping",
  "deliveryActionColumn": "String",
  "deliveryLocationColumn": "String",
  "messageIdColumn": "String",
  "senderFromAddressColumn": "String",
  "subjectColumn": "String",
  "teamsMessageSourceIdColumn": "String",
  "threadIdColumn": "String"
}
```
