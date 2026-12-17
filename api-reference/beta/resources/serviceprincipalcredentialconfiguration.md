---
title: "servicePrincipalCredentialConfiguration resource type"
description: "Contains service principal credential-addition restrictions for default and custom app management policies."
author: "petrdousek-microsoft"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
ms.date: 09/02/2026
---

# servicePrincipalCredentialConfiguration resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Contains the credential-addition restrictions configured in the **credentials** property of [appManagementServicePrincipalConfiguration](../resources/appmanagementserviceprincipalconfiguration.md) for the default tenant-wide app management policy, and in the **credentials** property of [customAppManagementServicePrincipalConfiguration](../resources/customappmanagementserviceprincipalconfiguration.md) for custom app management policies.

For each restriction, an assigned, enabled custom app management policy takes precedence over the tenant default policy. If the custom policy doesn't define that restriction, the tenant default setting applies when the tenant default policy is enabled. An explicitly `disabled` restriction in the custom policy overrides an `enabled` setting for the same restriction in the tenant default policy. For more information, see [App management policy for applications and service principals](../resources/applicationauthenticationmethodpolicy.md#app-management-policy-for-applications-and-service-principals).

After resolving these policy settings, a credential addition is blocked if any applicable enabled restriction blocks it. Exemptions apply independently to each restriction. For example, setting **excludePasswordCredentials** to `true` on **credentialAddition** doesn't exempt password additions from **foreignServicePrincipalCredentialAddition**.

Set a restriction's **state** to `audit` to evaluate it and record the result without enforcing it. Use this dry-run mode to identify credential additions that would be blocked before changing the state to `enabled`. Other applicable enabled restrictions can still block the operation.

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| credentialAddition | [servicePrincipalCredentialAdditionRestriction](../resources/serviceprincipalcredentialadditionrestriction.md) | Restriction that blocks all credential additions to service principals in scope, regardless of where their backing application is registered. |
| foreignServicePrincipalCredentialAddition | [foreignServicePrincipalCredentialAdditionRestriction](../resources/foreignserviceprincipalcredentialadditionrestriction.md) | Restriction that blocks adding credentials only to service principals whose backing application is registered in a different tenant. Home-tenant service principals are unaffected. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- { "blockType": "resource", "@odata.type": "microsoft.graph.servicePrincipalCredentialConfiguration" } -->

```json
{
  "@odata.type": "#microsoft.graph.servicePrincipalCredentialConfiguration",
  "credentialAddition": {
    "@odata.type": "microsoft.graph.servicePrincipalCredentialAdditionRestriction"
  },
  "foreignServicePrincipalCredentialAddition": {
    "@odata.type": "microsoft.graph.foreignServicePrincipalCredentialAdditionRestriction"
  }
}
```
