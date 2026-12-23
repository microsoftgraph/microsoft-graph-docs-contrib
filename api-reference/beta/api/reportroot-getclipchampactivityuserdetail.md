---
title: "reportRoot: getClipchampActivityUserDetail"
description: "Get user-level Clipchamp activity from the reportRoot resource, including active days and last activity dates for the Editor and Player offerings for a selected period."
author: "AmanJain2903"
ms.date: 12/04/2026
ms.localizationpriority: medium
ms.subservice: "reports"
doc_type: apiPageType
---

# reportRoot: getClipchampActivityUserDetail

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Get user-level Clipchamp activity from the [reportRoot](../resources/reportroot.md) resource, including active days and last activity dates for the Editor and Player offerings for a selected period.

A user active in both offerings has a separate activity entry for each offering. User principal names and display names are concealed when report settings for the tenant require it. Report data is scoped to the authenticated tenant.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "reportroot_getclipchampactivityuserdetail_permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/reportroot-getclipchampactivityuserdetail-permissions.md)]

The `Reports.Read.All` permission requires administrator consent. Delegated callers must also satisfy the reporting-role requirements described in [Authorization for APIs to read Microsoft 365 usage reports](/graph/reportroot-authorization).

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
GET /reports/getClipchampActivityUserDetail(period='{period}')
```

## Function parameters

In the request URL, provide the following function parameter.

|Parameter|Type|Description|
|:---|:---|:---|
|period|String|Required. Reporting window: `D7`, `D28`, `D90`, or `D180`, which represents 7, 28, 90, or 180 days, respectively.|

The reporting window is inclusive and ends on **reportRefreshDate** in UTC, rather than the current calendar date. `D28` represents 28 days, not 30 days. A date-based overload isn't supported.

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

The CSV contains one row per user and offering. The **User Principal Name** and **Display Name** columns follow the same tenant concealment settings as JSON. CSV row counts aren't equivalent to distinct active-user counts.

### JSON

When `$format=application/json` is specified, a successful request returns `200 OK` and the report as a JSON stream. These fields describe the report content, not separate Microsoft Graph resource types.

The response contains a **value** array with the following fields.

|Field|Type|Description|
|:---|:---|:---|
|activityByPeriod|JSON array|Activity by offering for the selected period.|
|displayName|String|User display name or concealed identifier, depending on report settings for the tenant.|
|reportRefreshDate|Date|UTC date of the report data snapshot.|
|userPrincipalName|String|User principal name or concealed identifier, depending on report settings for the tenant.|

Each **activityByPeriod** entry contains the following fields.

|Field|Type|Description|
|:---|:---|:---|
|activeDays|Int32|Number of distinct days the user was active in the offering during the period.|
|lastActivityDate|Date|Most recent UTC date the user was active in the offering during the period.|
|offering|String|Clipchamp offering: `Editor` or `Player`.|
|reportPeriod|Int32|Number of days in the selected reporting period.|

When more results are available, the response includes **@odata.nextLink**. Follow the returned URL unchanged until **@odata.nextLink** is no longer returned. Don't construct continuation tokens or change the reporting period. CSV downloads contain the complete report instead of JSON pages.

### Errors

An invalid or unsupported **period** returns `400 Bad Request`. For example, `7` is an invalid format and `D14` is unsupported. For other errors, see [Microsoft Graph error responses](/graph/errors).

## Examples

### Example 1: Get JSON output

The following example shows how to request the seven-day report.

#### Request

The following example shows a request.

<!-- {
  "blockType": "request",
  "name": "reportroot_getclipchampactivityuserdetail_json"
}
-->
```http
GET https://graph.microsoft.com/beta/reports/getClipchampActivityUserDetail(period='D7')?$format=application/json
```

#### Response

The following example shows activity for a user with identity concealment disabled. The response is shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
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
      "userPrincipalName": "adelev@contoso.com",
      "displayName": "Adele Vance",
      "activityByPeriod": [
        {
          "reportPeriod": 7,
          "offering": "Editor",
          "activeDays": 3,
          "lastActivityDate": "2026-12-02"
        },
        {
          "reportPeriod": 7,
          "offering": "Player",
          "activeDays": 2,
          "lastActivityDate": "2026-12-01"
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
  "name": "reportroot_getclipchampactivityuserdetail_csv"
}
-->
```http
GET https://graph.microsoft.com/beta/reports/getClipchampActivityUserDetail(period='D7')?$format=text/csv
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
