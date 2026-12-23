---
title: "Delete rule"
description: "Delete a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Delete rule

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Remove a [security automation rule](../resources/security-automation-rule.md) that you no longer want to run.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-rule-delete-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-rule-delete-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
DELETE /security/automation/rules/{automationRuleId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|automationRuleId|String|The unique identifier of the rule. Required.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|If-Match|Required. To delete a specific version, send the HTTP `ETag` value returned by Graph unchanged. Use `*` to delete the rule without checking its version.|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `204 No Content` response code. If the rule doesn't exist, the method returns `404 Not Found`. If you omit **If-Match** for an existing rule, the method returns `428 Precondition Required`. If you supply a specific ETag and it doesn't match the current version, the method returns `412 Precondition Failed`.

## Examples

### Request

Delete a rule using its ID and the current HTTP `ETag` value from [Get rule](../api/security-automation-rule-get.md).

<!-- {
  "blockType": "request",
  "name": "security_automation_delete_rule"
}
-->
```http
DELETE https://graph.microsoft.com/beta/security/automation/rules/a1b2c3d400054f009abc000000000005
If-Match: W/"670269cb-0000-0200-0000-6ae349c60000"
```

### Response

The service confirms deletion with `204 No Content` and no response body.

<!-- {
  "blockType": "response"
}
-->
```http
HTTP/1.1 204 No Content
```
