---
title: "Create or update playbook"
description: "Update a generated playbook or create it with the ID in the URL if it doesn't already exist."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Create or update playbook

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update a generated [playbook](../resources/security-automation-playbook.md) or create it with the ID in the URL if it doesn't already exist.

You don't need to send `Prefer: create-if-missing` to create a playbook with `PATCH`.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-playbook-update-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-playbook-update-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
PATCH /security/automation/playbooks/{playbookId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`playbookId`|String|The GUID-formatted ID of the playbook. Required.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|
|Prefer|`return=representation`. Includes the saved script, test script, and documentation in the response. Optional.|

## Request body

For an existing playbook, supply only the writable properties that you want to change. Omitted properties and properties set to `null` keep their values, except that `input: null` is rejected. You can set `input` only when creating a playbook. Use an empty string to clear `documentation` or `testScript`. An empty or whitespace-only `script` and an empty update body (`{}`) are rejected.

To create a playbook, supply `displayName`, `input`, and `script`. See [Playbook validation](../resources/security-automation-playbook.md#playbook-validation) for display name and script constraints and the organization limit. Don't send `id` or the read-only audit properties in the request body.

|Property|Type|Description|
|:---|:---|:---|
|displayName|String|The display name of the playbook.|
|documentation|String|The documentation for the playbook.|
|input|[microsoft.graph.security.automation.playbookInput](../resources/security-automation-playbook.md#playbookinput-values)|The kind of security resource the playbook accepts.|
|script|String|The script that the playbook runs.|
|status|[microsoft.graph.security.automation.playbookStatus](../resources/security-automation-playbook.md#playbookstatus-values)|The lifecycle state of the playbook. If omitted when creating a playbook, the new playbook is `inactive`.|
|testScript|String|The script used to test the playbook.|

## Response

If successful, updating returns `200 OK` and creating returns `201 Created` with a `Location` header. By default, both responses contain only the [microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md) metadata. If you send `Prefer: return=representation`, the response also includes the saved `script`, `testScript`, and `documentation` and returns `Preference-Applied: return=representation`.

If another playbook already has the requested display name, the request returns `409 Conflict`.

## Examples

### Example 1: Rename a playbook without changing its script

#### Request

Send only the new `displayName`.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbook_update_1"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/playbooks/9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f
Content-Type: application/json

{
  "displayName": "Log a fixed message for an alert"
}
```

#### Response

The response shows the new display name. The existing script and input type stay the same.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbook",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "9f1c8a52-6d2e-4d0b-8f1a-9e2b7c3d4e5f",
  "displayName": "Log a fixed message for an alert",
  "status": "active",
  "input": "alert",
  "createdDateTime": "2026-08-09T12:30:00Z",
  "createdBy": "operator@contoso.com",
  "lastModifiedDateTime": "2026-08-09T12:30:00Z",
  "lastModifiedBy": "operator@contoso.com"
}
```

### Example 2: Create a playbook with an ID you choose

#### Request

Put the GUID you choose in the URL and supply the properties required to create a playbook. This script logs a fixed message without analyzing the alert.

<!-- {
  "blockType": "request",
  "name": "security_automation_playbook_update_2"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/playbooks/3be27bea-5534-4649-b53e-fd313f47608a
Content-Type: application/json

{
  "displayName": "Log a sample message for an alert with a custom ID",
  "input": "alert",
  "script": "from main import PlaybookInfrastructure\n\nclass Playbook(PlaybookInfrastructure):\n    def execute_playbook(self, inputEntity) -> None:\n        print(\"Example playbook ran\")"
}
```

#### Response

`201 Created` and the `Location` header confirm that Microsoft Graph saved a new playbook with the requested ID. Because the request didn't specify `status`, the new playbook is `inactive`.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.playbook",
  "truncated": true
}
-->
```http
HTTP/1.1 201 Created
Location: https://graph.microsoft.com/beta/security/automation/playbooks/3be27bea-5534-4649-b53e-fd313f47608a
Content-Type: application/json

{
  "id": "3be27bea-5534-4649-b53e-fd313f47608a",
  "displayName": "Log a sample message for an alert with a custom ID",
  "status": "inactive",
  "input": "alert",
  "createdDateTime": "2026-08-09T12:30:00Z",
  "createdBy": "operator@contoso.com",
  "lastModifiedDateTime": "2026-08-09T12:30:00Z",
  "lastModifiedBy": "operator@contoso.com"
}
```
