---
title: "Delete playbook"
description: "Delete a generated playbook."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Delete playbook

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Delete a generated [playbook](../resources/security-automation-playbook.md). You can't start new executions for a deleted playbook. Existing executions remain readable for as long as they're retained.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-playbook-delete-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-playbook-delete-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
DELETE /security/automation/playbooks/{playbookId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`playbookId`|String|The ID of the playbook. Required.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns `204 No Content`.

If the playbook has an active editing session, the request returns `409 Conflict`. End the editing session before retrying the delete.

## Examples

### Request

The following example shows a request.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbook_delete"
}
-->
```http
DELETE https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f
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
