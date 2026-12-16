---
title: "Get tenantAppManagementPolicy"
description: "Read the default tenant policy that applies to applications and service principals objects."
ms.localizationpriority: medium
author: "aricrowe57"
ms.subservice: "entra-sign-in"
doc_type: "apiPageType"
ms.date: 08/09/2024
---

# Get tenantAppManagementPolicy

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Read the properties of a [tenantAppManagementPolicy](../resources/tenantAppManagementPolicy.md) object.

[!INCLUDE [national-cloud-support](../../includes/all-clouds.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "tenantappmanagementpolicy_get" } -->
[!INCLUDE [permissions-table](../includes/permissions/tenantappmanagementpolicy-get-permissions.md)]

[!INCLUDE [rbac-app-auth-method-policy-api-get](../includes/rbac-for-apis/rbac-app-auth-method-policy-api-get.md)]

## HTTP request

<!-- { "blockType": "ignored" } -->

```http
GET /policies/defaultAppManagementPolicy
```

## Request headers

| Name          | Description               |
| :------------ | :------------------------ |
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|

## Request body

Don't supply a request body for this method.

## Response

If successful, this method returns a `200 OK` response code and the requested [defaultAppManagementPolicy](../resources/tenantAppManagementPolicy.md) object in the response body.

## Examples

### Request

The following example shows a request.


# [HTTP](#tab/http)
<!-- {
  "blockType": "request",
  "name": "get_tenantAppManagementPolicy"
}-->

```msgraph-interactive
GET https://graph.microsoft.com/beta/policies/defaultAppManagementPolicy
```

# [C#](#tab/csharp)
[!INCLUDE [sample-code](../includes/snippets/csharp/get-tenantappmanagementpolicy-csharp-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Go](#tab/go)
[!INCLUDE [sample-code](../includes/snippets/go/get-tenantappmanagementpolicy-go-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Java](#tab/java)
[!INCLUDE [sample-code](../includes/snippets/java/get-tenantappmanagementpolicy-java-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [JavaScript](#tab/javascript)
[!INCLUDE [sample-code](../includes/snippets/javascript/get-tenantappmanagementpolicy-javascript-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PHP](#tab/php)
[!INCLUDE [sample-code](../includes/snippets/php/get-tenantappmanagementpolicy-php-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PowerShell](#tab/powershell)
[!INCLUDE [sample-code](../includes/snippets/powershell/get-tenantappmanagementpolicy-powershell-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Python](#tab/python)
[!INCLUDE [sample-code](../includes/snippets/python/get-tenantappmanagementpolicy-python-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

---

### Response

The following is an example of the response that shows the default tenant app management policy.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.tenantAppManagementPolicy"
} -->

```http
HTTP/1.1 200 OK
Content-type: application/json

{
    "@odata.context": "https://graph.microsoft.com/beta/$metadata#policies/defaultAppManagementPolicy/$entity",
    "@odata.id": "https://graph.microsoft.com/v2/927c6607-8060-4f4a-a5f8-34964ac78d70/defaultAppManagementPolicy/00000000-0000-0000-0000-000000000000",
    "id": "00000000-0000-0000-0000-000000000000",
    "displayName": "Default app management tenant policy",
    "description": "Default tenant policy that enforces app management restrictions on applications and service principals. To apply policy to targeted resources, create a new policy under appManagementPolicies collection.",
    "isEnabled": true,
    "applicationRestrictions": {
        "passwordCredentials": [],
        "keyCredentials": [],
        "identifierUris": {
          "nonDefaultUriAddition": null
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
        "passwordCredentials": [],
        "keyCredentials": [],
        "credentials": {
            "credentialAddition": {
                "state": "enabled",
                "isStateSetByMicrosoft": false,
                "restrictForServicePrincipalsCreatedAfterDateTime": "2026-07-01T00:00:00Z",
                "excludePasswordCredentials": true,
                "excludeKeyCredentials": false,
                "excludeSaml": true,
                "excludeActors": {
                    "customSecurityAttributes": []
                }
            },
            "foreignServicePrincipalCredentialAddition": {
                "state": "enabled",
                "isStateSetByMicrosoft": false,
                "restrictForServicePrincipalsCreatedAfterDateTime": "2026-07-01T00:00:00Z",
                "excludeActors": {
                    "customSecurityAttributes": []
                }
            }
        }
    }
}
```

<!-- uuid: 16cd6b66-4b1a-43a1-adaf-3a886856ed98
2019-02-04 14:57:30 UTC -->
<!-- {
  "type": "#page.annotation",
  "description": "Get tenantAppManagementPolicy",
  "keywords": "",
  "section": "documentation",
  "tocPath": ""
}-->

