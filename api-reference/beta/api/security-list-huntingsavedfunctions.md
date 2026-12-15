---
title: "List huntingSavedFunctions"
description: "Get saved advanced hunting function metadata without the KQL body."
author: "Nnachtomy"
ms.date: 11/05/2026
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: apiPageType
---

# List huntingSavedFunctions

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get the [huntingSavedFunction](../resources/security-huntingsavedfunction.md) objects accessible to the caller. The collection contains saved-function metadata without **body**. To retrieve a function's Kusto Query Language (KQL) body before editing, [get the function by ID](../api/security-huntingsavedfunction-get.md).

Delegated calls respect the signed-in user's existing Defender hunting access. Application-only callers can retrieve only shared organizational functions.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security_list_huntingsavedfunctions_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-list-huntingsavedfunctions-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/huntingSavedFunctions
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [microsoft.graph.security.huntingSavedFunction](../resources/security-huntingsavedfunction.md) objects in the response body. The response omits each function's **body**.

## Examples

### Request

<!-- {
  "blockType": "request",
  "name": "list_huntingsavedfunction"
}
-->
```http
GET https://graph.microsoft.com/beta/security/huntingSavedFunctions
```

### Response

The response might be shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.security.huntingSavedFunction)"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "@odata.type": "#microsoft.graph.security.huntingSavedFunction",
      "id": "function-001",
      "functionType": "defenderSavedFunction",
      "name": "RecentProcessEvents",
      "path": "Endpoint",
      "description": "Returns process events from the past day.",
      "isShared": true,
      "isReadOnly": false,
      "lastModifiedDateTime": "2026-11-05T07:00:00Z"
    }
  ]
}
```
