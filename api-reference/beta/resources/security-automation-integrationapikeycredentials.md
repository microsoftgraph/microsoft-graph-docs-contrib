---
title: "integrationApiKeyCredentials resource type"
description: "Represents API key credentials for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationApiKeyCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `apiKey`. Use an API key in a header, query parameter, or header template. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|headers|[microsoft.graph.security.automation.integrationHeader](../resources/security-automation-integrationheader.md) collection|Nonsecret header templates that can reference `{keyId}` and `{keyValue}`. A nonempty collection overrides `keyName`, `keyPrefix`, and `isInHeader`. Empty or omitted uses single-key mode. Don't supply literal secrets here.|
|isInHeader|Boolean|In single-key mode, `true` puts the key in a header; `false` puts it in a query parameter. The default is `false`.|
|keyId|String|The nonsecret key identifier for the `{keyId}` template parameter.|
|keyName|String|The nonblank header or query parameter name. Required unless `headers` is nonempty.|
|keyPrefix|String|The prefix in single-key mode. If the last character is alphanumeric, a space separates the prefix and key; otherwise they're concatenated.|
|keyValue|String|The nonblank API key. Required on creation or replacement. Supply the key here, not as a literal value in a header template. Write-only. Omitted from responses.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationApiKeyCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationApiKeyCredentials",
  "headers": [
    {
      "@odata.type": "#microsoft.graph.security.automation.integrationHeader"
    }
  ],
  "isInHeader": "Boolean",
  "keyId": "String",
  "keyName": "String",
  "keyPrefix": "String",
  "keyValue": "String"
}
```
