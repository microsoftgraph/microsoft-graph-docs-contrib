---
title: "Update passwordAuthenticationMethodConfiguration"
description: "Update the password authentication method configuration."
author: "janexingms"
ms.date: 11/04/2026
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: apiPageType
---

# Update passwordAuthenticationMethodConfiguration

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update the [passwordAuthenticationMethodConfiguration](../resources/passwordauthenticationmethodconfiguration.md) object in the tenant's [authentication methods policy](../resources/authenticationmethodspolicy.md).

Set **allowPasswordChangeAfterSecureSignIn** to `true` to allow users who are registered only for passwordless authentication methods to change their password through the **My Sign-ins** portal. This setting applies tenant-wide, without group-level or password-profile-level targeting. This property is supported in workforce tenants only; it isn't supported in external tenants.

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- {
  "blockType": "permissions",
  "name": "passwordauthenticationmethodconfiguration-update-permissions"
}
-->
[!INCLUDE [permissions-table](../includes/permissions/passwordauthenticationmethodconfiguration-update-permissions.md)]

[!INCLUDE [rbac-authentication-methods-policy-apis-write](../includes/rbac-for-apis/rbac-authentication-methods-policy-apis-write.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
PATCH /policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

[!INCLUDE [table-intro](../../includes/update-property-table-intro.md)]

Include `@odata.type` with a value of `#microsoft.graph.passwordAuthenticationMethodConfiguration` in the request body.

|Property|Type|Description|
|:---|:---|:---|
|allowPasswordChangeAfterSecureSignIn|Boolean|Whether users who are registered only for passwordless authentication methods can change their password through the My Sign-ins portal. The default value is `false`. Not nullable. If omitted from the request, its existing value remains unchanged. Supported in workforce tenants only.|

## Response

If successful, this method returns a `204 No Content` response code. It doesn't return anything in the response body.

## Examples

### Request

The following example enables password changes through My Sign-ins for users who are registered only for passwordless authentication methods.
<!-- {
  "blockType": "request",
  "name": "update_passwordauthenticationmethodconfiguration"
}
-->
``` http
PATCH https://graph.microsoft.com/beta/policies/authenticationMethodsPolicy/authenticationMethodConfigurations/Password
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.passwordAuthenticationMethodConfiguration",
  "allowPasswordChangeAfterSecureSignIn": true
}
```

### Response

The following example shows the response.
<!-- {
  "blockType": "response"
}
-->
``` http
HTTP/1.1 204 No Content
```
