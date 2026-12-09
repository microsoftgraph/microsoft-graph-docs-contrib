---
title: "passwordAuthenticationMethodConfiguration resource type"
description: "Represents tenant-wide settings for password authentication, including whether users registered only for passwordless methods can change their password through My Sign-ins."
author: "janexingms"
ms.date: 11/04/2026
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
---

# passwordAuthenticationMethodConfiguration resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents tenant-wide settings for password authentication in the [authentication methods policy](../resources/authenticationmethodspolicy.md).

Inherits from [authenticationMethodConfiguration](../resources/authenticationmethodconfiguration.md).

Use the **allowPasswordChangeAfterSecureSignIn** property to allow users who are registered only for passwordless authentication methods to change their password through the **My Sign-ins** portal. This setting applies tenant-wide, without group-level or password-profile-level targeting.

Support for properties on this resource varies by tenant type.

|Property|Workforce tenant|External tenant|
|:---|:---|:---|
|**allowPasswordChangeAfterSecureSignIn**|Supported|Not supported|

## Methods

|Method|Return type|Description|
|:---|:---|:---|
|[Get](../api/passwordauthenticationmethodconfiguration-get.md)|[passwordAuthenticationMethodConfiguration](../resources/passwordauthenticationmethodconfiguration.md)|Read the properties of the password authentication method configuration.|
|[Update](../api/passwordauthenticationmethodconfiguration-update.md)|None|Update the password authentication method configuration.|

## Properties

|Property|Type|Description|
|:---|:---|:---|
|allowPasswordChangeAfterSecureSignIn|Boolean|Whether users who are registered only for passwordless authentication methods can change their password through the My Sign-ins portal. The default value is `false`. Not nullable. Applies tenant-wide, without group-level or password-profile-level targeting. Supported in workforce tenants only.|
|excludeTargets|[excludeTarget](../resources/excludetarget.md) collection|Groups of users that are excluded from a policy. Inherited from [authenticationMethodConfiguration](../resources/authenticationmethodconfiguration.md). Doesn't provide targeting for **allowPasswordChangeAfterSecureSignIn**.|
|id|String|The policy name. The value for this configuration is `Password`. Inherited from [authenticationMethodConfiguration](../resources/authenticationmethodconfiguration.md). Read-only.|
|state|authenticationMethodState|The state of the policy. The possible values are: `enabled`, `disabled`. Inherited from [authenticationMethodConfiguration](../resources/authenticationmethodconfiguration.md).|

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "keyProperty": "id",
  "@odata.type": "microsoft.graph.passwordAuthenticationMethodConfiguration",
  "baseType": "microsoft.graph.authenticationMethodConfiguration",
  "openType": false
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.passwordAuthenticationMethodConfiguration",
  "id": "String (identifier)",
  "state": "String",
  "excludeTargets": [
    {
      "@odata.type": "microsoft.graph.excludeTarget"
    }
  ],
  "allowPasswordChangeAfterSecureSignIn": "Boolean"
}
```
