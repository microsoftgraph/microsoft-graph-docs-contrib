---
title: "authenticationBehaviors resource type"
description: "Authentication behaviors provide applications flexibility in adopting breaking-change behaviors related to token issuance."
author: "medhir"
ms.localizationpriority: medium
ms.subservice: "entra-sign-in"
doc_type: resourcePageType
ms.date: 09/30/2024
---

# authenticationBehaviors resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Describes the authentication behaviors set in the context of an [application](application.md). Authentication behaviors are Boolean flags that provide applications flexibility in adopting breaking-change behaviors related to token issuance. These updated token issuance behaviors can be related to security mitigations, security improvements, or feature deprecations.

Applications can adopt new breaking changes by enabling a behavior (set the behavior to `true`), or continue using preexisting behavior by disabling it (by setting the behavior to `false`). For more information about managing authentication behaviors, see [Manage application authenticationBehaviors](/graph/applications-authenticationbehaviors).

## Properties
|Property|Type|Description|
|:---|:---|:---|
|blockAzureADGraphAccess|Boolean| If `false`, allows the app to have extended access to Azure AD Graph until August 31, 2025 when Azure AD Graph is fully retired. For more information on Azure AD retirement updates, see [June 2024 update on Azure AD Graph API retirement](https://techcommunity.microsoft.com/t5/microsoft-entra-blog/june-2024-update-on-azure-ad-graph-api-retirement/ba-p/4094534).|
|coopEnforcement|Boolean|Indicates whether Cross-Origin-Opener-Policy (COOP) headers are enforced on browser-based authentication responses for the application. Set to `true` to enable enforcement, `false` to temporarily suppress enforcement, or `null` to use the service default. For how-to guidance, see [Control Cross-Origin-Opener-Policy enforcement](/graph/applications-authenticationbehaviors#control-cross-origin-opener-policy-enforcement).|
|extendRefreshTokenLifetime|Boolean|If `true`, the maximum refresh token lifetime is unlimited. Every new refresh token issued from an older refresh token receives a fresh 90-day lifetime. If `false`, the maximum refresh token lifetime is 7 days. After 7 days from the issuance of the first refresh token, refresh tokens can no longer extend their lifetime through re-issuance because the original request timestamp is preserved. If this flag is not set, the default behavior depends on the type: For applications, the maximum lifetime of refresh tokens is unlimited. For [Agent Identities](/entra/agent-id/what-are-agent-identities), the maximum lifetime of refresh tokens is limited to 7 days.|
|removeUnverifiedEmailClaim|Boolean| If `true`, removes the `email` claim from tokens sent to an application when the email address's domain can't be verified. |
|requireClientServicePrincipal|Boolean| If `true`, requires multitenant applications to have a service principal in the resource tenant as part of authorization checks before they're granted access tokens. This property is only modifiable for multitenant resource applications that rely on access from clients without a service principal and had this behavior as set to `false` by Microsoft. Tenant administrators should respond to security advisories sent through Azure Health Service events and the Microsoft 365 message center.|

> [!NOTE]
> The **coopEnforcement** property is available in the global service and the supported national cloud deployments: US Government L4, US Government L5 (DoD), and China operated by 21Vianet.

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.authenticationBehaviors"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.authenticationBehaviors",
  "blockAzureADGraphAccess": "Boolean",
  "coopEnforcement": "Boolean",
  "extendRefreshTokenLifetime": "Boolean",
  "removeUnverifiedEmailClaim": "Boolean",
  "requireClientServicePrincipal": "Boolean"
}
```

## Related content

- [How-to: Manage application authenticationBehaviors](/graph/applications-authenticationbehaviors)
- [Control Cross-Origin-Opener-Policy enforcement](/graph/applications-authenticationbehaviors#control-cross-origin-opener-policy-enforcement)
