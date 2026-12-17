---
title: "Microsoft Entra application management policy API overview"
description: "Application management policies allow administrators to set rules on how Entra apps in their tenant can be configured."
ms.localizationpriority: medium
author: "aricrowe57"
ms.subservice: "entra-sign-in"
doc_type: "conceptualPageType"
ms.date: 11/12/2024
---

# Microsoft Entra application management policies API overview

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Application management policies allow IT admins to enforce best practices for how apps in their organizations should be configured. For example, an admin might configure a policy to block the use or limit the lifetime of password secrets, and use the creation date of the object to enforce the policy.

These policies allow organizations to take advantage of the new app security hardening features. By enforcing restrictions that are based on the application or service principal created date, an organization can review their current app security posture, inventory apps, and enforce controls per their resourcing schedules and needs. This approach using the created date allows the organization to enforce the policy for new applications and also apply it to existing applications.

There are two types of policy controls:

- Tenant default policy that applies to all applications or service principals.
- App (application or service principal) management policies that allow individual applications to be included or excluded from the tenant default policy.

## Tenant default app management policy

A tenant default policy is a single object that always exists and is disabled by default. It's defined by the [tenantAppManagementPolicy](tenantappmanagementpolicy.md) resource and enforces restrictions on application vs service principal objects. It contains the following two properties:

- **applicationRestrictions** allows targeting application objects owned by the tenant.
- **servicePrincipalRestrictions** allows targeting service principal objects owned by the tenant.

These properties enable an organization to separately control the configuration of application objects and service principal objects in its tenant.

## App management policy for applications and service principals

App management policies are defined in the [appManagementPolicy](appmanagementpolicy.md) resource, which contains a collection of policies with varying restrictions or different enforcement dates from what's defined in tenant default policy. One of these policies can be assigned to an application or service principal to override the tenant default policy.

When the tenant default policy and an app management policy define the same restriction, the app management policy takes precedence. If a restriction is set on an app management policy in a `disabled` state, that restriction won't apply to apps with that policy linked to them, regardless of what the tenant default policy would normally enforce. If a restriction is set to `enabled`, the restriction is evaluated and enforced. If a restriction is set to `audit`, the restriction is evaluated but not enforced. However, if the app management policy doesn't define any behavior for a certain restriction, it falls back to the tenant default policy's behavior. Only one app management policy can be assigned to an application or service principal.

> [!Note]
> Neither the tenant default nor the app management policies block token issuance for existing applications. An application that doesn't meet the policy requirements continues to work; only the app creation/update operation that violates the policy is blocked.

## What restrictions can be managed in Microsoft Graph?

The application authentication methods policy API offers the following restrictions. [Learn more about configuring these restrictions](/entra/identity/enterprise-apps/configure-app-management-policies).

