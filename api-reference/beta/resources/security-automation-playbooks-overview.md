---
title: "Use the Microsoft Graph security automation playbooks API (preview)"
description: "Manage generated security playbooks and run them against alerts or cases."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: conceptualPageType
---

# Use the Microsoft Graph security automation playbooks API (preview)

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

This API supports only generated security playbooks. It doesn't support Azure Logic Apps playbooks.

Run a triage playbook for a high-severity alert, or create a reusable playbook for a standard case investigation. A [playbook](../resources/security-automation-playbook.md) stores the script and the kind of security resource it accepts. An [execution](../resources/security-automation-playbookexecution.md) tracks one run of that script against a specific alert or case.

To run a playbook now, choose a specific alert or case. To start a playbook automatically when an event matches your conditions, use a security automation rule.

## Run a triage playbook for an alert

Use [List playbooks](../api/security-automationroot-list-playbooks.md) to find your triage playbook with `input` set to `alert`. Put its `id` in the request URL and the ID of the alert you want to triage in `target.resourceId`. The request identifies the alert, not a severity condition.

To start an execution, use `AutomationPlaybooks.ReadWriteExecutions.All`, the least-privileged permission for this operation. If your app also manages playbooks, it can use `AutomationPlaybooks.ReadWrite.All` to start and read executions. Both permissions support application and delegated access. With delegated access, the signed-in user must also meet the Microsoft Defender unified RBAC requirements described in [Execute playbook](../api/security-automation-playbook-post-executions.md).

```http
POST https://graph.microsoft.com/beta/security/automation/playbooks/{playbookId}/executions
Content-Type: application/json

{
  "target": {
    "resourceType": "alert",
    "resourceId": "{alertId}"
  }
}
```

`202 Accepted` means the request was accepted, not that the playbook succeeded. Send a `GET` request to the URL in the `Location` response header, which has the following form:

```http
GET https://graph.microsoft.com/beta/security/automation/playbooks/{playbookId}/executions/{playbookExecutionId}
```

In the response, `running` means the playbook is still running; `succeeded` means it finished successfully.

To see execution metadata, add `$select=status,result` to the GET request. The `result` property is `null` if it isn't available yet and doesn't contain the script output. See [Execute playbook](../api/security-automation-playbook-post-executions.md) and [Get playbookExecution](../api/security-automation-playbookexecution-get.md) for the full requests and responses.

## Create a reusable playbook for incident cases

Set `input` to `incidentCase` when you create the playbook. You can't change the input type later. This example uses a minimal script to show how to save a case playbook; replace it with your investigation logic before using it.

```http
POST https://graph.microsoft.com/beta/security/automation/playbooks
Content-Type: application/json

{
  "displayName": "Start a standard case investigation",
  "input": "incidentCase",
  "script": "from main import PlaybookInfrastructure\n\nclass Playbook(PlaybookInfrastructure):\n    def execute_playbook(self, inputEntity) -> None:\n        print(\"Case investigation example\")",
  "status": "active"
}
```

`201 Created` means Microsoft Graph saved the playbook and returned its ID. It doesn't mean the script ran or a case changed. See [Create a playbook](../api/security-automationroot-post-playbooks.md) for the full response.

When you're ready to [start an execution](../api/security-automation-playbook-post-executions.md), use the saved playbook ID in the execution request URL. You set the playbook's `input` to `incidentCase` when you saved it; to run it against a specific case, set `target.resourceType` to `case`:

```json
{
  "target": { "resourceType": "case", "resourceId": "{caseId}" }
}
```

## Manage playbooks

- [List playbooks](../api/security-automationroot-list-playbooks.md) to find a playbook by its metadata. [Get a playbook](../api/security-automation-playbook-get.md) by ID to read its script, test script, or documentation.
- [Create or update a playbook](../api/security-automation-playbook-update.md) to make a small edit, such as a rename, or create a playbook with an ID you choose.
- [Delete a playbook](../api/security-automation-playbook-delete.md) to prevent new executions.

## Scope and limitations

Deleting a playbook doesn't change the URL of a previously created execution that is still retained. You can get that execution by ID while it's retained.

## Related content

- [Microsoft Graph security API overview](../resources/security-api-overview.md)
