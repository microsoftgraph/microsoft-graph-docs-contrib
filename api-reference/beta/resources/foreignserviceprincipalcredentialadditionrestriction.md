---
title: "foreignServicePrincipalCredentialAdditionRestriction resource type"
description: "Represents a restriction that blocks adding credentials to foreign-tenant service principals."
author: "petrdousek-microsoft"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
ms.date: 09/02/2026
---

# foreignServicePrincipalCredentialAdditionRestriction resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents a restriction that blocks the addition of all credential types to service principals whose backing application is registered in a different tenant. This derived complex type is used in the **foreignServicePrincipalCredentialAddition** property of [servicePrincipalCredentialConfiguration](../resources/serviceprincipalcredentialconfiguration.md).

Home-tenant service principals are unaffected, and the backing application's multitenant setting doesn't change this determination. Inherits from [appManagementCredentialAdditionRestriction](../resources/appmanagementcredentialadditionrestriction.md).

## Methods

None.

## Properties

| Property | Type | Description |
| :--- | :--- | :--- |
| excludeActors | [appManagementPolicyActorExemptions](../resources/appmanagementpolicyactorexemptions.md) | Custom security attribute conditions that exempt calling users or service principals from this restriction when they add credentials to a target service principal. Exemptions apply only to the restriction instance that declares them. Inherited from [appManagementCredentialAdditionRestriction](../resources/appmanagementcredentialadditionrestriction.md). |
| isStateSetByMicrosoft | Boolean | `true` if Microsoft set the **state** value as a secure-by-default managed setting; otherwise, `false`. Read-only. Inherited from [appManagementCredentialAdditionRestriction](../resources/appmanagementcredentialadditionrestriction.md). |
| restrictForServicePrincipalsCreatedAfterDateTime | DateTimeOffset | If set, applies the restriction only to service principals created after this timestamp in the tenant that contains them. A `null` value applies the restriction to all otherwise-in-scope service principals, regardless of creation time. Inherited from [appManagementCredentialAdditionRestriction](../resources/appmanagementcredentialadditionrestriction.md). |
| state | [appManagementRestrictionState](../resources/enums.md#appmanagementrestrictionstate-values) | Indicates whether the restriction is evaluated and enforced. The possible values are: `enabled`, `disabled`, `unknownFutureValue`, `audit`. Use the `Prefer: include-unknown-enum-members` request header to get the following value in this [evolvable enumeration](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `audit`. If `enabled`, the restriction is evaluated and enforced. If `disabled`, it isn't evaluated or enforced. If `audit`, the restriction is evaluated and the result is recorded, but the restriction isn't enforced. Inherited from [appManagementCredentialAdditionRestriction](../resources/appmanagementcredentialadditionrestriction.md). |

## Relationships

None.

## JSON representation

The following JSON representation shows the resource type.

<!-- { "blockType": "resource", "@odata.type": "microsoft.graph.foreignServicePrincipalCredentialAdditionRestriction" } -->

```json
{
  "@odata.type": "#microsoft.graph.foreignServicePrincipalCredentialAdditionRestriction",
  "excludeActors": {
    "@odata.type": "microsoft.graph.appManagementPolicyActorExemptions"
  },
  "isStateSetByMicrosoft": "Boolean",
  "restrictForServicePrincipalsCreatedAfterDateTime": "String (timestamp)",
  "state": "String"
}
```
