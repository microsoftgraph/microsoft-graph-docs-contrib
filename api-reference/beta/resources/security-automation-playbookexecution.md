---
title: "playbookExecution resource type"
description: "Represents an asynchronous execution of a generated [playbook](../resources/security-automation-playbook.md) against a security alert or case."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# playbookExecution resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents an asynchronous execution of a generated [playbook](../resources/security-automation-playbook.md) against a security alert or case.

Each execution belongs to the playbook identified by `playbookId` in the request URL.

Inherits from [entity](../resources/entity.md).

## Methods

|Method|Return type|Description|
|:---|:---|:---|
|[Get playbook execution](../api/security-automation-playbookexecution-get.md)|[microsoft.graph.security.automation.playbookExecution](../resources/security-automation-playbookexecution.md)|Get the status of an execution by ID and optionally retrieve its result metadata.|

## Properties

|Property|Type|Description|
|:---|:---|:---|
|createdDateTime|DateTimeOffset|The date and time when the execution was created, in UTC. Read-only.|
|error|[microsoft.graph.security.automation.playbookExecutionError](../resources/security-automation-playbookexecutionerror.md)|Failure details returned when the status is `failed`. This value isn't an HTTP error response. Read-only.|
|id|String|The identifier assigned by the service. It's returned on creation and always included when you read an execution. Read-only.|
|lastModifiedDateTime|DateTimeOffset|The date and time when the execution was last modified, in UTC. Read-only.|
|result|[microsoft.graph.security.automation.playbookExecutionResult](../resources/security-automation-playbookexecutionresult.md)|Execution metadata. Returned only when explicitly included in `$select`. If selected before it's available, the value is `null`. Read-only.|
|status|[microsoft.graph.security.automation.playbookExecutionStatus](../resources/security-automation-playbookexecution.md#playbookexecutionstatus-values)|The current state of the execution. Read-only.|
|target|[microsoft.graph.security.automation.playbookExecutionTarget](../resources/security-automation-playbookexecutiontarget.md)|The security resource on which the playbook runs.|

### playbookExecutionStatus values

|Member|Description|
|:---|:---|
|notStarted|The execution hasn't started.|
|running|The execution is in progress.|
|succeeded|The execution completed successfully.|
|failed|The execution failed.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.playbookExecution",
  "keyProperty": "id"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.playbookExecution",
  "createdDateTime": "String (timestamp)",
  "error": {
    "@odata.type": "#microsoft.graph.security.automation.playbookExecutionError"
  },
  "id": "String (identifier)",
  "lastModifiedDateTime": "String (timestamp)",
  "result": {
    "@odata.type": "#microsoft.graph.security.automation.playbookExecutionResult"
  },
  "status": "String",
  "target": {
    "@odata.type": "#microsoft.graph.security.automation.playbookExecutionTarget"
  }
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
