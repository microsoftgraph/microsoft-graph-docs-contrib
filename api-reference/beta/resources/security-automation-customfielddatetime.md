---
title: "customFieldDateTime resource type"
description: "Represents a date and time value for a case custom field."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# customFieldDateTime resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a date and time entry in the **customFields** property of an [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md).


Inherits from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|fieldId|Guid|The identifier of the case custom field definition. Inherited from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).|
|valueDateTime|DateTimeOffset|The required date and time value to set, in UTC.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.customFieldDateTime"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.customFieldDateTime",
  "fieldId": "Guid",
  "valueDateTime": "String (timestamp)"
}
```
