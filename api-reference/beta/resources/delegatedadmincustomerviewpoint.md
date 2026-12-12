---
title: "delegatedAdminCustomerViewpoint resource type"
description: "Represents the signed-in user's assigned GDAP roles for a delegated admin customer."
author: "evandontje-ms"
ms.date: 11/05/2026
ms.localizationpriority: medium
ms.subservice: partner-customer-administration
doc_type: resourcePageType
---

# delegatedAdminCustomerViewpoint resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents the signed-in user's assigned Granular Delegated Admin Privileges (GDAP) roles for a customer through the **viewpoint** property of a [delegatedAdminCustomer](../resources/delegatedadmincustomer.md).

The [filterByCurrentUser](../api/delegatedadmincustomer-filterbycurrentuser.md) function populates this property only when **viewpoint** is explicitly selected. On ordinary customer list and get requests, **viewpoint** is `null` when selected. The viewpoint has no independent identity or route.

The roles are distinct across the user's qualifying active, unexpired GDAP relationships and active security-group assignments for the customer. Each [unifiedRole](../resources/unifiedrole.md) contains an assigned **roleDefinitionId**, not a complete role definition or the relationship-wide grant set. Results are eventually consistent discovery, not proof of authorization for a downstream customer operation.

## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|unifiedRoles|[unifiedRole](../resources/unifiedrole.md) collection|The distinct role definition IDs assigned to the signed-in user through qualifying GDAP security-group assignments for this customer. Read-only. Not nullable. Supports `$filter` (`any` with `eq` on **roleDefinitionId**) only through **filterByCurrentUser**. Filtering customers by a role doesn't reduce this collection; it retains all qualifying assigned roles.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.delegatedAdminCustomerViewpoint"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.delegatedAdminCustomerViewpoint",
  "unifiedRoles": [
    {
      "@odata.type": "microsoft.graph.unifiedRole",
      "roleDefinitionId": "String"
    }
  ]
}
```
