---
title: "oauth2SecondaryTokenExchange resource type"
description: "Represents the settings for adding a secondary OAuth access token to an integration request header."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# oauth2SecondaryTokenExchange resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents the **secondaryTokenExchange** configuration on [integrationOauth2ClientCredentials](../resources/security-automation-integrationoauth2clientcredentials.md). It lets the integration acquire a secondary token and add it to a separate header.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|endpoint|String|The absolute exchange endpoint URL. Required.|
|injectHeaderName|String|The header for the secondary token. Required. It can't override the primary `Authorization` header.|
|method|String|The HTTP method used for the exchange. The default is `POST`.|
|responseExpiryLocation|[microsoft.graph.security.automation.oauth2SecondaryTokenLocation](../resources/security-automation-oauth2secondarytokenexchange.md#oauth2secondarytokenlocation-values)|Whether the remaining lifetime in seconds is in a response header or the JSON response body. Supply only with `responseExpiryName`.|
|responseExpiryName|String|The header name or dot-delimited JSON path of the token lifetime. Supply only with `responseExpiryLocation`.|
|responseTokenLocation|[microsoft.graph.security.automation.oauth2SecondaryTokenLocation](../resources/security-automation-oauth2secondarytokenexchange.md#oauth2secondarytokenlocation-values)|Whether the token is in a response header or the JSON response body. The default is `header`.|
|responseTokenName|String|The header name or dot-delimited JSON path of the token. Required.|

### oauth2SecondaryTokenLocation values

|Member|Description|
|:---|:---|
|header|An HTTP response header.|
|body|A field in the JSON response body.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.oauth2SecondaryTokenExchange"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.oauth2SecondaryTokenExchange",
  "endpoint": "String",
  "injectHeaderName": "String",
  "method": "String",
  "responseExpiryLocation": "String",
  "responseExpiryName": "String",
  "responseTokenLocation": "String",
  "responseTokenName": "String"
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
