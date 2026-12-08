---
title: "passwordProfile resource type"
description: "Contains the password profile associated with a user. The **passwordProfile** property of the user entity is a **passwordProfile** object."
ms.localizationpriority: medium
doc_type: resourcePageType
ms.subservice: entra-users
author: "yyuank"
ms.reviewer: "iamut"
ms.date: 04/17/2024
---

# passwordProfile resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Contains the password profile associated with a user. The **passwordProfile** property of the [user](user.md) entity is a **passwordProfile** object. See an example to [Update the passwordProfile of a user](../api/user-update.md#example-3-update-the-passwordprofile-of-a-user-and-reset-their-password).

> [!IMPORTANT]
> Updating **passwordProfile** through Microsoft Graph updates only the user's cloud password in Microsoft Entra ID. It doesn't trigger password writeback to on-premises Active Directory, even when password writeback is enabled. For synchronized users, this can leave the cloud and on-premises passwords out of sync.

Password writeback is handled separately by the self-service password reset (SSPR) service, which updates the on-premises password before updating the cloud password. When password writeback is configured, use [SSPR or the Microsoft Entra admin center](/entra/identity/authentication/concept-sspr-writeback#supported-writeback-operations), or the [resetPassword API](../api/authenticationmethod-resetpassword.md) to reset a synchronized user's password in both directories.

## Properties
| Property       | Type    |Description|
|:---------------|:--------|:----------|
|forceChangePasswordNextSignIn|Boolean|  `true` if the user must change their password on the next sign-in; otherwise `false`. If not set, default is `false`. |
|forceChangePasswordNextSignInWithMfa|Boolean| If `true`, at next sign-in, the user must perform a multifactor authentication (MFA) before being forced to change their password. The behavior is identical to **forceChangePasswordNextSignIn** except that the user is required to first perform a multifactor authentication before password change. After a password change, this property will be automatically reset to `false`. If not set, default is `false`. |
|password|String|The password for the user. This property is required when a user is created. It can be updated, but the user will be required to change the password on the next sign-in. The password must satisfy minimum requirements as specified by the user's **passwordPolicies** property. By default, a strong password is required.|

## Relationships
None.

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "optionalProperties": [

  ],
  "@odata.type": "microsoft.graph.passwordProfile"
}-->

```json
{
  "forceChangePasswordNextSignIn": true,
  "forceChangePasswordNextSignInWithMfa": false,
  "password": "string"
}
```


## Related content

- [Update the passwordProfile of a user](../api/user-update.md#example-3-update-the-passwordprofile-of-a-user-and-reset-their-password)

<!-- uuid: 8fcb5dbc-d5aa-4681-8e31-b001d5168d79
2015-10-25 14:57:30 UTC -->
<!--
{
  "type": "#page.annotation",
  "description": "passwordProfile resource",
  "keywords": "",
  "section": "documentation",
  "tocPath": "",
  "suppressions": []
}
-->


