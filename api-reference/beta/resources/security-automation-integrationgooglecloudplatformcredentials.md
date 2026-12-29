---
title: "integrationGoogleCloudPlatformCredentials resource type"
description: "Represents Google Cloud service account credentials for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationGoogleCloudPlatformCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `googleCloudPlatform`. Use a Google Cloud service account. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|clientEmail|String|The service account email address. Required on creation or replacement.|
|privateKey|String|The nonblank PEM-encoded private key. Required on creation or replacement. Write-only. Omitted from responses.|
|privateKeyId|String|The public identifier of the service account key. Required on creation or replacement.|
|scope|String|The OAuth scope. The default is `https://www.googleapis.com/auth/cloud-platform`.|
|subject|String|The principal to impersonate through domain-wide delegation.|
|tokenEndpoint|String|The token endpoint URL. The default is `https://oauth2.googleapis.com/token`.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationGoogleCloudPlatformCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationGoogleCloudPlatformCredentials",
  "clientEmail": "String",
  "privateKey": "String",
  "privateKeyId": "String",
  "scope": "String",
  "subject": "String",
  "tokenEndpoint": "String"
}
```
