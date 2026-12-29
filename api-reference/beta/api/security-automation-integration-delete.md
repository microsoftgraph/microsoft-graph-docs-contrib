---
title: "Delete integration"
description: "Delete a custom integration."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Delete integration

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Delete a custom [integration](../resources/security-automation-integration.md). If it doesn't exist or isn't accessible, this method returns `404 Not Found`.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-integration-delete-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-integration-delete-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
DELETE /security/automation/integrations/{integrationId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`integrationId`|String|Required. The GUID-formatted ID of the integration.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns `204 No Content`.

For a `429 Too Many Requests` response, wait for the interval specified in the `Retry-After` header before retrying.

## Examples

### Request

The following example shows a request.

<!-- {
  "blockType": "request",
  "name": "security_automation_integration_delete"
}
-->
```http
DELETE https://graph.microsoft.com/beta/security/automation/integrations/8bba9495-4d50-4ee8-a4c3-8147c507a1cc
```

### Response

The following example shows the response.

<!-- {
  "blockType": "response"
}
-->
```http
HTTP/1.1 204 No Content
```
