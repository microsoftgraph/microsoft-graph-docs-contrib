---
title: "Create rule"
description: "Create a security automation rule."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Create rule

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Create a [security automation rule](../resources/security-automation-rule.md) to respond to matching alert or case events. The service generates the rule identifier. See the [alert and case examples](../resources/security-automation-rules-overview.md#alert-and-case-examples) to choose a starting point.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automationroot-post-rules-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automationroot-post-rules-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
POST /security/automation/rules
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|
|Prefer|Optional. Use `return=representation` to request the persisted rule representation.|

## Request body

In the request body, supply a JSON representation of a [rule](../resources/security-automation-rule.md) object. The following table lists the properties that you can specify.

|Property|Type|Description|
|:---|:---|:---|
|action|[microsoft.graph.security.automation.ruleAction](../resources/security-automation-ruleaction.md)|The action to run. Required.|
|conditions|[microsoft.graph.security.automation.ruleCondition](../resources/security-automation-rulecondition.md)|The condition tree evaluated before the action runs. Required for case rules, which must select the case type. Optional for alert rules. For condition inputs, see [Values by property](../resources/security-automation-propertycondition.md#values-by-property).|
|displayName|String|The display name of the rule. Required.|
|scopes|String collection|The resource scope identifiers to which the rule applies. For an alert trigger, provide globally unique identifiers (GUIDs) for distinct workspaces, or an empty collection for tenant-wide scope when the caller has tenant-wide authorization. For a case trigger, provide an empty collection. Required.|
|trigger|[microsoft.graph.security.automation.ruleTrigger](../resources/security-automation-ruletrigger.md)|The resource and event that cause the rule to run. Required.|

## Response

If successful, this method returns a `201 Created` response code, `Location` and `ETag` response headers, and a [rule](../resources/security-automation-rule.md) object in the response body. If the **Prefer** header is honored, the response also includes `Preference-Applied`.

## Examples

### Request

Create a rule that starts a triage playbook when a high-severity alert is created in the selected workspace. Replace the sample workspace and playbook IDs with yours. The playbook must accept `Alert` input.

<!-- {
  "blockType": "request",
  "name": "security_automation_create_rule"
}
-->
```http
POST https://graph.microsoft.com/beta/security/automation/rules
Content-Type: application/json

{
  "displayName": "Run triage playbook on high-severity alerts",
  "trigger": {
    "isEnabled": true,
    "triggersOn": "alert",
    "triggersWhen": "created"
  },
  "conditions": {
    "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
    "operator": "is",
    "property": "alertSeverity",
    "propertyValues": [
      "High"
    ]
  },
  "action": {
    "actionProviderType": "microsoft",
    "actionType": "runPlaybook",
    "actionRequestPayload": {
      "@odata.type": "#microsoft.graph.security.automation.runPlaybookActionPayload",
      "playbookId": "22222222-2222-2222-2222-222222222222"
    }
  },
  "scopes": [
    "11111111-1111-1111-1111-111111111111"
  ]
}
```

### Response

The response contains the saved rule's identifier. It doesn't indicate that a playbook ran; the rule waits for a matching alert.

> **Note:** The response object shown here is shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.automation.rule"
}
-->
```http
HTTP/1.1 201 Created
Location: https://graph.microsoft.com/beta/security/automation/rules/a1b2c3d400054f009abc000000000005
Content-Type: application/json
ETag: "670269cb-0000-0200-0000-6ae349c60000"

{
  "id": "a1b2c3d400054f009abc000000000005",
  "displayName": "Run triage playbook on high-severity alerts",
  "eTag": "\"670269cb-0000-0200-0000-6ae349c60000\""
}
```
