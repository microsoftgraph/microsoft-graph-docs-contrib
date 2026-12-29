---
title: "integrationHawkCredentials resource type"
description: "Represents Hawk shared-key credentials for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationHawkCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `hawk`. Use a shared key with Hawk authentication. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|algorithm|String|The signing algorithm. Only `sha256` is supported, and it's the default.|
|key|String|The nonblank shared secret. Required on creation or replacement. Write-only. Omitted from responses.|
|keyId|String|The public key identifier. Required on creation or replacement.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationHawkCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationHawkCredentials",
  "algorithm": "String",
  "key": "String",
  "keyId": "String"
}
```
