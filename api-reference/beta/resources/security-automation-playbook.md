---
title: "playbook resource type"
description: "Represents a generated security playbook that runs automation for an alert or a case."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# playbook resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a generated security playbook that runs automation for an alert or a case.

Inherits from [entity](../resources/entity.md).

[List playbooks](../api/security-automationroot-list-playbooks.md) returns metadata only. [Get playbook](../api/security-automation-playbook-get.md) by ID to read its script, test script, and documentation. Create and update responses contain only metadata by default. To include the saved content in a write response, send `Prefer: return=representation`. Microsoft Graph acknowledges the preference with `Preference-Applied: return=representation`.

## Methods

|Method|Return type|Description|
|:---|:---|:---|
|[List playbooks](../api/security-automationroot-list-playbooks.md)|[microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md) collection|List generated playbook metadata.|
|[Create playbook](../api/security-automationroot-post-playbooks.md)|[microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md)|Create a playbook with an ID assigned by the service.|
|[Get playbook](../api/security-automation-playbook-get.md)|[microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md)|Get the metadata and content of a playbook.|
|[Create or update playbook](../api/security-automation-playbook-update.md)|[microsoft.graph.security.automation.playbook](../resources/security-automation-playbook.md)|Update a playbook or create it with a caller-specified ID.|
|[Delete playbook](../api/security-automation-playbook-delete.md)|None|Delete a playbook.|
|[Execute playbook](../api/security-automation-playbook-post-executions.md)|[microsoft.graph.security.automation.playbookExecution](../resources/security-automation-playbookexecution.md)|Start an asynchronous execution.|

## Properties

|Property|Type|Description|
|:---|:---|:---|
|createdBy|String|The identity that created the playbook. Supports `$filter` (`eq`, `ne`, `startswith`, `endswith`, `contains`, and comparisons with `null`) and `$orderby`. Read-only.|
|createdDateTime|DateTimeOffset|The date and time when the playbook was created, in UTC. Supports `$filter` (`eq`, `ne`, `gt`, `ge`, `lt`, `le`) and `$orderby`. Read-only.|
|displayName|String|The display name of the playbook. Supports `$filter` (`eq`, `ne`, `startswith`, `endswith`, `contains`) and `$orderby`.|
|documentation|String|The playbook documentation.|
|id|String|The GUID-formatted identifier of the playbook. The service assigns it on POST. For a PATCH that creates a playbook, the identifier comes from the URL. Supports `$filter` (`eq`, `ne`, `startswith`, `endswith`, `contains`) and `$orderby`. Read-only in the request body.|
|input|[microsoft.graph.security.automation.playbookInput](../resources/security-automation-playbook.md#playbookinput-values)|The kind of security resource the playbook accepts. Can't be changed after creation. Supports `$filter` (`eq`, `ne`) and `$orderby`.|
|lastModifiedBy|String|The identity that last modified the playbook. Supports `$filter` (`eq`, `ne`, `startswith`, `endswith`, `contains`, and comparisons with `null`) and `$orderby`. Read-only.|
|lastModifiedDateTime|DateTimeOffset|The date and time when the playbook was last modified, in UTC. Supports `$filter` (`eq`, `ne`, `gt`, `ge`, `lt`, `le`) and `$orderby`. Read-only.|
|script|String|The script that the playbook runs.|
|status|[microsoft.graph.security.automation.playbookStatus](../resources/security-automation-playbook.md#playbookstatus-values)|The lifecycle state of the playbook. Defaults to `inactive` on creation. Supports `$filter` (`eq`, `ne`) and `$orderby`.|
|testScript|String|The script used to test the playbook.|

### Playbook validation

- **displayName** can't be blank or exceed 200 characters after trimming leading and trailing whitespace. Use letters A–Z, digits 0–9, whitespace, hyphens, underscores, periods, commas, and parentheses.
- **script** can't be blank or exceed 1 MiB (1,048,576 bytes) when encoded as UTF-8. Define a Python `Playbook` class that inherits from `PlaybookInfrastructure` and implements `execute_playbook(self, inputEntity)` for both `alert` and `incidentCase` inputs. Don't include hardcoded credentials; the service checks for them and rejects scripts that contain them.
- An organization can store up to 100 playbooks.

### playbookInput values

|Member|Description|
|:---|:---|
|alert|A security alert.|
|incidentCase|A security case.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

### playbookStatus values

|Member|Description|
|:---|:---|
|inactive|The playbook is inactive.|
|active|The playbook is active.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

|Relationship|Type|Description|
|:---|:---|:---|
|executions|[microsoft.graph.security.automation.playbookExecution](../resources/security-automation-playbookexecution.md) collection|The executions of this playbook. You can start an execution and get it by ID, but you can't list executions.|

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.playbook",
  "keyProperty": "id"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.playbook",
  "createdBy": "String",
  "createdDateTime": "String (timestamp)",
  "displayName": "String",
  "documentation": "String",
  "id": "String (identifier)",
  "input": "String",
  "lastModifiedBy": "String",
  "lastModifiedDateTime": "String (timestamp)",
  "script": "String",
  "status": "String",
  "testScript": "String"
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
