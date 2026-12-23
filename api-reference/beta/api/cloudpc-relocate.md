---
title: "cloudPC: relocate"
description: "Move a Cloud PC to a different region or network without modifying its provisioning policy."
author: "menglinxu-01"
ms.date: 08/13/2026
ms.localizationpriority: medium
ms.subservice: "cloud-pc"
doc_type: apiPageType
---

# cloudPC: relocate

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Move a [cloudPC](../resources/cloudpc.md) to a different region or network without modifying its associated provisioning policy.

This API backs the **Move** user experience (UX) in Windows 365.

The **domainJoinConfigurations** parameter uses the existing [cloudPcDomainJoinConfiguration](../resources/cloudpcdomainjoinconfiguration.md) resource type.

For this action, the **geographicLocationType**, **regionGroup**, and **regionName** properties are accepted as input for Microsoft-hosted networks.

> [!IMPORTANT]
> The **relocate** action moves a Cloud PC without reprovisioning it. The following limitations apply:
>
> - Relocation can make the Cloud PC temporarily unavailable while the move is in progress.
> - Restore points from the previous region or Azure network connection (ANC) are deleted after the relocation and are no longer accessible.
> - You can't change the **domainJoinType** of the Cloud PC.
> - The action doesn't update the provisioning policy. Consequently, a later policy-based action, such as reprovisioning, can return the Cloud PC to the region and network defined by the provisioning policy.

[!INCLUDE [national-cloud-support](../../includes/global-us.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "cloudpc-relocate-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/cloudpc-relocate-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->

```http
POST /deviceManagement/virtualEndpoint/cloudPCs/{cloudPCId}/relocate
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

In the request body, supply a JSON representation of the parameters.

The following table lists the parameters that are required when you call this action.

|Parameter|Type|Description|
|:---|:---|:---|
|domainJoinConfigurations|[cloudPcDomainJoinConfiguration](../resources/cloudpcdomainjoinconfiguration.md) collection|Required. The target domain join configurations for the Cloud PC.|

## Response

If successful, this action returns a `204 No Content` response code. The relocation continues asynchronously after the response is returned. Use [getActionStatusReports](../api/cloudpcreports-getactionstatusreports.md) to monitor the relocation status.

## Examples

### Example 1: Relocate a Cloud PC by using an Azure network connection
The following example shows how to relocate a Cloud PC by using an Azure network connection.
#### Request
The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "cloudpc_relocate_anc"
}
-->

```http
POST https://graph.microsoft.com/beta/deviceManagement/virtualEndpoint/cloudPCs/b0a9cde2-e170-4dd9-97c3-ad1d3328a711/relocate
Content-Type: application/json

{
  "domainJoinConfigurations": [
    {
      "domainJoinType": "hybridAzureADJoin",
      "onPremisesConnectionId": "16ee6c71-fc10-438b-88ac-daa1ccafffff"
    }
  ]
}
```

#### Response
The following example shows the response.
<!-- {
  "blockType": "response"
}
-->

```http
HTTP/1.1 204 No Content
```

### Example 2: Relocate a Cloud PC by using a Microsoft-hosted network
The following example shows how to relocate a Cloud PC by using a Microsoft-hosted network.
#### Request
The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "cloudpc_relocate_mhn"
}
-->

```http
POST https://graph.microsoft.com/beta/deviceManagement/virtualEndpoint/cloudPCs/b0a9cde2-e170-4dd9-97c3-ad1d3328a711/relocate
Content-Type: application/json

{
  "domainJoinConfigurations": [
    {
      "domainJoinType": "azureADJoin",
      "regionName": "automatic",
      "regionGroup": "automatic",
      "geographicLocationType": "asia"
    }
  ]
}
```

#### Response
The following example shows the response.
<!-- {
  "blockType": "response"
}
-->

```http
HTTP/1.1 204 No Content
```
