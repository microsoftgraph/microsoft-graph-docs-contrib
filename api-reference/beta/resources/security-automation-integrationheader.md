---
title: "integrationHeader resource type"
description: "Represents an HTTP header for API key or OAuth token endpoint requests in a security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationHeader resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents an HTTP header used in **headers** on [integrationApiKeyCredentials](../resources/security-automation-integrationapikeycredentials.md) or **tokenEndpointHeaders** on [integrationOauth2ClientCredentials](../resources/security-automation-integrationoauth2clientcredentials.md). Header names are unique ignoring case.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|name|String|The nonblank HTTP header name.|
|value|String|The header value. Don't include carriage returns or line feeds.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationHeader"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationHeader",
  "name": "String",
  "value": "String"
}
```
