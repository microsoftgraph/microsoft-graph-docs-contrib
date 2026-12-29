---
title: "integrationNtlmCredentials resource type"
description: "Represents NTLM credentials for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationNtlmCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `ntlm`. Use a user name and password with NTLM authentication. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|password|String|The nonblank password. Required on creation or replacement. Write-only. Omitted from responses.|
|username|String|The user name, optionally qualified with a domain. Required on creation or replacement.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationNtlmCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationNtlmCredentials",
  "password": "String",
  "username": "String"
}
```
