---
title: "List governanceRelationships"
description: "Get a list of governance relationships."
author: "hafowler"
ms.date: 03/10/2026
ai-usage: ai-assisted
ms.custom: msecd-doc-authoring-1028
ms.localizationpriority: medium
ms.subservice: "entra-tenant-governance"
doc_type: apiPageType
---

# List governanceRelationships

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get a list of the [governanceRelationship](../resources/tenantgovernanceservices-governancerelationship.md) objects and their properties. This API method returns all governance relationships where the calling tenant is either the governing tenant or the governed tenant.

[!INCLUDE [national-cloud-support](../../includes/global-us.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "tenantgovernanceservices_list_governancerelationships" } -->
[!INCLUDE [permissions-table](../includes/permissions/tenantgovernanceservices-list-governancerelationships-permissions.md)]

[!INCLUDE [rbac-tenant-governance-relationship-apis-read](../includes/rbac-for-apis/rbac-tenant-governance-relationship-apis-read.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
GET /directory/tenantGovernance/governanceRelationships
```

## Optional query parameters

This method supports the `$filter`, `$orderby`, `$top`, `$skip`, and `$skiptoken` OData query parameters to help customize the response. For general information, see [OData query parameters](/graph/query-parameters).

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [governanceRelationship](../resources/tenantgovernanceservices-governancerelationship.md) objects in the response body.

## Examples

### Request

The following example shows a request.
# [HTTP](#tab/http)
<!-- {
  "blockType": "request",
  "name": "list_governancerelationship"
}
-->
``` http
GET https://graph.microsoft.com/beta/directory/tenantGovernance/governanceRelationships
```

# [C#](#tab/csharp)
[!INCLUDE [sample-code](../includes/snippets/csharp/list-governancerelationship-csharp-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Go](#tab/go)
[!INCLUDE [sample-code](../includes/snippets/go/list-governancerelationship-go-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Java](#tab/java)
[!INCLUDE [sample-code](../includes/snippets/java/list-governancerelationship-java-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [JavaScript](#tab/javascript)
[!INCLUDE [sample-code](../includes/snippets/javascript/list-governancerelationship-javascript-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PHP](#tab/php)
[!INCLUDE [sample-code](../includes/snippets/php/list-governancerelationship-php-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PowerShell](#tab/powershell)
[!INCLUDE [sample-code](../includes/snippets/powershell/list-governancerelationship-powershell-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Python](#tab/python)
[!INCLUDE [sample-code](../includes/snippets/python/list-governancerelationship-python-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

---

### Response

The following example shows the response.
>**Note:** The response object shown here might be shortened for readability.
<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.governanceRelationship)"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "@odata.type": "#microsoft.graph.governanceRelationship",
        "createdType": "approvedByAdmin",
        "creationDateTime": "2025-09-11T17:07:41.2019694Z",
        "expirationDateTime": "2026-09-11T17:07:41.2019694Z",
        "id": "aaaaaaaa-0000-1111-2222-bbbbbbbbbbbb",
        "status": "Active",
        "governingTenantId": "aaaabbbb-0000-cccc-1111-dddd2222eeee",
        "governedTenantId": "bbbbcccc-1111-dddd-2222-eeee3333ffff",
        "governingTenantName": "Contoso, Inc",
        "governedTenantName": "Fabrikam",
        "policySnapshot": {
            "policyId": "d3d3d3d3-eeee-ffff-aaaa-b4b4b4b4b4b4",
            "relationshipLifetimeInDays": 365,
            "multiTenantApplicationsToProvision": [
            {
                "appId": "66667777-aaaa-8888-bbbb-9999cccc0000",
                "objectId": "cccccccc-2222-3333-4444-dddddddddddd",
                "displayName": "Mega Monitor",
                "requiredResourceAccesses": [
                    {
                      "resourceAppId": "00000003-0000-0000-c000-000000000000",
                      "permissions": [
                      {
                        "id": "633e0fce-8c58-4cfb-9495-12bbd5a24f7c",
                        "name": "Policy.Read.ConditionalAccess",
                        "type": "scope"
                      },
                      {
                        "id": "e1fe6dd8-ba31-4d61-89e7-88639da4683d",
                        "name": "User.Read",
                        "type": "scope"
                      }
                      ]
                    }
                ]
            }
          ],
          "delegatedAdministrationRoleAssignments": [
            {
                "roleTemplates": [
                    {
                        "id": "f2ef992c-3afb-46b9-b7cf-a126ee74c451",
                        "name": "Global Reader"
                    }
                ],
                "group": {
                    "id": "ffffffff-5555-6666-7777-aaaaaaaaaaaa"
                }
            }
          ]
        }
      }
  ]
}
```
