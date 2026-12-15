---
title: "Update huntingSavedFunction"
description: "Update a saved advanced hunting function, or create it if the ID doesn't exist."
author: "Nnachtomy"
ms.date: 11/05/2026
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: apiPageType
---

# Update huntingSavedFunction

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update a [huntingSavedFunction](../resources/security-huntingsavedfunction.md) by its caller-provided ID. This method supports upsert: if the ID doesn't exist, the service creates the function with that ID.

Only a missing resource triggers creation. Authorization, validation, and other service failures aren't treated as requests to create a function.

Delegated calls respect the signed-in user's existing Defender hunting access. Application-only callers can update only shared organizational functions and must set **isShared** to `true` when creating a function.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security_huntingsavedfunction_update_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-huntingsavedfunction-update-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
PATCH /security/huntingSavedFunctions/{huntingSavedFunctionId}
```

The URL ID must start with a letter, contain only letters, numbers, dashes, or underscores, and be no longer than 100 characters.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

The service doesn't expose an ETag or enforce `If-Match` version preconditions. Updates use last-write-wins semantics.

## Request body

[!INCLUDE [table-intro](../../includes/update-property-table-intro.md)]

|Property|Type|Description|
|:---|:---|:---|
|body|String|Kusto Query Language (KQL) definition of the function.|
|description|String|Description of the function.|
|inputParameters|[microsoft.graph.security.huntingSchemaFunctionParameter](../resources/security-huntingschemafunctionparameter.md) collection|Input parameter definitions, replaced as a collection with the parent function.|
|name|String|Name of the function.|
|path|String|Folder path used to organize the function.|

If the ID doesn't exist, supply the [create payload](../api/security-post-huntingsavedfunctions.md), including **name** and **body**. The URL supplies the new resource's ID. Set **isShared** for the newly created function; application-only callers must use `true`.

The **id** and **isShared** properties can't be changed on an existing function. If you include **id** in the request body, it must match the URL ID. Don't supply computed properties.

## Response

If successful, this method returns a `200 OK` response code and an updated [microsoft.graph.security.huntingSavedFunction](../resources/security-huntingsavedfunction.md) object in the response body.

If the function is created, this method returns `201 Created` and the new [microsoft.graph.security.huntingSavedFunction](../resources/security-huntingsavedfunction.md).

An invalid ID, mismatched body ID, or incomplete create payload returns `400 Bad Request`. A conflicting ID or function name returns `409 Conflict`.

Concurrent updates can overwrite one another. **lastModifiedDateTime** is informational, not a concurrency token; clients must not rely on `412 Precondition Failed` to prevent stale writes.

## Examples

### Example 1: Update an existing function

#### Request

<!-- {
  "blockType": "request",
  "name": "update_huntingsavedfunction"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/huntingSavedFunctions/function-001
Content-Type: application/json

{
  "description": "Returns process events from the past two days.",
  "body": "DeviceProcessEvents | where Timestamp > ago(2d)"
}
```

#### Response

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
  "name": "RecentProcessEvents",
  "description": "Returns process events from the past two days.",
  "body": "DeviceProcessEvents | where Timestamp > ago(2d)",
  "isShared": true,
  "lastModifiedDateTime": "2026-11-05T07:05:00Z"
}
```

### Example 2: Create a function with PATCH

This example assumes that `function-002` doesn't exist.

#### Request

<!-- {
  "blockType": "request",
  "name": "upsert_huntingsavedfunction"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/huntingSavedFunctions/function-002
Content-Type: application/json

{
  "name": "RecentNetworkEvents",
  "body": "DeviceNetworkEvents | where Timestamp > ago(1d)",
  "isShared": true,
  "inputParameters": []
}
```

#### Response

The response might be shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.huntingSavedFunction"
}
-->
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.security.huntingSavedFunction",
  "id": "function-002",
  "name": "RecentNetworkEvents",
  "body": "DeviceNetworkEvents | where Timestamp > ago(1d)",
  "isShared": true,
  "inputParameters": []
}
```
