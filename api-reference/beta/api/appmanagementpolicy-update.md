---
title: "Update appManagementPolicy"
description: "Update an application management policy."
ms.localizationpriority: medium
author: "aricrowe57"
ms.subservice: "entra-sign-in"
doc_type: "apiPageType"
ms.date: 04/05/2024
---

# Update appManagementPolicy

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update an [appManagementPolicy](../resources/appmanagementpolicy.md) object.

[!INCLUDE [national-cloud-support](../../includes/all-clouds.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "appmanagementpolicy_update" } -->
[!INCLUDE [permissions-table](../includes/permissions/appmanagementpolicy-update-permissions.md)]

[!INCLUDE [rbac-app-auth-method-custom-policy-api-update](../includes/rbac-for-apis/rbac-app-auth-method-custom-policy-api-update.md)]

## HTTP request

<!-- { "blockType": "ignored" } -->

```http
PATCH /policies/appManagementPolicies/{id}
```

## Request headers

| Name          | Description                 |
| :------------ | :-------------------------- |
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
| Content-Type  | application/json. Required. |

## Request body

[!INCLUDE [table-intro](../../includes/update-property-table-intro.md)]

| Property     | Type                                                                     | Description                                                                              |
| :----------- | :----------------------------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| description  | String                                                                   | The description of the policy. Inherited from [policyBase](../resources/policybase.md).  |
| displayName  | String                                                                   | The display name of the policy. Inherited from [policyBase](../resources/policybase.md). |
| isEnabled    | Boolean                                                                  | Denotes whether the policy is enabled.                                                   |
| restrictions | [customAppManagementConfiguration](../resources/customappmanagementconfiguration.md) | Restrictions that apply to an application or service principal object.                   |

## Response

If successful, this method returns a `204 No Content` response code.

## Examples

### Request

The following example shows a request that configures password credentials, key credentials, identifier URIs, redirect URI, credential addition, and foreign service principal credential addition restrictions.


# [HTTP](#tab/http)
<!-- {
  "blockType": "request",
  "name": "update_appManagementPolicy"
}-->

```http
PATCH https://graph.microsoft.com/beta/policies/appManagementPolicies/{id}
Content-Type: application/json

{
    "isEnabled": true,
    "restrictions": {
        "passwordCredentials": [
            {
                "restrictionType": "passwordAddition",
                "maxLifetime": null,
                "restrictForAppsCreatedAfterDateTime": "2021-01-01T10:37:00Z"
            },
            {
                "restrictionType": "passwordLifetime",
                "maxLifetime": "P90D",
                "restrictForAppsCreatedAfterDateTime": "2017-01-01T10:37:00Z"
            },
            {
                "restrictionType": "symmetricKeyAddition",
                "maxLifetime": null,
                "restrictForAppsCreatedAfterDateTime": "2021-01-01T10:37:00Z"
            },
            {
                "restrictionType": "customPasswordAddition",
                "maxLifetime": null,
                "restrictForAppsCreatedAfterDateTime": "2015-01-01T10:37:00Z"
            },
            {
                "restrictionType": "symmetricKeyLifetime",
                "maxLifetime": "P30D",
                "restrictForAppsCreatedAfterDateTime": "2015-01-01T10:37:00Z"
            }
        ],
        "keyCredentials": [
            {
                "restrictionType": "asymmetricKeyLifetime",
                "maxLifetime": "P30D",
                "restrictForAppsCreatedAfterDateTime": "2015-01-01T10:37:00Z"
            },
            {
                "restrictionType": "trustedCertificateAuthority",
                "restrictForAppsCreatedAfterDateTime": "2019-10-19T10:37:00Z",
                "certificateBasedApplicationConfigurationIds": [
                    "eec5ba11-2fc0-4113-83a2-ed986ed13743",
                    "bb8e164b-f9ed-4b98-bc45-65eddc14f4c1"
                ],
                "maxLifetime": null
            }
        ],
        "applicationRestrictions": {
            "identifierUris": {
                "nonDefaultUriAddition": {
                    "restrictForAppsCreatedAfterDateTime": "2024-01-01T10:37:00Z",
                    "excludeAppsReceivingV2Tokens": true,
                    "excludeSaml": true,
                    "excludeActors": {
                        "customSecurityAttributes": [
                            {
                                "@odata.type": "#microsoft.graph.customSecurityAttributeStringValueExemption",
                                "id": "PolicyExemptions_AppManagementExemption",
                                "operator": "equals",
                                "value": "ExemptFromIdentifierUriAdditionRestriction"
                            }
                        ]
                    }
                }
            },
            "redirectUris": {
                "uriWithBlockedScheme": {
                    "state": "enabled",
                    "blockedSchemes": [
                        "http",
                        "ftp"
                    ],
                    "exemptFormats": [
                        "http://example.com/login"
                    ],
                    "web": {
                        "blockedSchemes": [
                            "custom-ftps"
                        ]
                    },
                    "spa": {
                        "blockedSchemes": [
                            "myapp"
                        ],
                        "exemptFormats": [
                            "https://spa.example.com/auth"
                        ]
                    },
                    "publicClient": {
                        "blockedSchemes": [
                            "msauth"
                        ],
                        "exemptFormats": [
                            "https://public.example.com/auth"
                        ]
                    }
                },
                "uriWithoutAllowedScheme": {
                    "state": "enabled",
                    "allowedSchemes": [
                        "https"
                    ],
                    "web": {
                        "allowedSchemes": [
                            "https"
                        ]
                    },
                    "spa": {
                        "allowedSchemes": [
                            "https",
                            "msal"
                        ]
                    },
                    "publicClient": {
                        "allowedSchemes": [
                            "myapp"
                        ]
                    }
                },
                "uriWithBlockedDomain": {
                    "state": "enabled",
                    "blockedDomains": [
                        "contoso-short.com",
                        "tempuri.org"
                    ],
                    "web": {
                        "blockedDomains": [
                            "short.contoso.com"
                        ]
                    },
                    "spa": {
                        "blockedDomains": [
                            "contoso.dev"
                        ]
                    },
                    "publicClient": {
                        "blockedDomains": [
                            "mspreview.contoso.com"
                        ]
                    }
                },
                "uriWithoutAllowedDomain": {
                    "state": "enabled",
                    "allowedDomains": [
                        "contoso.com",
                        "login.microsoftonline.com"
                    ],
                    "web": {
                        "allowedDomains": [
                            "app.contoso.com"
                        ]
                    },
                    "spa": {
                        "allowedDomains": [
                            "spa.contoso.com"
                        ]
                    },
                    "publicClient": {
                        "allowedDomains": [
                            "app://contoso"
                        ]
                    }
                },
                "uriWithWildcard": {
                    "state": "enabled",
                    "excludeFormats": {
                        "excludeWildcardsInPath": true,
                        "excludeWildcardsInPathWithDomains": [
                            "contoso.com",
                            "fabrikam.com"
                        ]
                    }
                }
            }
        },
        "servicePrincipalRestrictions": {
            "credentials": {
                "credentialAddition": {
                    "state": "audit",
                    "restrictForServicePrincipalsCreatedAfterDateTime": "2026-07-01T00:00:00Z",
                    "excludePasswordCredentials": true,
                    "excludeKeyCredentials": false,
                    "excludeSaml": true,
                    "excludeActors": {
                        "customSecurityAttributes": [
                            {
                                "@odata.type": "#microsoft.graph.customSecurityAttributeStringValueExemption",
                                "id": "PolicyExemptions_CredentialAddition",
                                "operator": "equals",
                                "value": "Exempt"
                            }
                        ]
                    }
                },
                "foreignServicePrincipalCredentialAddition": {
                    "state": "enabled",
                    "restrictForServicePrincipalsCreatedAfterDateTime": "2026-07-01T00:00:00Z",
                    "excludeActors": {
                        "customSecurityAttributes": []
                    }
                }
            }
        }
    }
}
```

# [C#](#tab/csharp)
[!INCLUDE [sample-code](../includes/snippets/csharp/update-appmanagementpolicy-csharp-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Go](#tab/go)
[!INCLUDE [sample-code](../includes/snippets/go/update-appmanagementpolicy-go-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Java](#tab/java)
[!INCLUDE [sample-code](../includes/snippets/java/update-appmanagementpolicy-java-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [JavaScript](#tab/javascript)
[!INCLUDE [sample-code](../includes/snippets/javascript/update-appmanagementpolicy-javascript-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PHP](#tab/php)
[!INCLUDE [sample-code](../includes/snippets/php/update-appmanagementpolicy-php-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PowerShell](#tab/powershell)
[!INCLUDE [sample-code](../includes/snippets/powershell/update-appmanagementpolicy-powershell-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Python](#tab/python)
[!INCLUDE [sample-code](../includes/snippets/python/update-appmanagementpolicy-python-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

---

### Response

The following example shows the response.

<!-- {
  "blockType": "response",
  "truncated": true
} -->

```http
HTTP/1.1 204 No Content
```

<!-- uuid: 16cd6b66-4b1a-43a1-adaf-3a886856ed98
2019-02-04 14:57:30 UTC -->
<!-- {
  "type": "#page.annotation",
  "description": "update appManagementPolicies",
  "keywords": "",
  "section": "documentation",
  "tocPath": ""
}-->
