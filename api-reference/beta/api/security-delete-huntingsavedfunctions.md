---
title: "Delete huntingSavedFunction"
description: "Delete a huntingSavedFunction object."
author: "Nnachtomy"
ms.date: 11/05/2026
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: apiPageType
---

# Delete huntingSavedFunction

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Delete a [huntingSavedFunction](../resources/security-huntingsavedfunction.md) by its caller-provided ID.

Delegated calls respect the signed-in user's existing Defender hunting access. Application-only callers can delete only shared organizational functions.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security_delete_huntingsavedfunctions_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-delete-huntingsavedfunctions-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
DELETE /security/huntingSavedFunctions/{huntingSavedFunctionId}
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

The service doesn't expose an ETag or enforce `If-Match` version preconditions. Deletion uses last-write-wins semantics and can remove a function modified since it was last read.

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `204 No Content` response code.

Returns `404 Not Found` if the function doesn't exist or isn't visible to the caller.

## Examples

### Request

<!-- {
  "blockType": "request",
  "name": "delete_huntingsavedfunction"
}
-->
```http
DELETE https://graph.microsoft.com/beta/security/huntingSavedFunctions/function-001
```

### Response

<!-- {
  "blockType": "response",
  "truncated": true
}
-->
```http
HTTP/1.1 204 No Content
```
