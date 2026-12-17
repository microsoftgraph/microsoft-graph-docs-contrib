---
title: "appManagementCredentialAdditionRestriction resource type"
description: "Represents the abstract base type for service principal credential-addition restrictions in app management policies."
author: "petrdousek-microsoft"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
ms.date: 09/02/2026
---

# appManagementCredentialAdditionRestriction resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents the common shape of credential-addition restrictions configured through the **credentialAddition** and **foreignServicePrincipalCredentialAddition** properties of [servicePrincipalCredentialConfiguration](../resources/serviceprincipalcredentialconfiguration.md).

This abstract complex type can't be instantiated directly. Use one of the following derived types, distinguished by `@odata.type`:

- [servicePrincipalCredentialAdditionRestriction](../resources/serviceprincipalcredentialadditionrestriction.md)
- [foreignServicePrincipalCredentialAdditionRestriction](../resources/foreignserviceprincipalcredentialadditionrestriction.md)

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| excludeActors | [appManagementPolicyActorExemptions](../resources/appmanagementpolicyactorexemptions.md) | Custom security attribute conditions that exempt calling users or service principals from this restriction when they add credentials to a target service principal. Exemptions apply only to the restriction instance that declares them. |
| isStateSetByMicrosoft | Boolean | `true` if Microsoft set the **state** value as a secure-by-default managed setting; otherwise, `false`. Read-only. |
| restrictForServicePrincipalsCreatedAfterDateTime | DateTimeOffset | If set, applies the restriction only to service principals created after this timestamp in the tenant that contains them. A `null` value applies the restriction to all otherwise-in-scope service principals, regardless of creation time. |
| state | [appManagementRestrictionState](../resources/enums.md#appmanagementrestrictionstate-values) | Indicates whether the restriction is evaluated and enforced. The possible values are: `enabled`, `disabled`, `unknownFutureValue`, `audit`. Use the `Prefer: include-unknown-enum-members` request header to get the following value in this [evolvable enumeration](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `audit`. If `enabled`, the restriction is evaluated and enforced. If `disabled`, it isn't evaluated or enforced. If `audit`, the restriction is evaluated and the result is recorded, but the restriction isn't enforced. |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- { "blockType": "resource", "@odata.type": "microsoft.graph.appManagementCredentialAdditionRestriction" } -->

```json
{
  "@odata.type": "#microsoft.graph.appManagementCredentialAdditionRestriction",
  "excludeActors": {
    "@odata.type": "microsoft.graph.appManagementPolicyActorExemptions"
  },
  "isStateSetByMicrosoft": "Boolean",
  "restrictForServicePrincipalsCreatedAfterDateTime": "String (timestamp)",
  "state": "String"
}
```
