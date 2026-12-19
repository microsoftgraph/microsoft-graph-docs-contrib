---
title: "customFieldString resource type"
description: "Represents a string value for a case custom field."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# customFieldString resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a string entry in the **customFields** property of an [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md).


Inherits from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|fieldId|Guid|The identifier of the case custom field definition. Inherited from [microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md).|
|value|String|The required string value to set. The maximum length is 500 characters.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.customFieldString"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.customFieldString",
  "fieldId": "Guid",
  "value": "String"
}
```
