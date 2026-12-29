---
title: "Create or update integration"
description: "Update a custom integration or, if it doesn't already exist, create it with the ID in the URL."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: apiPageType
---

# Create or update integration

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update a custom [integration](../resources/security-automation-integration.md) or, if it doesn't already exist, create it with the ID in the URL.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "security-automation-integration-update-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/security-automation-integration-update-permissions.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
```http
PATCH /security/automation/integrations/{integrationId}
```

## Path parameters

|Parameter|Type|Description|
|:---|:---|:---|
|`integrationId`|String|Required. The GUID-formatted ID of the integration.|

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

For an existing integration, omitted properties keep their values. If you omit `credentials`, the existing credentials are preserved. If you supply a credentials object, it replaces the entire object. Include all required fields and explicitly specify the matching `authenticationType`, even if it hasn't changed. Any optional credential fields you omit are cleared or reset to their defaults. If a replacement is invalid, the existing credentials remain unchanged.

To clear credentials, explicitly set `authenticationType` to `none` and `credentials` to `null`. If `baseUrl` changes, provide `authenticationType` and a complete replacement credentials object, or explicitly specify `none` and `null`.

To create an integration with PATCH, supply a valid GUID in the request URL. In the request body, supply `displayName`, `baseUrl`, `authenticationType`, and matching credentials unless the authentication type is `none`. Don't include `id` in the request body.

|Property|Type|Description|
|:---|:---|:---|
|displayName|String|The nonblank display name.|
|description|String|The description. Set to `null` to clear it.|
|baseUrl|String|The absolute URL of the external service.|
|authenticationType|[microsoft.graph.security.automation.integrationAuthenticationType](../resources/security-automation-integration.md#integrationauthenticationtype-values)|The authentication method. It must match the concrete type of `credentials`.|
|credentials|[microsoft.graph.security.automation.integrationCredentials](../resources/security-automation-integrationcredentials.md)|The typed configuration, including `@odata.type` when supplying a credential object.|

## Response

If successful, this method returns `200 OK` for an update or `201 Created` and a `Location` header for a creation. Both responses include the [microsoft.graph.security.automation.integration](../resources/security-automation-integration.md) without secret fields.

For a `429 Too Many Requests` response, wait for the interval specified in the `Retry-After` header before retrying.

## Examples

### Example 1: Clear the description without changing credentials

#### Request

Send `description: null` and omit `credentials`.

<!-- {
  "blockType": "request",
  "name": "security_automation_integration_update_1"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/integrations/8bba9495-4d50-4ee8-a4c3-8147c507a1cc
Content-Type: application/json

{
  "description": null
}
```

#### Response

The description is cleared. Omitting `credentials` preserves the stored credentials; the response still omits the password.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.integration",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "displayName": "Support ticket service",
  "description": null,
  "baseUrl": "https://support.contoso.com/api",
  "authenticationType": "basic",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationBasicCredentials",
    "username": "automation-reader"
  },
  "id": "8bba9495-4d50-4ee8-a4c3-8147c507a1cc"
}
```

### Example 2: Replace credentials

#### Request

Send the complete replacement credential object and the matching `authenticationType`, even though the authentication method hasn't changed.

<!-- {
  "blockType": "request",
  "name": "security_automation_integration_update_2"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/integrations/8bba9495-4d50-4ee8-a4c3-8147c507a1cc
Content-Type: application/json

{
  "authenticationType": "basic",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationBasicCredentials",
    "username": "automation-reader",
    "password": "{replacement-password}"
  }
}
```

#### Response

The replacement updates the entire credential object, not just the password field. The response doesn't return the password.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.integration",
  "truncated": true
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "displayName": "Support ticket service",
  "description": "Connection configuration for the support ticket service.",
  "baseUrl": "https://support.contoso.com/api",
  "authenticationType": "basic",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationBasicCredentials",
    "username": "automation-reader"
  },
  "id": "8bba9495-4d50-4ee8-a4c3-8147c507a1cc"
}
```

### Example 3: Create an integration without authentication using a GUID you choose

#### Request

Put the GUID you choose in the URL and set `authenticationType` to `none`.

<!-- {
  "blockType": "request",
  "name": "security_automation_integration_update_3"
}
-->
```http
PATCH https://graph.microsoft.com/beta/security/automation/integrations/f21b98db-9e32-4e16-ae0b-62c16c26616c
Content-Type: application/json

{
  "displayName": "Service directory",
  "baseUrl": "https://directory.contoso.com/api",
  "authenticationType": "none",
  "credentials": null
}
```

#### Response

`201 Created` confirms that Microsoft Graph saved a new integration. Because the integration uses no authentication, the response omits `credentials`.

<!-- {
  "blockType": "response",
  "@odata.type": "microsoft.graph.security.automation.integration",
  "truncated": true
}
-->
```http
HTTP/1.1 201 Created
Location: https://graph.microsoft.com/beta/security/automation/integrations/f21b98db-9e32-4e16-ae0b-62c16c26616c
Content-Type: application/json

{
  "displayName": "Service directory",
  "baseUrl": "https://directory.contoso.com/api",
  "authenticationType": "none",
  "id": "f21b98db-9e32-4e16-ae0b-62c16c26616c",
  "description": null
}
```

<!-- API Doctor compares request-body types by name without checking inheritance. -->
<!-- {
  "type": "#page.annotation",
  "suppressions": [
    "Warning: /api/security-automation-integration-update.md/securityautomationintegrationupdate2/credentials:\r\n    Type mismatch between example and table. Parameter name: credentials; example type: (microsoft.graph.security.automation.integrationBasicCredentials); table type: (microsoft.graph.security.automation.integrationCredentials)"
  ]
}
-->
