---
title: "Get passwordAuthenticationMethodConfiguration"
description: "Read the properties of the password authentication method configuration."
author: "janexingms"
ms.date: 11/04/2026
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: apiPageType
---

# Get passwordAuthenticationMethodConfiguration

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Read the properties of the [passwordAuthenticationMethodConfiguration](../resources/passwordauthenticationmethodconfiguration.md) object in the tenant's [authentication methods policy](../resources/authenticationmethodspolicy.md).

The **allowPasswordChangeAfterSecureSignIn** property indicates whether users who are registered only for passwordless authentication methods can change their password through the **My Sign-ins** portal. The setting applies tenant-wide and defaults to `false`. This property is supported in workforce tenants only; it isn't supported in external tenants.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "passwordauthenticationmethodconfiguration-get-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/passwordauthenticationmethodconfiguration-get-permissions.md)]

[!INCLUDE [rbac-authentication-methods-policy-apis-read](../includes/rbac-for-apis/rbac-authentication-methods-policy-apis-read.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
GET /policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and a [passwordAuthenticationMethodConfiguration](../resources/passwordauthenticationmethodconfiguration.md) object in the response body.

## Examples

### Request

The following example shows a request.
<!-- {
  "blockType": "request",
  "name": "get_passwordauthenticationmethodconfiguration"
}
-->
``` http
GET https://graph.microsoft.com/beta/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password
```

### Response

The following example shows the response.
>**Note:** The response object shown here might be shortened for readability.
<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.passwordAuthenticationMethodConfiguration"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.passwordAuthenticationMethodConfiguration",
  "id": "Password",
  "allowPasswordChangeAfterSecureSignIn": false
}
```
