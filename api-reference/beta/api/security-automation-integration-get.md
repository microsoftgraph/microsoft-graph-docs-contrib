---
title: "Get integration"
description: "Read a custom integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Get integration

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Check the saved configuration for a custom [integration](../resources/security-automation-integration.md). An integration outside the caller's scope isn't returned.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-integration-get-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-integration-get-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/automation/integrations/{integrationId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`integrationId`|String|Required. The GUID-formatted ID of the integration.|

## Optional query parameters

This method supports `$select`. The response always includes `id`, even if you don't select it.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns `200 OK` and the [microsoft.graph.security.automation.integration](../resources/security-automation-integration.md). Secret fields are omitted, and an integration that uses `none` omits `credentials`.

For a `429 Too Many Requests` response, wait for the interval specified in the `Retry-After` header before retrying.

## Examples

### Request

Get the ticketing service integration by ID. Use `$select` to read the service URL, authentication method, and credential details along with the display name.

<!-- {
  "blockType": "request",
  "name": "security_automation_integration_get"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/integrations/8bba9495-4d50-4ee8-a4c3-8147c507a1cc?$select=displayName,baseUrl,authenticationType,credentials
```

### Response

The response always includes `id`. The credential details include the username but omit the password. Reading the configuration doesn't test the connection.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.integration",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "8bba9495-4d50-4ee8-a4c3-8147c507a1cc",
  "displayName": "Support ticket service",
  "baseUrl": "https://support.contoso.com/api",
  "authenticationType": "basic",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationBasicCredentials",
    "username": "automation-reader"
  }
}
```
