---
title: "mailMessageEntityMapping resource type"
description: "Represents a mapping from columns in a custom detection rule query result to a mail message entity that is attached to the resulting alert."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/25/2026
---

# mailMessageEntityMapping resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a mapping from columns in a [custom detection rule](../resources/security-detectionrule.md) query result to a mail message entity that is attached to the resulting alert.

Base type: [entityMapping](../resources/security-entitymapping.md).

Populate at least one of **internetMessageIdColumn**, **networkMessageIdColumn**, or **recipientColumn**. Other properties, including **senderColumn** and **subjectColumn**, are optional. Multiple column mappings on the same object describe the same mail message.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|antispamDirectionColumn|String|Name of the detection query column that maps to the antispam direction of the alert entity.|
|bodyFingerprintBin1Column|String|Name of the detection query column that maps to body fingerprint bin 1 of the alert entity.|
|bodyFingerprintBin2Column|String|Name of the detection query column that maps to body fingerprint bin 2 of the alert entity.|
|bodyFingerprintBin3Column|String|Name of the detection query column that maps to body fingerprint bin 3 of the alert entity.|
|bodyFingerprintBin4Column|String|Name of the detection query column that maps to body fingerprint bin 4 of the alert entity.|
|bodyFingerprintBin5Column|String|Name of the detection query column that maps to body fingerprint bin 5 of the alert entity.|
|deliveryActionColumn|String|Name of the detection query column that maps to the delivery action of the alert entity.|
|deliveryLocationColumn|String|Name of the detection query column that maps to the delivery location of the alert entity.|
|internetMessageIdColumn|String|Name of the detection query column that maps to the internet message ID of the alert entity.|
|languageColumn|String|Name of the detection query column that maps to the language of the alert entity.|
|networkMessageIdColumn|String|Name of the detection query column that maps to the network message ID of the alert entity.|
|p1SenderColumn|String|Name of the detection query column that maps to the envelope sender of the alert entity.|
|p1SenderDisplayNameColumn|String|Name of the detection query column that maps to the envelope sender display name of the alert entity.|
|p1SenderDomainColumn|String|Name of the detection query column that maps to the envelope sender domain of the alert entity.|
|p2SenderDisplayNameColumn|String|Name of the detection query column that maps to the header sender display name of the alert entity.|
|p2SenderDomainColumn|String|Name of the detection query column that maps to the header sender domain of the alert entity.|
|receivedDateColumn|String|Name of the detection query column that maps to the received date and time of the alert entity.|
|recipientColumn|String|Name of the detection query column that maps to the recipient of the alert entity.|
|senderColumn|String|Name of the detection query column that maps to the sender of the alert entity.|
|senderIpv4Column|String|Name of the detection query column that maps to the sender IPv4 address of the alert entity.|
|senderIpv6Column|String|Name of the detection query column that maps to the sender IPv6 address of the alert entity.|
|subjectColumn|String|Name of the detection query column that maps to the subject of the alert entity.|
|threatDetectionMethodsColumn|String|Name of the detection query column that maps to the threat detection methods of the alert entity.|
|threatsColumn|String|Name of the detection query column that maps to the threats of the alert entity.|
|urlsColumn|String|Name of the detection query column that maps to the message URL of the alert entity.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.mailMessageEntityMapping",
  "baseType": "microsoft.graph.security.entityMapping",
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.mailMessageEntityMapping",
  "antispamDirectionColumn": "String",
  "bodyFingerprintBin1Column": "String",
  "bodyFingerprintBin2Column": "String",
  "bodyFingerprintBin3Column": "String",
  "bodyFingerprintBin4Column": "String",
  "bodyFingerprintBin5Column": "String",
  "deliveryActionColumn": "String",
  "deliveryLocationColumn": "String",
  "internetMessageIdColumn": "String",
  "languageColumn": "String",
  "networkMessageIdColumn": "String",
  "p1SenderColumn": "String",
  "p1SenderDisplayNameColumn": "String",
  "p1SenderDomainColumn": "String",
  "p2SenderDisplayNameColumn": "String",
  "p2SenderDomainColumn": "String",
  "receivedDateColumn": "String",
  "recipientColumn": "String",
  "senderColumn": "String",
  "senderIpv4Column": "String",
  "senderIpv6Column": "String",
  "subjectColumn": "String",
  "threatDetectionMethodsColumn": "String",
  "threatsColumn": "String",
  "urlsColumn": "String"
}
```
