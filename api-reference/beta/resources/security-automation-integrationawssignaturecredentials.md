---
title: "integrationAwsSignatureCredentials resource type"
description: "Represents AWS request-signing credentials for a custom security automation integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# integrationAwsSignatureCredentials resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents credentials for an [integration](../resources/security-automation-integration.md) with `authenticationType` set to `awsSignature`. Use AWS request signing. Supply this type in the **credentials** property.

Inherits from [microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md).

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|accessKeyId|String|The AWS access key identifier. Required on creation or replacement.|
|region|String|The AWS region for signing. Required on creation or replacement.|
|secretKey|String|The nonblank AWS secret access key. Required on creation or replacement. Write-only. Omitted from responses.|
|service|String|The AWS service name for signing. Required on creation or replacement.|
|sessionToken|String|The token for temporary credentials. Omitting it when replacing credentials discards the old token. Write-only. Omitted from responses.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

This representation includes one or more write-only properties that aren't returned in responses.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.integrationAwsSignatureCredentials",
  "baseType": "microsoft.graph.security.automation.integrationCredentials"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.integrationAwsSignatureCredentials",
  "accessKeyId": "String",
  "region": "String",
  "secretKey": "String",
  "service": "String",
  "sessionToken": "String"
}
```
