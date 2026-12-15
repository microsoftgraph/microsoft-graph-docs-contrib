---
title: "Get huntingSavedFunction"
description: "Read a saved advanced hunting function, including its KQL body."
author: "Nnachtomy"
ms.date: 11/05/2026
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: apiPageType
---

# Get huntingSavedFunction

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get a [huntingSavedFunction](../resources/security-huntingsavedfunction.md) by its caller-provided ID. Unlike [List](../api/security-list-huntingsavedfunctions.md), this method returns the function's Kusto Query Language (KQL) **body**.

Delegated calls respect the signed-in user's existing Defender hunting access. Application-only callers can retrieve only shared organizational functions.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security_huntingsavedfunction_get_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-huntingsavedfunction-get-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/huntingSavedFunctions/{huntingSavedFunctionId}
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a [microsoft.graph.security.huntingSavedFunction](../resources/security-huntingsavedfunction.md) object in the response body.

Returns `404 Not Found` if the function doesn't exist or isn't visible to the caller.

## Examples

### Request

<!-- {
  "blockType": "request",
  "name": "get_huntingsavedfunction"
}
-->
```http
GET https://graph.microsoft.com/beta/security/huntingSavedFunctions/function-001
```

### Response

The response might be shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.huntingSavedFunction"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.security.huntingSavedFunction",
  "id": "function-001",
  "functionType": "defenderSavedFunction",
  "resourceId": "defender/savedfunctions/function-001",
  "name": "RecentProcessEvents",
  "path": "Endpoint",
  "description": "Returns process events from the past day.",
  "body": "DeviceProcessEvents | where Timestamp > ago(1d)",
  "isShared": true,
  "isReadOnly": false,
  "createdBy": "analyst@contoso.com",
  "lastModifiedBy": "analyst@contoso.com",
  "lastModifiedDateTime": "2026-11-05T07:00:00Z",
  "inputParameters": [],
  "outputColumns": []
}
```
