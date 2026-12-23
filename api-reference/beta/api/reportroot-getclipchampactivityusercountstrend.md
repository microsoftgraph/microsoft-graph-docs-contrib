---
title: "reportRoot: getClipchampActivityUserCountsTrend"
description: "Get daily distinct active-user counts for Clipchamp Editor, Player, and either offering from the reportRoot resource within a selected reporting period."
author: "AmanJain2903"
ms.date: 12/04/2026
ms.localizationpriority: medium
ms.subservice: "reports"
doc_type: apiPageType
---

# reportRoot: getClipchampActivityUserCountsTrend

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get daily distinct active-user counts for Clipchamp Editor, Player, and either offering from the [reportRoot](../resources/reportroot.md) resource within a selected reporting period.

Each entry describes activity on one UTC day, not a rolling period count. A user active in both offerings on a day is counted once in **totalActiveUsers** for that day. If you add the daily counts, you don't get the distinct-user total for the reporting period.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "reportroot_getclipchampactivityusercountstrend_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/reportroot-getclipchampactivityusercountstrend-permissions.md)]

The `Reports.Read.All` permission requires administrator consent. Delegated callers must also satisfy the reporting-role requirements described in [Authorization for APIs to read Microsoft 365 usage reports](/graph/reportroot-authorization).

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /reports/getClipchampActivityUserCountsTrend(period='{period}')
```

## Function parameters

In the request URL, provide the following function parameter.

|Parameter|Type|Description|
|:---|:---|:---|
|period|String|Required. Reporting window: `D7`, `D28`, `D90`, or `D180`, which represents 7, 28, 90, or 180 days, respectively.|

The reporting window is inclusive and ends on **reportRefreshDate** in UTC, rather than the current calendar date. `D28` represents 28 days, not 30 days.

## Optional query parameters

This function supports the `$format` [OData query parameter](/graph/query-parameters) to request `application/json` or `text/csv`. The default format is CSV.

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

### CSV

By default, or when `$format=text/csv` is specified, a successful request returns a `302 Found` response. The `Location` header contains a preauthenticated URL for downloading the complete selected-period report. Treat this URL as sensitive because it grants access to the report.

### JSON

When `$format=application/json` is specified, a successful request returns `200 OK` and the report as a JSON stream. These fields describe the report content, not separate Microsoft Graph resource types.

The response contains a **value** array with the following fields.

|Field|Type|Description|
|:---|:---|:---|
|activityByDate|JSON array|Daily distinct active-user counts within the selected period.|
|reportPeriod|Int32|Number of days in the selected reporting period.|
|reportRefreshDate|Date|UTC date of the report data snapshot.|

Each **activityByDate** entry contains the following fields.

|Field|Type|Description|
|:---|:---|:---|
|editorActiveUsers|Int64|Distinct users active in Clipchamp Editor on the day.|
|playerActiveUsers|Int64|Distinct users active in Clipchamp Player on the day.|
|reportDate|Date|UTC activity date.|
|totalActiveUsers|Int64|Distinct users active in either offering on the day. Users active in both offerings are counted once.|

### Errors

An invalid or unsupported **period** returns `400 Bad Request`. For example, `7` is an invalid format and `D14` is unsupported. For other errors, see [Microsoft Graph error responses](/graph/errors).

## Examples

### Example 1: Get JSON output

The following example shows how to request the seven-day report.

#### Request

The following example shows a request.

<!-- {
  "blockType": "request",
  "name": "reportroot_getclipchampactivityusercountstrend_json"
}
-->
```http
GET https://graph.microsoft.com/beta/reports/getClipchampActivityUserCountsTrend(period='D7')?$format=application/json
```

#### Response

The following example shows a report refreshed on December 2, 2026. The seven-day window covers November 26 through December 2, inclusive.

<!-- {
  "blockType": "response",
  "truncated": false,
  "@odata.type": "stream"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "value": [
    {
      "reportRefreshDate": "2026-12-02",
      "reportPeriod": 7,
      "activityByDate": [
        {
          "reportDate": "2026-11-26",
          "totalActiveUsers": 3,
          "editorActiveUsers": 2,
          "playerActiveUsers": 2
        },
        {
          "reportDate": "2026-11-27",
          "totalActiveUsers": 2,
          "editorActiveUsers": 1,
          "playerActiveUsers": 1
        },
        {
          "reportDate": "2026-11-28",
          "totalActiveUsers": 2,
          "editorActiveUsers": 2,
          "playerActiveUsers": 1
        },
        {
          "reportDate": "2026-11-29",
          "totalActiveUsers": 2,
          "editorActiveUsers": 1,
          "playerActiveUsers": 1
        },
        {
          "reportDate": "2026-11-30",
          "totalActiveUsers": 1,
          "editorActiveUsers": 1,
          "playerActiveUsers": 0
        },
        {
          "reportDate": "2026-12-01",
          "totalActiveUsers": 2,
          "editorActiveUsers": 1,
          "playerActiveUsers": 2
        },
        {
          "reportDate": "2026-12-02",
          "totalActiveUsers": 3,
          "editorActiveUsers": 2,
          "playerActiveUsers": 2
        }
      ]
    }
  ]
}
```

### Example 2: Get a CSV download URL

The following example shows how to request the same report as CSV.

#### Request

The following example shows a request.

<!-- {
  "blockType": "request",
  "name": "reportroot_getclipchampactivityusercountstrend_csv"
}
-->
```http
GET https://graph.microsoft.com/beta/reports/getClipchampActivityUserCountsTrend(period='D7')?$format=text/csv
```

#### Response

The following example shows a redirect.

<!-- {
  "blockType": "response"
}
-->
```http
HTTP/1.1 302 Found
Location: https://reports.office.com/data/download/JDFKdf2_eJXKS034dbc7e0t__XDe
```
