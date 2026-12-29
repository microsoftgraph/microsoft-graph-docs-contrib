---
title: "Execute playbook"
description: "Start an asynchronous run of a generated playbook against an alert or case."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Execute playbook

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Run a [playbook](../resources/security-automation-playbook.md) against a specific alert or case. The request starts an asynchronous [execution](../resources/security-automation-playbookexecution.md). The caller must also have access to the playbook.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-playbook-post-executions-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-playbook-post-executions-permissions.md)]

`AutomationPlaybooks.ReadWriteExecutions.All` is the least-privileged permission for this API. Apps that also manage playbooks can use `AutomationPlaybooks.ReadWrite.All` instead, with either application or delegated access.

For delegated access, the signed-in user must also have read access to security data and one of the following [Microsoft Defender unified RBAC permissions](/defender-xdr/custom-permissions-details) for the applicable workload: **Playbooks (Manage)**, **Detection tuning (Manage)**, or **Execute hard actions (Manage)**.

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
POST /security/automation/playbooks/{playbookId}/executions
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`playbookId`|String|The ID of the playbook. Required.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

Supply only the `target` property. The URL identifies the playbook.

|Property|Type|Description|
|:---|:---|:---|
|target|[microsoft.graph.security.automation.playbookExecutionTarget](../resources/security-automation-playbookexecutiontarget.md)|Required. The security resource to run the playbook against. Specify both **resourceType** and a nonempty **resourceId**.|

## Response

If the request is accepted, this method returns `202 Accepted`, the execution `id`, and a `Location` header with the URL to poll. The response body doesn't include the status or result.

For a `429 Too Many Requests` or `503 Service Unavailable` response, follow the `Retry-After` header if present before retrying.

## Examples

### Request

Start the playbook for the alert identified in `target`.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbook_post_executions"
}
-->
```http
POST https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f/executions
Content-Type: application/json

{
  "target": {
    "resourceType": "alert",
    "resourceId": "da638900123456789000_100012345"
  }
}
```

### Response

`202 Accepted` confirms that the request was accepted. [Check the execution](../api/security-automation-playbookexecution-get.md) at the URL in the `Location` header to find out whether it succeeded.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbookExecution",
  "truncated": true
}
-->
```http
HTTP/1.1 202 Accepted
Location: https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f/executions/01J9SQB7HXM8K3D6N9WF4MV0TZ
Content-Type: application/json

{
  "id": "01J9SQB7HXM8K3D6N9WF4MV0TZ"
}
```
