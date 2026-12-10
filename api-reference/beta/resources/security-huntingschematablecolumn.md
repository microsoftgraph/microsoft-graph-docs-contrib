---
title: "huntingSchemaTableColumn resource type"
description: "Represents a column in an advanced hunting table."
author: "nitzanfrogel"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: resourcePageType
ms.date: 08/26/2026
---

# huntingSchemaTableColumn resource type

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a column in an advanced hunting table. Appears in the **columns** property of [huntingSchemaTable](../resources/security-huntingschematable.md), returned by the [getHuntingSchema](../api/security-security-gethuntingschema.md) and [getHuntingSchemaTables](../api/security-security-gethuntingschematables.md) functions. Also describes output columns in the **outputColumns** property of [huntingSchemaBuiltInFunction](../resources/security-huntingschemabuiltinfunction.md) and [huntingSchemaSavedFunction](../resources/security-huntingschemasavedfunction.md).

Also used by the **outputColumns** property of [huntingSavedFunction](../resources/security-huntingsavedfunction.md) to describe columns computed from a saved function's KQL body.

## Methods

None.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|dataType|String|Data type of the column (for example, `DateTime`, `String`). Required.|
|description|String|Description of the column.|
|name|String|Name of the column. Required.|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.huntingSchemaTableColumn"
}
-->
``` json
{
  "dataType": "String",
  "description": "String",
  "name": "String"
}
```
