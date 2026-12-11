---
title: "Update authenticationFeatureTogglePolicy"
description: "Update the tenant's authentication feature toggle policy."
author: "aygulsalahli"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: apiPageType
ms.date: 11/19/2026
---

# Update authenticationFeatureTogglePolicy

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update the **kerberosChannelBinding** setting of the [authenticationFeatureTogglePolicy](../resources/authenticationfeaturetogglepolicy.md) for the authenticated tenant.

This method updates the existing singleton policy; it doesn't create a policy or support upsert. Settings are scalar properties, not child resources.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "authenticationfeaturetogglepolicy_update" } -->
[!INCLUDE [permissions-table](../includes/permissions/authenticationfeaturetogglepolicy-update-permissions.md)]

[!INCLUDE [rbac-authentication-feature-toggle-policy-write](../includes/rbac-for-apis/rbac-authentication-feature-toggle-policy-apis-write.md)]

## HTTP request

<!-- { "blockType": "ignored" } -->
```http
PATCH /policies/authenticationFeatureTogglePolicy
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

In the request body, supply a JSON representation of the properties to update.

|Property|Type|Description|
|:---|:---|:---|
|kerberosChannelBinding|[featureToggleState](../resources/authenticationfeaturetogglepolicy.md#featuretogglestate-values)|Optional. The tenant-wide Kerberos channel-binding enforcement state. The accepted values are `enabled`, `disabled`, `reportOnly`, and `notConfigured`. Values are case-sensitive. The `unknownFutureValue` value is response-only and can't be supplied in a request.|

Omitted settings retain their previous values. An empty JSON object (`{}`) leaves the policy unchanged.

To reset the setting's tenant override to the Microsoft Entra service baseline, supply `notConfigured`. This differs from `disabled`, which turns enforcement off even if the service baseline would enforce it. A `null` value doesn't reset the setting and isn't accepted.

Don't supply the read-only **id** property or additional properties. Null or malformed values, duplicate JSON members, unsupported settings, and invalid enum values return `400 Bad Request` without partially applying the update. Property-name casing alone isn't an error; use the canonical name **kerberosChannelBinding**.

ETags and conditional-update semantics aren't exposed.

## Response

If successful, this method returns a `204 No Content` response code and an empty response body.

This method returns `403 Forbidden` if the caller lacks the required permission or delegated role access, `404 Not Found` if the policy is unavailable to the authenticated tenant, or `503 Service Unavailable` if the policy service is unavailable. If a failed or lost response leaves the update outcome uncertain, [read the policy](../api/authenticationfeaturetogglepolicy-get.md) before deciding whether to retry.

## Examples

### Example 1: Turn off enforcement

#### Request

<!-- {
  "blockType": "request",
  "name": "update_authenticationfeaturetogglepolicy_disabled"
}
-->
```http
PATCH https://graph.microsoft.com/beta/policies/authenticationFeatureTogglePolicy
Content-Type: application/json

{
  "kerberosChannelBinding": "disabled"
}
```

#### Response

<!-- {
  "blockType": "response",
  "name": "update_authenticationfeaturetogglepolicy_disabled"
}
-->
```http
HTTP/1.1 204 No Content
```

### Example 2: Evaluate enforcement without blocking authentication

Set **kerberosChannelBinding** to `reportOnly` to continue authentication without enforcement and record the would-be enforcement result in sign-in logs.

#### Request

<!-- {
  "blockType": "request",
  "name": "update_authenticationfeaturetogglepolicy_reportonly"
}
-->
```http
PATCH https://graph.microsoft.com/beta/policies/authenticationFeatureTogglePolicy
Content-Type: application/json

{
  "kerberosChannelBinding": "reportOnly"
}
```

#### Response

<!-- {
  "blockType": "response",
  "name": "update_authenticationfeaturetogglepolicy_reportonly"
}
-->
```http
HTTP/1.1 204 No Content
```

### Example 3: Reset the tenant override

Set **kerberosChannelBinding** to `notConfigured` to reset the setting to the Microsoft Entra service baseline.

#### Request

<!-- {
  "blockType": "request",
  "name": "update_authenticationfeaturetogglepolicy_notconfigured"
}
-->
```http
PATCH https://graph.microsoft.com/beta/policies/authenticationFeatureTogglePolicy
Content-Type: application/json

{
  "kerberosChannelBinding": "notConfigured"
}
```

#### Response

<!-- {
  "blockType": "response",
  "name": "update_authenticationfeaturetogglepolicy_notconfigured"
}
-->
```http
HTTP/1.1 204 No Content
```
