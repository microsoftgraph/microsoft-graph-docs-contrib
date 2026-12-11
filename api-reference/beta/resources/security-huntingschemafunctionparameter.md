---
title: "huntingSchemaFunctionParameter resource type"
description: "Represents an input parameter for an advanced hunting function."
author: "nitzanfrogel"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 05/13/2026
---

# huntingSchemaFunctionParameter resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents an input parameter for an advanced hunting function. Parameters allow callers to provide arguments when invoking a function. Appears in the **inputParameters** property of [huntingSchemaBuiltInFunction](../resources/security-huntingschemabuiltinfunction.md), [huntingSchemaSavedFunction](../resources/security-huntingschemasavedfunction.md), and [huntingSavedFunction](../resources/security-huntingsavedfunction.md), returned by the [getHuntingSchema](../api/security-security-gethuntingschema.md) function.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|cslType|String|Data type of the parameter in Kusto Query Language (KQL) CSL format. Required.|
|defaultValue|String|Default value used when the caller doesn't provide a value for this parameter.|
|name|String|Name of the parameter. Required.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.huntingSchemaFunctionParameter"
}
-->
``` json
{
  "cslType": "String",
  "defaultValue": "String",
  "name": "String"
}
```
