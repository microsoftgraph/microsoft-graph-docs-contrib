---
title: "Use the Microsoft Graph security automation rules API (preview)"
description: "Learn how to automate responses to security alerts and cases by using security automation rules in Microsoft Graph."
author: "idansabov"
ms.date: 11/04/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: conceptualPageType
---

# Use the Microsoft Graph security automation rules API (preview)

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

## Why use rules?

Use Microsoft Graph security automation rules to respond consistently when an alert is created or a case is created or updated. For example, run a triage playbook for a high-severity alert, or give analysts a standard set of investigation tasks when a case opens.

## Alert and case examples

|Reader's question|Alert example|Case example|
|:---|:---|:---|
|When should the rule run?|When an alert is created.|When a case is created.|
|What should match?|The alert has high severity.|The case is an incident case. No extra filter is needed.|
|Where does it apply?|Alerts in the selected workspace.|Incident cases. Don't copy the alert rule's workspace scope.|
|What should happen?|Run the triage playbook.|Add **Review related alerts** and **Record initial findings**.|
|What should I notice?|The severity check determines whether the playbook runs.|One task-creation action adds both tasks.|

### Start a triage playbook for a high-severity alert

This example connects an existing triage playbook to alerts in one workspace. The rule decides when to start it; the playbook defines what happens next.

**Before you begin:** Get the ID of the workspace you want the rule to monitor. If the Playbooks API is available in your tenant, call `GET /beta/security/automation/playbooks` to find your generated triage playbook. Check that its `input` is `alert`, and copy its `id` into `playbookId`. Replace the sample workspace ID with your workspace ID. If you don't have a compatible playbook, try [adding investigation tasks when an incident case opens](#add-two-investigation-tasks-when-an-incident-case-opens) instead.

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
    "property": "alertSeverity",
    "operator": "is",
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

The request saves the rule. A later high-severity alert in that workspace starts the triage playbook; an alert that doesn't match the severity check doesn't start it.

### Add two investigation tasks when an incident case opens

Select the incident case type explicitly. Leave `scopes` empty because this is a case rule.

```http
POST https://graph.microsoft.com/beta/security/automation/rules
Content-Type: application/json

{
  "displayName": "Add initial investigation tasks to incident cases",
  "trigger": {
    "isEnabled": true,
    "triggersOn": "case",
    "triggersWhen": "created"
  },
  "conditions": {
    "@odata.type": "#microsoft.graph.security.automation.propertyCondition",
    "property": "caseType",
    "operator": "is",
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
        },
        {
          "displayName": "Record initial findings",
          "priority": "high",
          "status": "new"
        }
      ]
    }
  },
  "scopes": []
}
```

The request saves the rule. When an incident case opens later, one action adds both tasks to that case.

## How a rule works

A [rule](../resources/security-automation-rule.md) starts with an event. Its conditions determine whether to run the configured action.

|Element|Description|
|:---|:---|
|Display name|Identifies the rule to security operations users.|
|Trigger|Defines whether the rule is enabled and which event it responds to: alert creation, case creation, or case update. A trigger can also include an expiration date and time.|
|Conditions|Controls whether the action runs. An alert rule can omit conditions. A case rule must select the case type, even if it has no other filters.|
|Action|Defines one action and its action-specific request payload.|
|Scopes|Identifies the resources to which the rule applies. For alert rules, provide globally unique identifiers (GUIDs) for distinct workspaces, or an empty collection for tenant-wide scope when the caller has tenant-wide authorization. Case rules use an empty collection.|
|Service-managed metadata|Includes the rule identifier, tenant identifier, creation and modification information, and ETag. These properties are read-only.|

### Choose an action

Each [ruleAction](../resources/security-automation-ruleaction.md) configures one action type. Several checks can determine whether it runs, and the action can update several fields or add several tasks. Updating a case and adding tasks are distinct action types; a single rule can't sequence them. Set **actionType** to match the concrete `@odata.type` of **actionRequestPayload**.

|Action type|Request payload|Result|
|:---|:---|:---|
|`runPlaybook`|[runPlaybookActionPayload](../resources/security-automation-runplaybookactionpayload.md)|Starts a security orchestration, automation, and response (SOAR) playbook.|
|`updateAlert`|[updateAlertActionPayload](../resources/security-automation-updatealertactionpayload.md)|Changes the matching alert's status, classification, and determination.|
|`sendCaseEmail`|[sendCaseEmailActionPayload](../resources/security-automation-sendcaseemailactionpayload.md)|Notifies the response team about the matching case.|
|`updateCase`|[updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md)|Sets case fields, such as the priority and assignee on a default case.|
|`createCaseTasks`|[createCaseTasksActionPayload](../resources/security-automation-createcasetasksactionpayload.md)|Adds one or more investigation tasks to the matching case.|

