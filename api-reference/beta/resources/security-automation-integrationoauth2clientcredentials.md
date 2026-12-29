---
title: "integrationOauth2ClientCredentials resource type"
description: "Represents OAuth 2.0 client credentials or a pre-acquired access token for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationOauth2ClientCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `oauth2ClientCredentials`. Use OAuth 2.0 client credentials or a pre-acquired access token. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|accessToken|String|A pre-acquired access token. You can use a valid, unexpired token without renewable configuration. Renewal requires the token endpoint, client ID, and the method-specific credential. Write-only. Omitted from responses.|
|audience|String|The audience to request from the token endpoint or include in a signed client assertion. See the method-specific guidance following this table.|
|clientId|String|The OAuth client identifier. Required for renewable credentials.|
|clientSecret|String|The client secret. Required for renewable shared-secret methods. Don't supply it with `privateKeyJwt`. Write-only. Omitted from responses.|
|expirationDateTime|DateTimeOffset|The expiry of the supplied access token. A `null` value means the expiry is unknown.|
|keyId|String|The signing-key identifier for the `kid` header of a `privateKeyJwt` client assertion.|
|privateKey|String|The PEM-encoded RSA private key in PKCS#1 or PKCS#8 format. Required for renewable `privateKeyJwt` credentials. Don't supply it with other methods. Write-only. Omitted from responses.|
|scope|String|The scopes to request from the token endpoint.|
|secondaryTokenExchange|[microsoft.graph.security.automation.oauth2SecondaryTokenExchange](../resources/security-automation-oauth2secondarytokenexchange.md)|Configuration for acquiring a secondary token.|
|tenantId|String|The provider's authentication tenant, not the owner of the integration. Required when a Microsoft Entra token endpoint contains a concrete tenant segment and must match that segment.|
|tokenEndpoint|String|The absolute URL of the token endpoint. Required for renewable credentials.|
|tokenEndpointAuthenticationMethod|[microsoft.graph.security.automation.oauth2TokenEndpointAuthenticationMethod](../resources/security-automation-integrationoauth2clientcredentials.md#oauth2tokenendpointauthenticationmethod-values)|The method used to authenticate to the token endpoint. The default is `clientSecretPost`.|
|tokenEndpointHeaders|[microsoft.graph.security.automation.integrationHeader](../resources/security-automation-integrationheader.md) collection|Additional headers for the token request. Omitting them when replacing credentials resets the collection to empty. Write-only. Omitted from responses.|

Shared-secret token methods send `audience` as a form parameter. With `privateKeyJwt`, it's the JWT assertion audience and defaults to `tokenEndpoint`. Don't assume that `jsonClientCredentials` accepts an audience parameter.

### oauth2TokenEndpointAuthenticationMethod values

|Member|Description|
|:---|:---|
|clientSecretPost|Send the client credentials in the token request form body.|
|clientSecretBasic|Send the client credentials in the Basic authorization header.|
|privateKeyJwt|Authenticate with a signed JWT client assertion.|
|jsonClientCredentials|Send client credentials in the external provider's JSON format. Use only with compatible providers.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationOauth2ClientCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationOauth2ClientCredentials",
  "accessToken": "String",
  "audience": "String",
  "clientId": "String",
  "clientSecret": "String",
  "expirationDateTime": "String (timestamp)",
  "keyId": "String",
  "privateKey": "String",
  "scope": "String",
  "secondaryTokenExchange": {
    "@odata.type": "#microsoft.graph.security.automation.oauth2SecondaryTokenExchange"
  },
  "tenantId": "String",
  "tokenEndpoint": "String",
  "tokenEndpointAuthenticationMethod": "String",
  "tokenEndpointHeaders": [
    {
      "@odata.type": "#microsoft.graph.security.automation.integrationHeader"
    }
  ]
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
