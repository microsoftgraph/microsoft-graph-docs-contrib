---
title: "Get accessPackageAssignmentRequest"
description: "Retrieve the properties and relationships of an accessPackageAssignmentRequest object."
author: "markwahl-msft"
ms.localizationpriority: medium
ms.subservice: "entra-id-governance"
doc_type: apiPageType
ms.date: 11/20/2026
---
# Get accessPackageAssignmentRequest

Namespace: microsoft.graph


In [Microsoft Entra entitlement management](../resources/entitlementmanagement-overview.md), retrieve the properties and relationships of an  [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md) object.

[!INCLUDE [national-cloud-support](../../includes/all-clouds.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "accesspackageassignmentrequest_get" } -->
[!INCLUDE [permissions-table](../includes/permissions/accesspackageassignmentrequest-get-permissions.md)]

[!INCLUDE [rbac-entitlement-catalog-reader](../includes/rbac-for-apis/rbac-entitlement-management-catalog-reader-apis-read.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /identityGovernance/entitlementManagement/assignmentRequests/{accessPackageAssignmentRequestId}
```

## Optional query parameters

This method supports the `$expand` OData query parameter to expand the relationships, to retrieve the `accessPackage`, `requestor` and `assignment`.  For example, to retrieve the target of the access package assignment, include `$expand=assignment($expand=target)` in the query.  For general information, see [OData query parameters](/graph/query-parameters).

## Request headers

| Name      |Description|
|:----------|:----------|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body
Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and the requested [accessPackageAssignmentRequest](../resources/accesspackageassignmentrequest.md) object in the response body.

Detailed **resourceRoleRiskAnalysisResults** are included only when the signed-in user's object ID matches the request's stored requestor, subject to normal authorization, tenant feature availability, licensing, and available analysis data. An administrator who submitted the request can qualify as its stored requestor, but administrator or approver status alone doesn't enable detail inclusion through this method. Application permission to read the request doesn't guarantee access to detailed results.

Approvers should use [filterByCurrentUser](../api/accesspackageassignmentrequest-filterbycurrentuser.md) with `on='approver'` to retrieve details through the approver view. A filter or expansion doesn't override the caller and read-path checks. Missing, empty, reduced, or withheld results don't establish that access is free of separation-of-duties (SoD) conflicts.

## Examples

### Example 1: Get an assignment request

#### Request

<!-- {
  "blockType": "request",
  "name": "get_accesspackageassignmentrequest"
}
-->
```msgraph-interactive
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/{accessPackageAssignmentRequestId}
```

#### Response
>**Note:** The response object shown here might be shortened for readability.
<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.accessPackageAssignmentRequest"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "7999249e-249e-7999-9e24-99799e249979",
  "requestType": "adminAdd",
  "state": "delivered",
  "status": "Delivered",
  "createdDateTime": "2019-10-25T22:55:11.623Z",
  "completedDateTime": "2019-10-26T22:55:11.623Z",
  "schedule": {
    "@odata.type": "microsoft.graph.entitlementManagementSchedule"
  }
}
```

### Example 2: Get SoD results as the stored requestor

The signed-in user is the request's stored requestor and satisfies the authorization and tenant requirements for detailed results. The service returns a single request object.

#### Request

<!-- {
  "blockType": "request",
  "name": "get_accesspackageassignmentrequest_sod_requestor"
}
-->
```http
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/e2332990-c64f-4596-ae27-fd394b2e9296
```

#### Response

The response is shortened to show the relevant properties.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.accessPackageAssignmentRequest"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "e2332990-c64f-4596-ae27-fd394b2e9296",
  "resourceRoleRiskAnalysisResults": [
    {
      "riskAnalysisResults": [
        {
          "externalReferenceUrl": null,
          "violations": [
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
```

### Example 3: Get a request with an empty SoD collection

An eligible stored requestor can receive an empty collection when no results are stored. Empty results can also reflect withheld or reduced information and must not be interpreted as confirmation that there are no SoD conflicts.

#### Request

<!-- {
  "blockType": "request",
  "name": "get_accesspackageassignmentrequest_sod_empty"
}
-->
```http
GET https://graph.microsoft.com/v1.0/identityGovernance/entitlementManagement/assignmentRequests/e2332990-c64f-4596-ae27-fd394b2e9296
```

#### Response

The response is shortened to show the relevant properties.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.accessPackageAssignmentRequest"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "id": "e2332990-c64f-4596-ae27-fd394b2e9296",
  "resourceRoleRiskAnalysisResults": []
}
```
