---
title: "customAppManagementServicePrincipalConfiguration resource type"
description: "Contains service principal credential-addition restrictions for custom app management policies."
author: "petrdousek-microsoft"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
ms.date: 09/02/2026
---

# customAppManagementServicePrincipalConfiguration resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Contains the service principal credential-addition restrictions configured in the **servicePrincipalRestrictions** property of [customAppManagementConfiguration](../resources/customappmanagementconfiguration.md).

Use the nested **credentials** property to configure the shared restriction set that applies to service principals targeted by the custom app management policy.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| credentials | [servicePrincipalCredentialConfiguration](../resources/serviceprincipalcredentialconfiguration.md) | Container for the credential-addition restrictions that apply to service principals targeted by this custom app management policy. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- { "blockType": "resource", "@odata.type": "microsoft.graph.customAppManagementServicePrincipalConfiguration" } -->

```json
{
  "@odata.type": "#microsoft.graph.customAppManagementServicePrincipalConfiguration",
  "credentials": {
    "@odata.type": "microsoft.graph.servicePrincipalCredentialConfiguration"
  }
}
```
