---
title: "mailboxEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a mailbox entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# mailboxEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a mailbox entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate **primaryAddressColumn**. Other properties are optional. Multiple column mappings on the same object describe the same mailbox.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|displayNameColumn|String|Name of the detection query column that maps to the display name of the alert entity.|
|externalDirectoryObjectIdColumn|String|Name of the detection query column that maps to the external directory object ID of the alert entity.|
|primaryAddressColumn|String|Name of the detection query column that maps to the primary email address of the alert entity.|
|riskLevelColumn|String|Name of the detection query column that maps to the risk level of the alert entity.|
|upnColumn|String|Name of the detection query column that maps to the user principal name (UPN) of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.mailboxEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.mailboxEntityMapping",
  "displayNameColumn": "String",
  "externalDirectoryObjectIdColumn": "String",
  "primaryAddressColumn": "String",
  "riskLevelColumn": "String",
  "upnColumn": "String"
}
```
