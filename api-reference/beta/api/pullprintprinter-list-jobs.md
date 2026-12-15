---
title: "List jobs"
description: "Get a list of the print jobs that are queued for a pullPrintPrinter."
author: nilakhan
ms.date: 11/19/2026
ms.localizationpriority: medium
ms.subservice: universal-print
doc_type: apiPageType
---

# List jobs

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get a list of the [print jobs](../resources/printjob.md) that are queued for a [pullPrintPrinter](../resources/pullprintprinter.md). Jobs sent to a pull print printer are held until a user releases them at a member printer.


[!INCLUDE [national-cloud-support](../../includes/global-us.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "pullprintprinter_list_jobs"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/pullprintprinter-list-jobs-permissions.md)]

[!INCLUDE [rbac-universal-print-admin](../includes/rbac-for-apis/rbac-universal-print-apis-admin.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
GET /print/pullPrintPrinters/{pullPrintPrinterId}/jobs
```

## Optional query parameters

This method supports the `$filter`, `$orderby`, `$select`, `$expand`, and `$top` [OData query parameters](/graph/query-parameters) to help customize the response. For `$expand`, only the **documents** relationship is supported.

The `$filter` query parameter supports the following expressions.

| Expression | Example |
|:---|:---|
| Filter by job ID | `$filter=id eq '5182'` |
| Filter by job state | `$filter=status/state eq microsoft.graph.printJobProcessingState'paused'` |
| Filter by job name | `$filter=contains(displayName, 'report')` |
| Filter by the user who created the job | `$filter=contains(createdBy/userPrincipalName, 'john.smith')` |

If more results are available, the response includes a **@odata.nextLink** URL that you can use to get the next page of results.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a collection of [printJob](../resources/printjob.md) objects in the response body.

## Examples

### Request

The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "list_pullprintprinter_jobs"
}
-->
``` http
GET https://graph.microsoft.com/beta/print/pullPrintPrinters/15037699-acf2-2dbb-b20c-897053051345/jobs
```

### Response

The following example shows the response.
>**Note:** The response object shown here might be shortened for readability.
<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "Collection(microsoft.graph.printJob)"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#print/pullPrintPrinters('15037699-acf2-2dbb-b20c-897053051345')/jobs",
  "value": [
    {
      "id": "5182",
      "createdDateTime": "2026-11-19T00:00:00.0000000Z",
      "createdBy": {
        "id": "87d349ed-44d7-43e1-9a83-5f2406dee5bd",
        "displayName": "John Smith",
        "userPrincipalName": "john.smith@contoso.com"
      },
      "status": {
        "state": "paused",
        "description": "The job is held until it's released at a printer.",
        "details": ["releaseWait"],
        "isAcquiredByPrinter": false
      },
      "configuration": {},
      "redirectedTo": null,
      "redirectedFrom": null,
      "isFetchable": false
    }
  ]
}
```
