---
title: "accessPackageAssignmentRequest: filterByCurrentUser"
description: "Retrieve a list of accesspackageassignmentrequest objects filtered on the signed-in user."
author: "AlexFilipin"
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: apiPageType
ms.date: 11/20/2026
---
# accessPackageAssignmentRequest: filterByCurrentUser
Namespace: microsoft.graph


In [Microsoft Entra Entitlement Management](../resources/entitlementmanagement-overview.md), retrieve a list of [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md) objects filtered on the signed-in user.

[!INCLUDE [national-cloud-support](../../includes/all-clouds.md)]

## Permissions
Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "accesspackageassignmentrequest_filterbycurrentuser" } -->
[!INCLUDE [permissions-table](../includes/permissions/accesspackageassignmentrequest-filterbycurrentuser-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
GET /identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='parameterValue')
```

## Function parameters
The following table shows the parameters that can be used with this function.

|Parameter|Type|Description|
|:---|:---|:---|
|`on`|[accessPackageAssignmentRequestFilterByCurrentUserOptions](../resources/accesspackageassignmentrequestfilterbycurrentuseroptions.md)|Required. The user relationship used to filter the access package assignment requests list.|

## Request headers
|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body
Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and an [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md) collection in the response body.

Detailed **resourceRoleRiskAnalysisResults** are included through `on='approver'`, `on='createdBy'`, and `on='requestForOthers'`, subject to each view's authorization, tenant feature availability, licensing, and available analysis data. The `targetOrRequestor` view and other relationship views withhold detailed findings, even when the signed-in user is the stored requestor. Administrator status, an ID filter, or an expansion doesn't override these checks.

Filtering by an ID still returns a collection; it doesn't invoke [item GET](../api/accesspackageassignmentrequest-get.md). An empty **value** collection means that no accessible matching request was returned. It differs from an accessible request with an empty **resourceRoleRiskAnalysisResults** collection. Missing, empty, reduced, or withheld results don't establish that access is free of separation-of-duties (SoD) conflicts.

## Examples

### Example 1: Get requests for the signed-in target

#### Request

<!-- {
  "blockType": "request",
  "name": "accesspackageassignmentrequest_filterbycurrentuser"
}
-->
``` http
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='target')
```

#### Response
>**Note:** The response object shown here might be shortened for readability.
<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.accessPackageAssignmentRequest)"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "id": "46c1410d-ef96-44c5-ae9c-a577d014fe0e",
      "requestType": "adminAdd",
      "state": "delivered",
      "status": "Delivered",
      "createdDateTime": "2021-01-19T20:02:23.907Z",
      "completedDateTime": "2021-01-19T20:02:40.97Z",
      "schedule": {
        "@odata.type": "microsoft.graph.entitlementManagementSchedule"
      }
    }
  ]
}
```

### Example 2: Get SoD results through the approver view

The signed-in user is an authorized approver and satisfies the tenant requirements for detailed results.

#### Request

<!-- {
  "blockType": "request",
  "name": "accesspackageassignmentrequest_filterbycurrentuser_sod_approver"
}
-->
```http
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='approver')?$filter=id eq 'e2332990-c64f-4596-ae27-fd394b2e9296'
```

#### Response

The response is shortened to show the relevant properties.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.accessPackageAssignmentRequest)"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "id": "e2332990-c64f-4596-ae27-fd394b2e9296",
      "resourceRoleRiskAnalysisResults": [
        {
          "riskAnalysisResults": [
            {
              "externalReferenceUrl": null,
              "violations": [
                {
                  "description": "Development and system administration permissions conflict.",
                  "level": "Medium"
                },
                {
                  "description": "Role maintenance and role assignment permissions conflict.",
                  "level": "High"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Example 3: Get requests through a view that withholds SoD details

The `targetOrRequestor` view doesn't expose detailed SoD findings. The empty collection in this example illustrates withheld results, not a completed analysis with zero conflicts.

#### Request

<!-- {
  "blockType": "request",
  "name": "accesspackageassignmentrequest_filterbycurrentuser_sod_withheld"
}
-->
```http
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/filterByCurrentUser(on='targetOrRequestor')?$filter=id eq 'e2332990-c64f-4596-ae27-fd394b2e9296'&$expand=requestor,assignment($expand=accessPackage,target)
```

#### Response

The response is shortened to show the relevant properties.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.accessPackageAssignmentRequest)"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "id": "e2332990-c64f-4596-ae27-fd394b2e9296",
      "resourceRoleRiskAnalysisResults": []
    }
  ]
}
```
