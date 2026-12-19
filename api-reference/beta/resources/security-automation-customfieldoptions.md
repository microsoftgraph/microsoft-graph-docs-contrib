---
title: "customFieldOptions resource type"
description: "Represents selected option values for a case custom field."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# customFieldOptions resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents selected option values in the **customFields** property of an [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md).


Inherits from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|fieldId|Guid|The identifier of the case custom field definition. Inherited from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).|
|values|String collection|The required, nonempty option values to set. Each value has a maximum length of 500 characters.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.customFieldOptions"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.customFieldOptions",
  "fieldId": "Guid",
  "values": [
    "String"
  ]
}
```
