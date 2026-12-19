---
title: "clientInfo resource type"
description: "Identifies the actor that created or last modified a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# clientInfo resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Identifies the actor recorded in the **createdBy** and **lastModifiedBy** properties of a [rule](../resources/security-automation-rule.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|clientInfoType|microsoft.graph.security.automation.clientInfoType|The type of actor. The possible values are: `user`, `application`, `group`, `unknown`, `unknownFutureValue` (don't send this value in requests).|
|email|String|The email address of the actor.|
|name|String|The display name of the actor.|
|objectId|Guid|The Microsoft Entra object identifier of the actor.|
|userPrincipalName|String|The user principal name of the actor.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.clientInfo"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.clientInfo",
  "objectId": "Guid",
  "email": "String",
  "name": "String",
  "userPrincipalName": "String",
  "clientInfoType": "String"
}
```
