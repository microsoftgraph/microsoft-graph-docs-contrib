---
title: "customField resource type"
description: "Provides the abstract base type for typed case custom field values."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# customField resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Provides the abstract base type for entries in the **customFields** property of an [updateCaseActionPayload](../resources/security-automation-updatecaseactionpayload.md). This type cannot be instantiated directly. Use [customFieldString](../resources/security-automation-customfieldstring.md), [customFieldOptions](../resources/security-automation-customfieldoptions.md), [customFieldNumber](../resources/security-automation-customfieldnumber.md), or [customFieldDateTime](../resources/security-automation-customfielddatetime.md), and specify the concrete type with `@odata.type`.


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|fieldId|Guid|The identifier of the case custom field definition. Get valid identifiers by using [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.customField"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.customField",
  "fieldId": "Guid"
}
```
