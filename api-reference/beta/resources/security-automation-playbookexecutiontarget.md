---
title: "playbookExecutionTarget resource type"
description: "Identify the security resource specified by the target property of a playbookExecution."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# playbookExecutionTarget resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Identifies the security resource on which a [playbookExecution](../resources/security-automation-playbookexecution.md) runs. The **target** property uses this type.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|resourceId|String|The nonempty identifier of the target resource.|
|resourceType|[microsoft.graph.security.automation.playbookTargetResourceType](../resources/security-automation-playbookexecutiontarget.md#playbooktargetresourcetype-values)|The kind of resource identified by **resourceId**.|

### playbookTargetResourceType values

|Member|Description|
|:---|:---|
|alert|A security alert.|
|case|A security case.|
|unknownFutureValue|Evolvable enumeration sentinel value. Don't send this value in requests.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.playbookExecutionTarget"
}
-->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.playbookExecutionTarget",
  "resourceId": "String",
  "resourceType": "String"
}
```

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
