---
title: "List sponsorOf"
description: "Get the directory objects that a group directly sponsors."
author: "jccasey42"
ms.date: 11/16/2026
ms.localizationpriority: medium
ms.subservice: "entra-groups"
doc_type: apiPageType
---

# List sponsorOf

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get the directory objects that a [group](../resources/group.md) directly sponsors. Sponsored objects can include applications, service principals, users, and their derived types.

This operation isn't transitive. It doesn't expand group members or include objects sponsored separately by those members. To discover objects that a user sponsors, including through group membership, use [List user sponsorOf](../api/user-list-sponsorof.md).

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "group-list-sponsorof-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/group-list-sponsorof-permissions.md)]

[!INCLUDE [limited-info](../../includes/limited-info.md)]

The permissions in the table authorize read access to the sponsorship relationship for the group. To read properties of a sponsored object beyond its **id** and **@odata.type**, the calling app also needs the applicable permission to read the resource type of that object. A type cast or `$select` doesn't grant access to those properties.

In delegated scenarios, the signed-in user must also have the applicable directory authorization. Group membership or ownership alone doesn't grant the Microsoft Graph permissions required by this API.

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
GET /groups/{group-id}/sponsorOf
GET /groups/{group-id}/sponsorOf/microsoft.graph.application
GET /groups/{group-id}/sponsorOf/microsoft.graph.agentIdentityBlueprint
GET /groups/{group-id}/sponsorOf/microsoft.graph.servicePrincipal
GET /groups/{group-id}/sponsorOf/microsoft.graph.agentIdentity
GET /groups/{group-id}/sponsorOf/microsoft.graph.agentIdentityBlueprintPrincipal
GET /groups/{group-id}/sponsorOf/microsoft.graph.user
GET /groups/{group-id}/sponsorOf/microsoft.graph.agentUser
GET /groups/{group-id}/sponsorOf/$count
```

## Optional query parameters

This method supports the `$filter`, `$count`, `$select`, `$expand`, and `$top` [OData query parameters](/graph/query-parameters) with the same behavior as [List user sponsorOf](../api/user-list-sponsorof.md). For example, `$filter=microsoft.graph.user/userType eq 'Guest'` filters sponsored users by **userType** using `eq`.

Use an OData cast to retrieve sponsored objects of a supported type. Base-type casts include derived types. Casts filter the collection without changing the **@odata.type** of each returned object.

| Cast type | Matching sponsored objects |
|:---|:---|
| microsoft.graph.agentIdentity | [agentIdentity](../resources/agentidentity.md) objects only. Excludes ordinary service principals and agent identity blueprint principals. |
| microsoft.graph.agentIdentityBlueprint | [agentIdentityBlueprint](../resources/agentidentityblueprint.md) objects only. |
| microsoft.graph.agentIdentityBlueprintPrincipal | [agentIdentityBlueprintPrincipal](../resources/agentidentityblueprintprincipal.md) objects only. |
| microsoft.graph.agentUser | [agentUser](../resources/agentuser.md) objects only. |
| microsoft.graph.application | [application](../resources/application.md) objects, including agent identity blueprints. |
| microsoft.graph.servicePrincipal | [servicePrincipal](../resources/serviceprincipal.md) objects, including ordinary application-backed service principals, agent identities, and agent identity blueprint principals. |
| microsoft.graph.user | [user](../resources/user.md) objects, including agent users. |

Use `GET /groups/{group-id}/sponsorOf/$count` to retrieve a numeric count instead of a collection.

All requests require the `ConsistencyLevel: eventual` header, including requests without query parameters and requests that use a type cast.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|ConsistencyLevel|eventual. Required for all requests, including basic list, type-cast, and count requests.|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [directoryObject](../resources/directoryobject.md) objects in the response body.

If the group doesn't sponsor any objects, or no sponsored objects match the requested cast or filter, the response contains an empty **value** array. Follow **@odata.nextLink** unchanged when it's returned to retrieve the next page. Don't construct continuation tokens or assume a fixed page size or result order.

For requests to `/$count`, this method returns a `200 OK` response code and a numeric count in the response body.

This method can also return the following errors.

| Status code | Condition |
|:---|:---|
| 400 Bad Request | The `ConsistencyLevel: eventual` header is missing, or a cast or query expression is invalid or unsupported. |
| 403 Forbidden | The calling app lacks a required relationship-read permission, or the signed-in user lacks the applicable directory authorization. Lack of permission to read properties of the target object results in limited information rather than this error.  |
| 404 Not Found | The source group doesn't exist or isn't available to the caller. |
| 429 Too Many Requests | The request is throttled. Follow the **Retry-After** response header. |

## Examples

### Example 1: List objects that a group directly sponsors

The following example retrieves a mixed collection of sponsored objects. It selects only **id**; **@odata.type** identifies the actual type of each object.

#### Request
The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "list_group_sponsorof"
}
-->
``` http
GET https://graph.microsoft.com/beta/groups/11111111-1111-4111-8111-111111111111/sponsorOf?$select=id
ConsistencyLevel: eventual
```

#### Response

The following example shows the response.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.directoryObject",
  "isCollection": true
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#directoryObjects(id)",
  "value": [
    {
      "@odata.type": "#microsoft.graph.application",
      "id": "22222222-2222-4222-8222-222222222222"
    },
    {
      "@odata.type": "#microsoft.graph.agentIdentityBlueprint",
      "id": "66666666-6666-4666-8666-666666666666"
    },
    {
      "@odata.type": "#microsoft.graph.servicePrincipal",
      "id": "33333333-3333-4333-8333-333333333333"
    },
    {
      "@odata.type": "#microsoft.graph.agentIdentity",
      "id": "44444444-4444-4444-8444-444444444444"
    },
    {
      "@odata.type": "#microsoft.graph.user",
      "id": "55555555-5555-4555-8555-555555555555"
    }
  ]
}
```

### Example 2: List sponsored applications, including agent identity blueprints

The following example uses a base-type cast. Both ordinary applications and agent identity blueprints match the application type.

#### Request
The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "list_group_sponsorof_applications"
}
-->
``` http
GET https://graph.microsoft.com/beta/groups/11111111-1111-4111-8111-111111111111/sponsorOf/microsoft.graph.application?$select=id
ConsistencyLevel: eventual
```

#### Response

The following example shows the response.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.application)"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#applications(id)",
  "value": [
    {
      "@odata.type": "#microsoft.graph.application",
      "id": "22222222-2222-4222-8222-222222222222"
    },
    {
      "@odata.type": "#microsoft.graph.agentIdentityBlueprint",
      "id": "66666666-6666-4666-8666-666666666666"
    }
  ]
}
```

### Example 3: List only sponsored agent identities

The following example uses a derived-type cast to exclude ordinary service principals and agent identity blueprint principals.

#### Request
The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "list_group_sponsorof_agentidentities"
}
-->
``` http
GET https://graph.microsoft.com/beta/groups/11111111-1111-4111-8111-111111111111/sponsorOf/microsoft.graph.agentIdentity?$select=id
ConsistencyLevel: eventual
```

#### Response

The following example shows the response.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.agentIdentity",
  "isCollection": true
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#servicePrincipals/microsoft.graph.agentIdentity(id)",
  "value": [
    {
      "@odata.type": "#microsoft.graph.agentIdentity",
      "id": "44444444-4444-4444-8444-444444444444"
    }
  ]
}
```
