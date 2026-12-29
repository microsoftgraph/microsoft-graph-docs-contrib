---
title: "integrationCredentials resource type"
description: "Represents the abstract base type for custom security automation integration credentials."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents the abstract base type for the **credentials** property of an [integration](../resources/security-automation-integration.md). You can't instantiate this type directly. Specify the concrete `@odata.type` that matches the integration's `authenticationType`.

|Authentication type|Credential type|
|:---|:---|
|`basic`|[integrationBasicCredentials](../resources/security-automation-integrationbasiccredentials.md)|
|`bearer`|[integrationBearerCredentials](../resources/security-automation-integrationbearercredentials.md)|
|`apiKey`|[integrationApiKeyCredentials](../resources/security-automation-integrationapikeycredentials.md)|
|`oauth2ClientCredentials`|[integrationOauth2ClientCredentials](../resources/security-automation-integrationoauth2clientcredentials.md)|
|`oauth2AuthorizationCode`|[integrationOauth2AuthorizationCodeCredentials](../resources/security-automation-integrationoauth2authorizationcodecredentials.md)|
|`ntlm`|[integrationNtlmCredentials](../resources/security-automation-integrationntlmcredentials.md)|
|`hawk`|[integrationHawkCredentials](../resources/security-automation-integrationhawkcredentials.md)|
|`awsSignature`|[integrationAwsSignatureCredentials](../resources/security-automation-integrationawssignaturecredentials.md)|
|`googleCloudPlatform`|[integrationGoogleCloudPlatformCredentials](../resources/security-automation-integrationgooglecloudplatformcredentials.md)|

## Methods

None.

## Properties

None.

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationCredentials",
  "abstract": true
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationCredentials"
}
```
