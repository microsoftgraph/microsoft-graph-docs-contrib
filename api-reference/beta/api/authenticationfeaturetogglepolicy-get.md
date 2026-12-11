---
title: "Get authenticationFeatureTogglePolicy"
description: "Read the tenant's authentication feature toggle policy."
author: "aygulsalahli"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: apiPageType
ms.date: 11/19/2026
---

# Get authenticationFeatureTogglePolicy

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Read the [authenticationFeatureTogglePolicy](../resources/authenticationfeaturetogglepolicy.md) for the authenticated tenant.

This method returns one policy object, not a collection. The **kerberosChannelBinding** setting is returned by default. When no tenant override exists, its value is `notConfigured`.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "authenticationfeaturetogglepolicy_get" } -->
[!INCLUDE [permissions-table](../includes/permissions/authenticationfeaturetogglepolicy-get-permissions.md)]

[!INCLUDE [rbac-authentication-feature-toggle-policy-read](../includes/rbac-for-apis/rbac-authentication-feature-toggle-policy-apis-read.md)]

## HTTP request

<!-- { "blockType": "ignored" } -->
```http
GET /policies/authenticationFeatureTogglePolicy
```

## Optional query parameters

This method supports the `$select` OData query parameter to customize the response, for example, `/policies/authenticationFeatureTogglePolicy?$select=kerberosChannelBinding`. Other query parameters, delta, and paging aren't supported. For general information, see [OData query parameters](/graph/query-parameters).

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and an [authenticationFeatureTogglePolicy](../resources/authenticationfeaturetogglepolicy.md) object in the response body.

This method returns `403 Forbidden` if the caller lacks the required permission or delegated role access, `404 Not Found` if the policy is unavailable to the authenticated tenant, or `503 Service Unavailable` if the policy service is unavailable.

## Examples

### Request

<!-- {
  "blockType": "request",
  "name": "get_authenticationfeaturetogglepolicy"
}
-->
```http
GET https://graph.microsoft.com/beta/policies/authenticationFeatureTogglePolicy
```

### Response

<!-- {
  "blockType": "response",
  "name": "get_authenticationfeaturetogglepolicy",
  "@odata.type": "microsoft.graph.authenticationFeatureTogglePolicy"
}
-->
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.context": "https://graph.microsoft.com/beta/$metadata#policies/authenticationFeatureTogglePolicy",
  "@odata.type": "#microsoft.graph.authenticationFeatureTogglePolicy",
  "id": "034bbe5e-0fd2-4d4a-bff2-583ccc349251",
  "kerberosChannelBinding": "enabled"
}
```