To use `runPlaybook` in an incident case rule, choose a playbook with `input` set to `incidentCase`.

## Create your first rule

1. Make sure your app has `AutomationRules.ReadWrite.All` and that the caller has product authorization for the resources the rule targets. See [Permissions](#permissions).
1. Choose the [alert or case request](#alert-and-case-examples). For the alert request, substitute the workspace and playbook IDs. For the case request, keep the case-type condition and the empty scopes.
1. Send the [create request](../api/security-automationroot-post-rules.md). A `201 Created` response means the rule definition was saved. Use the returned rule ID to [get the rule](../api/security-automation-rule-get.md).

## Manage rules

|Task|Method|
|:---|:---|
|Find rules defined for the tenant|[List security automation rules](../api/security-automationroot-list-rules.md)|
|Inspect one rule's definition|[Get a security automation rule](../api/security-automation-rule-get.md)|
|Add a rule with a service-generated identifier|[Create a security automation rule](../api/security-automationroot-post-rules.md)|
|Edit a rule or create one with an identifier you choose|[Create or update a security automation rule](../api/security-automation-rule-update.md)|
|Remove a rule|[Delete a security automation rule](../api/security-automation-rule-delete.md)|

## Choose a condition

|What do you want to check?|Example|Condition type|
|:---|:---|:---|
|Does a field have this value?|Is the alert severity high?|[Basic property condition](../resources/security-automation-propertycondition.md)|
|Does a list contain a value?|Does the incident case's tag list include **Escalated**? If your tenant has that tag, use `isAnyOf` with `caseIncidentTags`.|[Array condition](../resources/security-automation-propertyarraycondition.md)|
|Do several checks need to match?|Is the alert high severity **and** from Microsoft Defender for Endpoint? Use `and` when both checks must match, or `or` when either check is enough.|[Grouped condition](../resources/security-automation-groupcondition.md)|
|Did something change?|"Did the priority change to High?" checks a transition on a default case; "Is the priority High?" checks the current value. For tags, "Was a tag added?" checks for any addition, not for whether **Escalated** is present.|[Changed property condition](../resources/security-automation-propertychangedcondition.md) or [changed array condition](../resources/security-automation-propertyarraychangedcondition.md)|
|Which value inside a field should I check?|Check the current value of a case custom field, or check whether it changed to a specific value.|[Dynamic condition](../resources/security-automation-propertydynamiccondition.md) or [changed dynamic condition](../resources/security-automation-propertydynamicchangedcondition.md)|

See [Supported properties and operators for security automation rule conditions](../resources/security-automation-rule-condition-reference.md) before choosing a property. Set `@odata.type` on every condition, including nested conditions. A tree can contain at most 50 nodes and have a maximum depth of 3. Comparison values must be nonblank. Date comparisons with `isBefore` or `isAfter` require one valid timestamp.

### Advanced: dynamic conditions

Suppose your case type has a text field called **Review decision**. Get the field ID for the selected case type by using [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md). Set `property` to `caseCustomField`. In `propertyPath`, replace the sample ID in `11111111-2222-4333-8444-555555555555.value` with your field ID. The path selects that field's value, not its name or the entire set of custom fields.

Use `propertyDynamicCondition` with `contains` to check whether the current value contains **Approved**. Use `propertyDynamicChangedCondition` with `changedTo` to check whether the value changed to **Approved**.

## Scope and limitations

Use this API to create and manage rule definitions. It doesn't show when a rule ran or whether it succeeded.

### Permissions

|Operation|Least privileged delegated permission|Least privileged application permission|
|:---|:---|:---|
|Read rules|`AutomationRules.Read.All`|`AutomationRules.Read.All`|
|Create, update, or delete rules|`AutomationRules.ReadWrite.All`|`AutomationRules.ReadWrite.All`|

Delegated permissions are supported only for work or school accounts. Personal Microsoft accounts aren't supported. Microsoft Graph consent doesn't replace product authorization for the resource scopes targeted by a rule. For more information, see the [Microsoft Graph permissions reference](/graph/permissions-reference).
