---
title: "actionRequestPayload resource type"
description: "Provides the abstract base type for security automation action payloads."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# actionRequestPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides the abstract base type for the **actionRequestPayload** property of a [ruleAction](../resources/security-automation-ruleaction.md). This type cannot be instantiated directly. The concrete `@odata.type` must match the selected **actionType**. Supported derived types are [runPlaybookActionPayload](../resources/security-automation-runplaybookactionpayload.md), [updateAlertActionPayload](../resources/security-automation-updatealertactionpayload.md), [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md), [sendCaseEmailActionPayload](../resources/security-automation-sendcaseemailactionpayload.md), and [createCaseTasksActionPayload](../resources/security-automation-createcasetasksactionpayload.md).


## Methods
None.

## Properties
None.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.actionRequestPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.actionRequestPayload"
}
```
