---
title: "Get rule"
description: "Get a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Get rule

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Inspect a [security automation rule](../resources/security-automation-rule.md) to see what event it responds to and what action it runs.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-rule-get-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-rule-get-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /security/automation/rules/{automationRuleId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|automationRuleId|String|The unique identifier of the rule. Required.|

## Optional query parameters

This method supports only the `$select` [OData query parameter](/graph/query-parameters), and only for top-level properties.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code, an `ETag` response header, and a [rule](../resources/security-automation-rule.md) object in the response body.

## Examples

### Request

Get the rule that starts triage for high-severity alerts.

<!-- {
  "blockType": "request",
  "name": "security_automation_get_rule"
}
-->
```http
GET https://graph.microsoft.com/beta/security/automation/rules/a1b2c3d400054f009abc000000000005
```

### Response

The response describes the saved playbook rule, not its run history. For a conditional update or delete, copy the HTTP `ETag` header value unchanged into `If-Match`.

> **Note:** The response object shown here is shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.automation.rule"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json
ETag: W/"670269cb-0000-0200-0000-6ae349c60000"

{
  "id": "a1b2c3d400054f009abc000000000005",
  "displayName": "Run triage playbook on high-severity alerts",
  "eTag": "\"670269cb-0000-0200-0000-6ae349c60000\"",
  "trigger": {
    "isEnabled": true,
    "triggersOn": "alert",
    "triggersWhen": "created"
  },
  "conditions": {
    "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
    "operator": "is",
    "property": "alertSeverity",
    "propertyValues": ["High"]
  },
  "action": {
    "actionProviderType": "microsoft",
    "actionType": "runPlaybook",
    "actionRequestPayload": {
      "@odata.type": "#microsoft.graph.security.automation.runPlaybookActionPayload",
      "playbookId": "22222222-2222-2222-2222-222222222222"
    }
  },
  "scopes": ["11111111-1111-1111-1111-111111111111"]
}
```
