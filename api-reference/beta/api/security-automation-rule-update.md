---
title: "Upsert rule"
description: "Create or update a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Upsert rule

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Change an existing [security automation rule](../resources/security-automation-rule.md), or create one with an identifier you choose. To create a rule, use a new globally unique identifier (GUID) in 32-character or hyphenated format.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-rule-update-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-rule-update-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
PATCH /security/automation/rules/{automationRuleId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|automationRuleId|String|The unique identifier of the rule. Required. For creation, use a GUID in 32-character or hyphenated format.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|
|If-Match|Optional. For a conditional update, send the HTTP `ETag` value returned by Graph unchanged. A stale tag returns `412 Precondition Failed`. Use `*` to require that the rule already exists.|
|If-None-Match|Optional. Use `*` to require creation of a new rule. The request fails if the rule already exists. Don't supply this header together with **If-Match**.|
|Prefer|Optional. Use `return=representation` to request the persisted rule representation.|

## Request body

For an existing rule, supply only the writable properties that you want to change. Omitted properties retain their stored values, explicit `null` clears nullable properties, and supplied collections replace stored collections. If you change a polymorphic `@odata.type`, supply the complete replacement object. To create a rule, supply **action**, **displayName**, **scopes**, and **trigger**. For a case rule, the resulting definition must include a case-type condition.

|Property|Type|Description|
|:---|:---|:---|
|action|[microsoft.graph.security.automation.ruleAction](../resources/security-automation-ruleaction.md)|The action to run.|
|conditions|[microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md)|The condition tree evaluated before the action runs. For condition inputs, see [Values by property](../resources/security-automation-propertycondition.md#values-by-property).|
|displayName|String|The display name of the rule.|
|scopes|String collection|The resource scope identifiers to which the rule applies. For an alert trigger, provide unique workspace GUIDs, or an empty collection for tenant-wide scope when the caller has tenant-wide authorization. For a case trigger, provide an empty collection.|
|trigger|[microsoft.graph.security.automation.ruleTrigger](../resources/security-automation-ruletrigger.md)|The resource and event that cause the rule to run.|

## Response

If an existing rule is updated, this method returns a `200 OK` response code, an `ETag` response header, and the updated [rule](../resources/security-automation-rule.md) object.

If a new rule is created, this method returns a `201 Created` response code, `Location` and `ETag` response headers, and the created [rule](../resources/security-automation-rule.md) object. If the **Prefer** header is honored, the response also includes `Preference-Applied`.

## Examples

### Example 1: Rename an existing rule

#### Request

Rename a rule without changing what it does. Replace the sample rule ID and **If-Match** value with your rule ID and the current HTTP `ETag` value from [Get rule](../api/security-automation-rule-get.md).

<!-- {
  "blockType": "request",
  "name": "security_automation_update_rule"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/rules/a1b2c3d400054f009abc000000000005
Content-Type: application/json
If-Match: W/"670269cb-0000-0200-0000-6ae349c60000"

{
  "displayName": "Start high-severity alert triage"
}
```

#### Response

The display name changes, but the existing trigger, conditions, action, and scopes stay the same. Use the returned ETag if you make another conditional edit.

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
ETag: "670269cb-0000-0200-0000-6ae349c60001"

{
  "id": "a1b2c3d400054f009abc000000000005",
  "displayName": "Start high-severity alert triage",
  "eTag": "\"670269cb-0000-0200-0000-6ae349c60001\""
}
```

### Example 2: Create a rule with an identifier you choose

#### Request

Use a new GUID in the URL and **If-None-Match** set to `*` so the request can't overwrite an existing rule. This rule adds a task when an incident case opens.

<!-- {
  "blockType": "request",
  "name": "security_automation_create_rule_with_id"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/rules/6db665e6-8294-47ee-ab0e-2036403cd730
Content-Type: application/json
If-None-Match: *

{
  "displayName": "Add a review task to new incident cases",
  "trigger": {
    "isEnabled": true,
    "triggersOn": "case",
    "triggersWhen": "created"
  },
  "conditions": {
    "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
    "operator": "is",
    "property": "caseType",
    "propertyValues": ["Incident"]
  },
  "action": {
    "actionProviderType": "microsoft",
    "actionType": "createCaseTasks",
    "actionRequestPayload": {
      "@odata.type": "#microsoft.graph.security.automation.createCaseTasksActionPayload",
      "tasks": [
        {
          "displayName": "Review related alerts",
          "priority": "high",
          "status": "new"
        }
      ]
    }
  },
  "scopes": []
}
```

#### Response

The saved rule uses the same identifier as the request URL. The task is added when a later case matches, not when you create the rule.

> **Note:** The response object shown here is shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.automation.rule"
}
-->
```http
HTTP/1.1 201 Created
Location: https://graph.microsoft.com/beta/security/automation/rules/6db665e6-8294-47ee-ab0e-2036403cd730
Content-Type: application/json
ETag: "670269cb-0000-0200-0000-6ae349c60002"

{
  "id": "6db665e6-8294-47ee-ab0e-2036403cd730",
  "displayName": "Add a review task to new incident cases",
  "eTag": "\"670269cb-0000-0200-0000-6ae349c60002\""
}
```
