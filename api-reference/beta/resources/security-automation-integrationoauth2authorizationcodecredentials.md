---
title: "integrationOauth2AuthorizationCodeCredentials resource type"
description: "Represents a pre-acquired OAuth 2.0 authorization-code access token for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationOauth2AuthorizationCodeCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `oauth2AuthorizationCode`. Use an OAuth 2.0 access token acquired separately through an authorization-code flow. Supply this type in the **credentials** property. The integration API doesn't perform authorization redirects, exchange authorization codes, or store refresh tokens for this type.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|accessToken|String|The nonblank access token acquired outside this API. Required on creation or replacement. Write-only. Omitted from responses.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationOauth2AuthorizationCodeCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationOauth2AuthorizationCodeCredentials",
  "accessToken": "String"
}
```
