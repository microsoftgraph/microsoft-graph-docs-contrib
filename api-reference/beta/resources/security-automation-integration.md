---
title: "integration resource type"
description: "Represents a custom security automation integration that connects to an external service."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integration resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a custom security automation integration that connects to an external service.

Inherits from [entity](../resources/entity.md).

## Methods

|Method|Return type|Description|
|:---|:---|:---|
|[List integrations](../api/security-automationroot-list-integrations.md)|[microsoft.graph.security.automation.integration](../resources/security-automation-integration.md) collection|List and count custom integrations.|
|[Create integration](../api/security-automationroot-post-integrations.md)|[microsoft.graph.security.automation.integration](../resources/security-automation-integration.md)|Create a custom integration.|
|[Get integration](../api/security-automation-integration-get.md)|[microsoft.graph.security.automation.integration](../resources/security-automation-integration.md)|Read a custom integration.|
|[Create or update integration](../api/security-automation-integration-update.md)|[microsoft.graph.security.automation.integration](../resources/security-automation-integration.md)|Update an integration or create it with a caller-specified GUID.|
|[Delete integration](../api/security-automation-integration-delete.md)|None|Delete a custom integration.|

## Properties

|Property|Type|Description|
|:---|:---|:---|
|authenticationType|[microsoft.graph.security.automation.integrationAuthenticationType](../resources/security-automation-integration.md#integrationauthenticationtype-values)|The authentication method. It must match the concrete type of `credentials`. Supports `$filter` (`eq`).|
|baseUrl|String|The absolute URL of the external service. Supports `$filter` (`eq`).|
|credentials|[microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md)|The configuration for the selected authentication method. For writes, specify the concrete `@odata.type`. Omit the property on update to preserve credentials, or supply the complete replacement object. Responses omit all secret fields and omit `credentials` when `authenticationType` is `none`.|
|description|String|The description of the integration. Set to `null` to clear it.|
|displayName|String|The nonblank display name of the integration. Supports `$filter` (`eq`) and `$orderby`.|
|id|String|The GUID-formatted identifier of the integration. The service assigns it on POST or takes it from the request URL when PATCH creates an integration. Always returned on reads, including with `$select`. Supports `$filter` (`eq`) and `$orderby`. Read-only.|

### integrationAuthenticationType values

|Member|Description|
|:---|:---|
|none|Don't authenticate requests to the external service.|
|basic|[Use a user name and password with HTTP Basic authentication](../resources/security-automation-integrationbasiccredentials.md).|
|bearer|[Use a static bearer token](../resources/security-automation-integrationbearercredentials.md).|
|apiKey|[Use an API key in a header, query parameter, or header template](../resources/security-automation-integrationapikeycredentials.md).|
|oauth2ClientCredentials|[Use OAuth 2.0 client credentials or a pre-acquired access token](../resources/security-automation-integrationoauth2clientcredentials.md).|
|oauth2AuthorizationCode|[Use an OAuth 2.0 access token acquired separately through an authorization-code flow](../resources/security-automation-integrationoauth2authorizationcodecredentials.md).|
|ntlm|[Use a user name and password with NTLM authentication](../resources/security-automation-integrationntlmcredentials.md).|
|hawk|[Use a shared key with Hawk authentication](../resources/security-automation-integrationhawkcredentials.md).|
|awsSignature|[Use AWS request signing](../resources/security-automation-integrationawssignaturecredentials.md).|
|googleCloudPlatform|[Use a Google Cloud service account](../resources/security-automation-integrationgooglecloudplatformcredentials.md).|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integration",
  "keyProperty": "id"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integration",
  "authenticationType": "String",
  "baseUrl": "String",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationCredentials"
  },
  "description": "String",
  "displayName": "String",
  "id": "String (identifier)"
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
