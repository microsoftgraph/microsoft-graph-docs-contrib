---
title: "cloudPcBulkRelocate resource type"
description: "Represents a bulk action that moves Cloud PCs to a different region or network without modifying their provisioning policy."
author: "menglinxu-01"
ms.date: 08/13/2026
ms.localizationpriority: medium
ms.subservice: "cloud-pc"
doc_type: resourcePageType
---

# cloudPcBulkRelocate resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a bulk action that moves Cloud PCs to a different region or network without modifying their associated provisioning policy. The **domainJoinConfigurations** property uses the existing [cloudPcDomainJoinConfiguration](../resources/cloudpcdomainjoinconfiguration.md) resource type.

Inherits from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).

## Methods

This resource is part of a polymorphic collection managed by the [cloudPcBulkAction resource](../resources/cloudpcbulkaction.md) base type. Operations are performed through the base type endpoints.

## Properties

|Property|Type|Description|
|:---|:---|:---|
|actionSummary|[cloudPcBulkActionSummary](../resources/cloudpcbulkactionsummary.md)|The run summary of this bulk action. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|cloudPcIds|String collection|The IDs of the Cloud PCs to which the bulk action applies. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|createdDateTime|DateTimeOffset|The date and time when the bulk action was created. The timestamp is shown in ISO 8601 format and Coordinated Universal Time (UTC). For example, midnight UTC on January 1, 2014 is `2014-01-01T00:00:00Z`. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|displayName|String|The name of the bulk action. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|domainJoinConfigurations|[cloudPcDomainJoinConfiguration](../resources/cloudpcdomainjoinconfiguration.md) collection|The target domain join configurations for the Cloud PCs.|
|id|String|ID of the bulk action. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|initiatedByUserPrincipalName|String|The user principal name (UPN) of the user who initiated this bulk action. Read-only. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|scheduledDuringMaintenanceWindow|Boolean|Indicates whether the bulk action is scheduled according to the maintenance window. When `true`, the bulk action uses the maintenance window to schedule the action; `false` means that the bulk action doesn't use the maintenance window. The default value is `false`. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|
|status|[cloudPcBulkActionStatus](../resources/cloudpcbulkaction.md#cloudpcbulkactionstatus-values)|The status of the bulk action. The possible values are: `pending`, `succeeded`, `failed`, `unknownFutureValue`. The default value is `pending`. Read-only. Inherited from [cloudPcBulkAction](../resources/cloudpcbulkaction.md).|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "keyProperty": "id",
  "@odata.type": "microsoft.graph.cloudPcBulkRelocate",
  "baseType": "microsoft.graph.cloudPcBulkAction",
  "openType": false
}
-->

```json
{
  "@odata.type": "#microsoft.graph.cloudPcBulkRelocate",
  "displayName": "String",
  "id": "String (identifier)",
  "cloudPcIds": [
    "String"
  ],
  "actionSummary": {
    "@odata.type": "#microsoft.graph.cloudPcBulkActionSummary"
  },
  "createdDateTime": "String (timestamp)",
  "scheduledDuringMaintenanceWindow": "Boolean",
  "status": "String",
  "initiatedByUserPrincipalName": "String",
  "domainJoinConfigurations": [
    {
      "@odata.type": "#microsoft.graph.cloudPcDomainJoinConfiguration"
    }
  ]
}
```
