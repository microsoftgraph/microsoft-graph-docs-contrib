---
title: "List playbooks"
description: "List generated playbooks."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# List playbooks

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

List generated [playbooks](../resources/security-automation-playbook.md). This method returns metadata only. To read the script, test script, or documentation, call [Get playbook](../api/security-automation-playbook-get.md).

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automationroot-list-playbooks-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automationroot-list-playbooks-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/automation/playbooks
```

## Optional query parameters

This method supports the following [OData query parameters](/graph/query-parameters). The metadata properties are `id`, `displayName`, `status`, `input`, `createdDateTime`, `createdBy`, `lastModifiedDateTime`, and `lastModifiedBy`.

|Parameter|Supported behavior|
|:---|:---|
|`$select`|Select metadata properties only. The response always includes `id`, and `$select=*` returns only metadata. Explicitly selecting `script`, `testScript`, or `documentation` returns `400 Bad Request`.|
|`$filter`|Use `eq` and `ne` on metadata. The `createdDateTime` and `lastModifiedDateTime` properties also support `gt`, `ge`, `lt`, and `le`. The `id`, `displayName`, `createdBy`, and `lastModifiedBy` properties support `startswith`, `endswith`, and `contains`. Only `createdBy` and `lastModifiedBy` support comparison with `null`. Combine conditions with `and`, `or`, `not`, and parentheses.|
|`$orderby`|Sort by one or more metadata properties, optionally specifying `asc` or `desc` for each one.|
|`$count`|Use `$count=true` to return the total number of matching playbooks before applying `$skip` or `$top`.|
|`$skip`|Skip a nonnegative number of matching playbooks.|
|`$top`|Limit the total number of results across all pages to an integer from 0 to 100. It doesn't change the page size.|

`$expand` isn't supported.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns `200 OK` and a collection of [microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md) objects.

Each page contains up to 25 playbooks. If the response includes `@odata.nextLink`, use the entire URL to request the next page. Continue until the response no longer includes `@odata.nextLink`.

## Examples

### Request

List playbooks to find the ID of one you want to read or run.

<!-- {
  "blockType": "request",
  "name": "security_automationroot_list_playbooks"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/playbooks
```

### Response

Each item contains metadata, not the script, test script, or documentation.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbook",
  "truncated": true,
  "isCollection": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "id": "9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f",
      "displayName": "Log a sample message for an alert",
      "status": "active",
      "input": "alert",
      "createdDateTime": "2026-08-09T12:30:00Z",
      "createdBy": "operator@contoso.com",
      "lastModifiedDateTime": "2026-08-09T12:30:00Z",
      "lastModifiedBy": "operator@contoso.com"
    }
  ]
}
```
