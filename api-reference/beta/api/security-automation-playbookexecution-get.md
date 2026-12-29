---
title: "Get playbookExecution"
description: "Get the status of a playbook execution and optionally retrieve its result metadata."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Get playbookExecution

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Check whether a playbook is still running or has finished. Use the [execution](../resources/security-automation-playbookexecution.md) URL from the `Location` header returned when you start the playbook. Retained executions remain readable at the same URL after the parent playbook is deleted.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-playbookexecution-get-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-playbookexecution-get-permissions.md)]

`AutomationPlaybooks.ReadExecutions.All` is the least-privileged permission for this API. Apps that also manage playbooks can use `AutomationPlaybooks.ReadWrite.All` with either application or delegated access.

For delegated access, the signed-in user must also have read access to security data in Microsoft Defender. A manage permission in [Microsoft Defender unified RBAC](/defender-xdr/custom-permissions-details) isn't required to read an execution.

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/automation/playbooks/{playbookId}/executions/{playbookExecutionId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`playbookId`|String|The ID of the playbook. Required.|
|`playbookExecutionId`|String|The Graph execution ID returned when the execution starts. Required. Don't use `result.executionId` in this path.|

## Optional query parameters

This method supports `$select`. The response always includes `id`. To retrieve `result`, name it explicitly in `$select`. If the result isn't available yet, its value is `null`. This method doesn't support `$expand`.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns `200 OK` and the [microsoft.graph.security.automation.playbookExecution](../resources/security-automation-playbookexecution.md). `200 OK` means the status request succeeded, not that the playbook succeeded. If `status` is `failed`, check `error.code` and `error.message` for failure details.

For a `429 Too Many Requests` or `503 Service Unavailable` response, follow the `Retry-After` header if present before retrying.

## Examples

### Example 1: Check whether a playbook is still running

#### Request

Get the execution by using the URL returned when you started it.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbookexecution_get_1"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f/executions/01J9SQB7HXM8K3D6N9WF4MV0TZ
```

#### Response

The `running` status means the playbook hasn't finished.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbookExecution",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "01J9SQB7HXM8K3D6N9WF4MV0TZ",
  "target": {
    "resourceType": "alert",
    "resourceId": "da638900123456789000_100012345"
  },
  "status": "running",
  "createdDateTime": "2026-08-09T12:30:00Z",
  "lastModifiedDateTime": "2026-08-09T12:30:03Z"
}
```

### Example 2: Get execution metadata

#### Request

Use `$select` to ask for both `status` and `result`.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbookexecution_get_2"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f/executions/01J9SQB7HXM8K3D6N9WF4MV0TZ?$select=status,result
```

#### Response

The `succeeded` status means the playbook finished successfully. The `result` property contains execution metadata, not script output. Use the top-level `id` (`01J9SQB7HXM8K3D6N9WF4MV0TZ`) to get the Graph execution again. The `result.executionId` (`run-3ed312e5`) identifies the underlying run, not the Graph resource.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbookExecution",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "01J9SQB7HXM8K3D6N9WF4MV0TZ",
  "status": "succeeded",
  "result": {
    "executionId": "run-3ed312e5",
    "playbookName": "Log a sample message for an alert"
  }
}
```

### Example 3: Check why an execution failed

#### Request

Get the execution by its Graph execution ID.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbookexecution_get_3"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f/executions/01J5XQG8QF4M9DKP8G84GZJX3A
```

#### Response

Microsoft Graph returns `200 OK` because it read the execution. The `failed` status means the playbook didn't finish successfully. Use `error.code` for programmatic handling and `error.message` to understand the failure.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbookExecution",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "01J5XQG8QF4M9DKP8G84GZJX3A",
  "status": "failed",
  "createdDateTime": "2026-08-09T12:30:00Z",
  "lastModifiedDateTime": "2026-08-09T12:31:10Z",
  "error": {
    "code": "playbookExecutionFailed",
    "message": "The playbook could not be completed."
  }
}
```
