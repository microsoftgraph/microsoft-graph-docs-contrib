---
title: "runPlaybookActionPayload resource type"
description: "Identifies the playbook to start when a security automation rule runs."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# runPlaybookActionPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this payload to start a security orchestration, automation, and response (SOAR) playbook for a matching resource. Unlike an update-alert action, this action starts a workflow rather than directly changing the alert.

Set the [rule action's](../resources/security-automation-ruleaction.md) **actionType** to `runPlaybook` and use this type in **actionRequestPayload**. Choose a playbook from your tenant with `input` set to `alert` for an alert rule or `incidentCase` for an incident case rule.

If the Playbooks API is available in your tenant, call `GET /beta/security/automation/playbooks` to find a generated security playbook. This endpoint doesn't list Azure Logic Apps playbooks. Check the playbook's `input` and copy its `id` into `playbookId`. See [Start a triage playbook for a high-severity alert](../resources/security-automation-rules-overview.md#start-a-triage-playbook-for-a-high-severity-alert).

Inherits from [microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|playbookId|String|The nonblank globally unique identifier (GUID) of the playbook to run. The maximum length is 200 characters.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.runPlaybookActionPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.runPlaybookActionPayload",
  "playbookId": "String"
}
```