| Restriction name            | Description                                                             | Examples                                                                                                                                      |
| :-------------------------- | :---------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| asymmetricKeyLifetime       | Enforce a max lifetime range for an asymmetric key (certificate).       | Restrict all new asymmetric key credentials to a maximum of 30 days for applications created after 01/01/2019.                                |
| audiences                   | Restricts creation or promotion of apps based on signInAudience values. | Restrict all new apps from being configured with multi-tenant audience or prevent existing apps from updating their audience to multi-tenant. |
| credentialAddition          | Block all credential additions on service principals.                  | Block credential additions to service principals created after January 1, 2026. |
| customPasswordAddition      | Restrict a custom password secret on application or service principal.  | Restrict all new custom (non-Azure AD generated) password secrets on applications created after 01/01/2015.                                   |
| foreignServicePrincipalCredentialAddition | Block credential additions on service principals whose backing application is registered in another tenant. | Block credential additions to foreign-backed service principals while leaving home-tenant service principals unaffected. |
| nonDefaultUriAddition       | Block new identifier URIs for apps except the "default" URI format.     | Block new identifier URIs for apps unless they are of the format `api://{appId}` or `api://{tenantId}/{appId}`.                               |
| passwordAddition            | Restrict password secrets on applications altogether.                   | Block new passwords on applications created on or after '01/01/2019'.                                                                         |
| passwordLifetime            | Enforce a max lifetime range for a password secret.                     | Restrict all new password secrets to a maximum of 30 days for applications created after 01/01/2015.                                          |
| symmetricKeyAddition        | Restrict symmetric keys on applications.                                | Block new symmetric keys on applications created on or after 01/01/2019.                                                                      |
| symmetricKeyLifetime        | Enforce a max lifetime range for a symmetric key.                       | Restrict all new symmetric keys to a maximum of 30 days for applications created after 01/01/2019.                                            |
| trustedCertificateAuthority | Enforce the list of trusted certificate authorities.                    | Block all new asymmetric key credentials if the issuer is not listed in the trusted certificate authority list.                               |
| uriWithBlockedScheme        | Block specific URI schemes in redirect URIs globally or per platform.   | Block `http` and `ftp` redirect URIs for all apps; allow `msal` only for SPA apps.                                                          |
| uriWithoutAllowedScheme     | Allow only specific URI schemes in redirect URIs.                       | Allow only `https` redirect URIs; permit `myapp` scheme for public client apps.                                                             |
| uriWithBlockedDomain        | Block specific redirect URI domains globally or per platform.           | Block `short.contoso.com` and `tempuri.org` redirect URIs for all apps.                                                                     |
| uriWithoutAllowedDomain     | Allow only specific redirect URI domains.                               | Allow redirect URIs only for `contoso.com` and `login.microsoftonline.com`; permit `app.contoso.com` for web apps.                          |
| uriWithWildcard             | Restrict wildcard usage in redirect URIs with configurable exceptions.  | Block wildcards in redirect URI paths except for `contoso.com` and `fabrikam.com` domains.                                                  |
| uriAdditionWithoutUniqueTenantIdentifier | Block new identifier URIs for apps unless they are one of the [secure formats](https://aka.ms/identifier-uri-policy). | Block new identifier URIs for apps unless they contain a unique tenant identifier like the tenant ID, appId (client ID), or verified domain. |

> [!Note]
> All lifetime restrictions are expressed in ISO-8601 duration format (For example: P4DT12H30M5S).
>
> Applying the **customPasswordAddition** restriction will block any legacy PowerShell modules that add a client-generated password secret to applications or service principals. This restriction does not block Microsoft Entra ID-generated application or service principal password secrets.

### Single vs multi-tenant apps

Depending on whether your app is a single tenant or multitenant app, you apply the policy on either an application or the service principal object as follows:

- For single tenant apps, apply the policy to the application object.
- To restrict multi-tenant apps homed in a customer tenant, apply the policy to the application object.
- To restrict multi-tenant apps provisioned from another tenant, apply the policy to the service principal object.

### Summary of key differences between the tenant default policy and app management policies

| Tenant default policy                                                              | App management policy                                                                                                                                        |
| ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Policy always exists.                                                              | Policy objects can be created or updated to override default policy.                                                                                         |
| Allows only single restriction object definition for all resources.                | Allows multiple policy objects to be defined, but only one can be applied to a resource.                                                                     |
| Allows distinction of restrictions for application objects vs. service principals. | Policy can be applied to either an application or service principal object.                                                                                  |
| Applies all restrictions configured to all apps or service principals.             | Applies the restrictions configured in the resource policy to the specified app or service principal. Anything not defined inherits from the default policy. |

## Requirements

- The least privileged [Microsoft Entra roles](/entra/identity/role-based-access-control/permissions-reference?toc=%2Fgraph%2Ftoc.json) for management of application authentication method policies are Application Administrator and Cloud Application Administrator.

## Related content

- [tenantAppManagementPolicy](tenantappmanagementpolicy.md)
- [appManagementPolicy](appmanagementpolicy.md)
