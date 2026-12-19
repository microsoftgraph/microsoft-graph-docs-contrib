---
title: "customFieldNumber resource type"
description: "Represents a numeric value for a case custom field."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# customFieldNumber resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a numeric entry in the **customFields** property of an [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md).


Inherits from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|fieldId|Guid|The identifier of the case custom field definition. Inherited from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).|
|value|Int32|The required nonnegative integer value to set.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.customFieldNumber"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.customFieldNumber",
  "fieldId": "Guid",
  "value": "Int32"
}
```
