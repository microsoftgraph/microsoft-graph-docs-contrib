---
title: "Use the Microsoft Graph security automation APIs (preview)"
description: "Choose a security automation API to respond to alerts and cases, run investigations, or connect to external services."
author: "idansabov"
ms.date: 12/29/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: conceptualPageType
---

# Use the Microsoft Graph security automation APIs (preview)

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use the Microsoft Graph security automation APIs to automate responses to alerts and cases, run investigations, and connect to external services.

For example, to investigate high-severity alerts automatically, create a rule that starts a triage playbook when an alert meets your conditions. To run the same investigation on a specific alert, execute the playbook directly. If your team uses an external ticketing system, configure an integration to connect to it.

## Choose an API

|If you want to...|Start with|
|:---|:---|
|Define what happens when an alert is created or a case is created or updated.|[Rules overview](../resources/security-automation-rules-overview.md)|
|Manage generated playbooks that run investigation scripts against alerts or cases.|[Playbooks overview](../resources/security-automation-playbooks-overview.md)|
|Run a playbook and check the status of that run.|[Execute a playbook](../api/security-automation-playbook-post-executions.md) and [get a playbook execution](../api/security-automation-playbookexecution-get.md)|
|Configure a connection and authentication for an external service.|[Integrations overview](../resources/security-automation-integrations-overview.md)|

## Explore your existing automation

To see what your tenant already has, run one of the following requests in [Graph Explorer](https://developer.microsoft.com/graph/graph-explorer). Check the permissions and role requirements for the operation before you run it.

|Operation|HTTP request|
|:---|:---|
|[List rules](../api/security-automationroot-list-rules.md)|`GET https://graph.microsoft.com/beta/security/automation/rules`|
|[List playbooks](../api/security-automationroot-list-playbooks.md)|`GET https://graph.microsoft.com/beta/security/automation/playbooks`|
|[List integrations](../api/security-automationroot-list-integrations.md)|`GET https://graph.microsoft.com/beta/security/automation/integrations`|

These collections share the same [automation root](../resources/security-automationroot.md). A [playbook execution](../resources/security-automation-playbookexecution.md) belongs to a specific playbook and represents one run of that playbook.
