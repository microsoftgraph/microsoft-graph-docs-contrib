---
title: Get started with Microsoft MCP Server for IT Admins
description: "Register an MCP client app, grant Microsoft Graph permissions, and connect VS Code, GitHub Copilot, Claude, ChatGPT, or another MCP client to Microsoft MCP Server for IT Admins."
author: Licantrop0
ms.author: lucaspol
ms.subservice: ent-mcp-server
ms.topic: get-started
ms.date: 12/09/2026

#customer intent: As a developer or IT administrator, I want to configure my AI client to connect to Microsoft MCP Server for IT Admins so that I can query and manage my tenant's data with natural language.
---

# Get started with Microsoft MCP Server for IT Admins

To use Microsoft MCP Server for IT Admins, register an app for your MCP client in your Microsoft Entra tenant, grant it Microsoft Graph delegated permissions, and configure the client with the server URL and the app's client ID. Clients that support Client ID Metadata Documents (CIMD), such as Claude Code, don't need an app registration.

This article describes how to register and configure an MCP client, connect the supported clients, and migrate from Microsoft MCP Server for Enterprise.

## Prerequisites

- A Microsoft Entra tenant.
- To register the app and grant admin consent, an account with the *Cloud Application Administrator* or *Application Administrator* role.
- For each user of the MCP client, the Microsoft Entra roles needed for the Graph operations they run. The MCP server runs every request with the signed-in user's permissions.

## Register and configure an MCP client

MCP clients that support [CIMD](#clients-that-support-cimd), such as Claude Code, don't need an app registration. Every other client needs an app registration in your tenant. Dynamic Client Registration (DCR) isn't supported.

An administrator completes these steps once per tenant for each client app:

1. In the [Microsoft Entra admin center](https://entra.microsoft.com/#view/Microsoft_AAD_RegisteredApps/CreateApplicationBlade/quickStartType~/null/isMSAApp~/false), register an app for the MCP client. Under **Supported account types**, select **Accounts in this organizational directory only**.
1. Add the redirect URI for your client from the [Supported clients](#supported-clients) table under **Mobile and desktop applications**. Microsoft Entra then treats the app as a public client, so the app doesn't need a client secret. All the clients in the table, including ChatGPT and Claude, connect as public clients.

   Don't add the redirect URI under **Web**. Microsoft Entra treats Web apps as confidential clients and requires a client secret at sign-in. The admin center's **Redirect URIs** box doesn't accept `http://127.0.0.1`. To add it, open the app's **Manifest** and add `http://127.0.0.1` to `publicClient.redirectUris`, keeping any existing entries. For more information, see [Prefer 127.0.0.1 over localhost](/entra/identity-platform/reply-url#prefer-127001-over-localhost).

1. Go to **API permissions** > **Add a permission** > **Microsoft Graph** > **Delegated permissions**, and add:
   - The two [required permissions](#required-permissions).
   - The Graph permissions your scenarios need, such as `User.Read.All`, `Group.ReadWrite.All`, `Policy.Read.All`, or `DeviceManagementManagedDevices.Read.All`. For the full list, see the [Microsoft Graph permissions reference](../permissions-reference.md).
1. [Grant admin consent](/entra/identity/enterprise-apps/grant-admin-consent) for `MCP.Server.Access` and every other permission on the app that requires admin consent. On the **API permissions** page, select **Grant admin consent for \<tenant\>**. Use this page rather than **Consent on behalf of your organization** at client sign-in: the client requests only the two required permissions, so sign-in consent doesn't cover your scenario permissions.
1. (Optional) To allow only selected users, open the app in **Enterprise applications**, set **Assignment required?** to **Yes**, and [assign users or groups](/entra/identity/enterprise-apps/assign-user-or-group-access-portal).
1. Configure your client with the server URL and the app's **Application (client) ID**, as described in [Supported clients](#supported-clients).

Users then sign in with their work account when their client prompts them.

### Clients that support CIMD

A client that supports [Client ID Metadata Documents (CIMD)](https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization#client-id-metadata-documents) identifies itself with its own metadata URL, so you don't register an app or set a client ID.

1. An administrator signs in from the client first and selects **Consent on behalf of your organization** for the [required permissions](#required-permissions).
1. Users can get other Microsoft Graph permissions through step-up consent with the [`request_access`](overview.md#request-missing-permissions) tool. Administrators can also set the client's Graph permissions on its **Agent identity** page in the Microsoft Entra admin center.

To find out which clients support CIMD, see [Supported clients](#supported-clients).

### Required permissions

| Microsoft Graph delegated permission | Purpose |
|--|--|
| [MCP.Server.Access](../permissions-reference.md#mcpserveraccess) | Lets the client call Microsoft MCP Server for IT Admins. Requires admin consent. |
| [User.Read](../permissions-reference.md#userread) | Signs in the user and reads their profile. |

Your MCP client requests only these two permissions when the user signs in. It writes them as OAuth scopes that start with the MCP server's URL. Clients that use OAuth discovery request them automatically. If your client asks you to enter scopes, use this value:

```text
https://mcp.svc.cloud.microsoft/admin/MCP.Server.Access https://mcp.svc.cloud.microsoft/admin/User.Read
```

Don't add your scenario permissions, such as `User.Read.All`, to this value. The MCP server calls Microsoft Graph with the permissions that you consented to on the app registration, so the client doesn't request them separately.

### Configuration values

| Property | Value | Notes |
|--|--|--|
| MCP endpoint | `https://mcp.svc.cloud.microsoft/admin` | Configure in your client. |
| MCP client app ID | The **Application (client) ID** of your app registration | Not needed for [clients that support CIMD](#clients-that-support-cimd). |
| Redirect URI (reply URL) | See [Supported clients](#supported-clients) | Required on your app registration. |
| Scopes | See [Required permissions](#required-permissions) | Most clients discover them automatically. |
| Token endpoint auth method | `client_secret_post` | Required in some clients, such as ChatGPT, even though the app is a public client. Leave the client secret empty. |
| MCP server app ID | `e8c77dc2-69b3-43f4-bc51-3213c9d915b4` | Appears in [Microsoft Graph activity logs](overview.md#logs). You don't provision it in your tenant. |

## Supported clients

Microsoft MCP Server for IT Admins works with any MCP client that supports OAuth with [CIMD](#clients-that-support-cimd) or a preregistered client ID.

Write actions also require a client that supports elicitation on the latest MCP protocol version, [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), which is stateless. In clients without that support, read tools work but the server denies write actions. When a client adopts the latest MCP version, write actions start working without any change on your side. A client that supports write actions can still fall back to an earlier protocol version when it connects, and the server then denies write actions for that connection. For more information, see [Troubleshooting](#troubleshooting).

Clients that use an app registration need their redirect URI under **Mobile and desktop applications**.

| Client | Redirect URI | CIMD | Write actions |
|--|--|--|--|
| Visual Studio Code | `http://localhost` | Not supported | Supported |
| [GitHub Copilot app](https://github.com/github/app) | `http://127.0.0.1` (add it through the manifest) | Not supported | Supported |
| GitHub Copilot CLI | `http://127.0.0.1` (add it through the manifest) | Not supported | Supported |
| Claude Code | Not needed | Supported | Supported |
| ChatGPT | `https://chatgpt.com/connector/oauth/<random_chars>` | Not yet supported | Supported |
| Claude (claude.ai, desktop, and mobile app) | `https://claude.ai/api/mcp/auth_callback` | Not yet supported | Denied: elicitation isn't supported yet |

Microsoft Entra ignores the port when it matches `localhost` and `127.0.0.1` redirect URIs, so clients can use dynamic ports.

Copilot Studio and Microsoft Foundry connect from a server-hosted connector and use a **Web** (confidential client) app registration. Use them for read queries; they aren't listed as supporting write actions. For their setup, see [Use Microsoft MCP Server for IT Admins from Copilot Studio](use-it-admins-mcp-server-copilot-studio.md) and [Use Microsoft MCP Server for IT Admins from Microsoft Foundry](use-it-admins-mcp-server-microsoft-foundry.md).

# [Visual Studio Code](#tab/vscode)

1. [Register an app](#register-and-configure-an-mcp-client) with `http://localhost` as the redirect URI under **Mobile and desktop applications**.
1. In Visual Studio Code, run **MCP: Open User Configuration** from the Command Palette. Add the server to `mcp.json`, and replace the client ID:

   ```json
   {
     "servers": {
       "mcp-admin": {
         "type": "http",
         "url": "https://mcp.svc.cloud.microsoft/admin",
         "oauth": {
           "clientId": "<REGISTERED_APP_CLIENT_ID>"
         }
       }
     }
   }
   ```

1. Start the server from `mcp.json` and sign in with an account from your tenant.

# [GitHub Copilot app](#tab/github-copilot-app)

1. [Register an app](#register-and-configure-an-mcp-client) with `http://127.0.0.1` as the redirect URI. Add it to `publicClient.redirectUris` in the app's manifest, as described in step 2 of [Register and configure an MCP client](#register-and-configure-an-mcp-client).
1. Go to **Customize** > **MCP** > **Add server**, select **HTTP**, and enter:
   - **Name**: `mcp-admin`
   - **URL**: `https://mcp.svc.cloud.microsoft/admin`
   - **OAuth Client ID**: the client ID of your registered app
1. Select **Sign in** and sign in with an account from your tenant.

# [GitHub Copilot CLI](#tab/github-copilot-cli)

1. [Register an app](#register-and-configure-an-mcp-client) with `http://127.0.0.1` as the redirect URI. Add it to `publicClient.redirectUris` in the app's manifest, as described in step 2 of [Register and configure an MCP client](#register-and-configure-an-mcp-client).
1. Add the server to `~/.copilot/mcp-config.json`. Put your app's client ID in `oauthClientId`, and set `oauthPublicClient` to `true`:

   ```json
   {
     "mcpServers": {
       "mcp-admin": {
         "type": "http",
         "url": "https://mcp.svc.cloud.microsoft/admin",
         "headers": {},
         "tools": ["*"],
         "oauthClientId": "<REGISTERED_APP_CLIENT_ID>",
         "oauthPublicClient": true
       }
     }
   }
   ```

   You can also run `/mcp add` to enter the connection details interactively, and then add `oauthClientId` and `oauthPublicClient` to the new entry.

1. Sign in with an account from your tenant when prompted.

For more information, see the [GitHub Copilot CLI documentation](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli).

# [Claude Code](#tab/claude-code)

1. Add the server:

   ```bash
   claude mcp add --transport http it-admin-mcp https://mcp.svc.cloud.microsoft/admin
   ```

1. In Claude Code, run `/mcp`, select `it-admin-mcp`, and sign in with an account from your tenant. In each tenant, an administrator signs in first to [grant admin consent](#clients-that-support-cimd).

# [ChatGPT](#tab/chatgpt)

1. In ChatGPT, go to **Settings** > **Apps** > **Create App**. Enter the **Name** and **MCP Server URL** (`https://mcp.svc.cloud.microsoft/admin`), select **OAuth** authentication, and open **Advanced settings**.
1. Under **Registration method**, select **User-Defined OAuth Client** and copy the **Callback URL**.
1. [Register an app](#register-and-configure-an-mcp-client) with the callback URL as the redirect URI under **Mobile and desktop applications**.
1. Back in ChatGPT, enter your app's client ID and leave **OAuth Client Secret** empty. Keep `client_secret_post` as the **Token endpoint auth method**.
1. Confirm the risk notice that ChatGPT shows, select **Create**, and sign in with an account from your tenant.

# [Claude](#tab/claude)

> [!NOTE]
> Claude.ai, Claude Desktop, and the Claude mobile app don't support MCP elicitation yet, so the server denies write actions and only read tools work. For write actions, use Claude Code.

1. [Register an app](#register-and-configure-an-mcp-client) with `https://claude.ai/api/mcp/auth_callback` as the redirect URI under **Mobile and desktop applications**.
1. In Claude, go to **Customize** > **Connectors**, select **+** > **Add custom connector**, and enter the **Name** and **URL** (`https://mcp.svc.cloud.microsoft/admin`).
1. Open **Advanced settings**, enter your app's client ID, and leave the client secret empty.
1. Save the connector, select **Connect**, and sign in with an account from your tenant.

---

## Migrate from Microsoft MCP Server for Enterprise

Microsoft MCP Server for Enterprise (`https://mcp.svc.cloud.microsoft/enterprise`) is deprecated. The `/enterprise` endpoint keeps working for a few months, so you can migrate one client at a time:

1. **Prepare an app registration.** Follow [Register and configure an MCP client](#register-and-configure-an-mcp-client). You can reuse an existing custom app if its redirect URI matches the [Supported clients](#supported-clients) table. The Visual Studio Code default app isn't supported. Clients that support CIMD don't need an app registration; for their consent and permissions, see [Clients that support CIMD](#clients-that-support-cimd).
1. **Map your permissions.** For each `MCP.<permission>` scope your scenarios need, add the matching Microsoft Graph delegated permission `<permission>`. For example, `MCP.User.Read.All` becomes `User.Read.All`. Also add the two [required permissions](#required-permissions).
1. **Grant admin consent** for the new permissions.
1. **Update the client configuration.** Change the URL to `https://mcp.svc.cloud.microsoft/admin` and, unless the client supports CIMD, set your app's client ID.
1. **Sign in again**, so the client gets a token with the new permissions.
1. **Verify** with a read question that the app has permission for, such as "*How many users are in my tenant?*".
1. **Remove the `/enterprise` server entry** from the client. After you migrate all your clients, delete the delegated permission grants that give your client apps the `MCP.*` scopes of **Microsoft MCP Server for Enterprise**. The new endpoint doesn't use these grants, the MCP server service principal, or the Microsoft Entra PowerShell module. Run this [Microsoft Graph PowerShell](/powershell/microsoftgraph/installation) script for each client app ID. It deletes only the grants whose resource is Microsoft MCP Server for Enterprise, so the Microsoft Graph `MCP.Server.Access` permission isn't affected.

   ```powershell
   Connect-MgGraph -Scopes "Application.Read.All", "DelegatedPermissionGrant.ReadWrite.All"

   $clientAppId = "<CLIENT_APP_ID>"
   $client = Get-MgServicePrincipal -Filter "appId eq '$clientAppId'" -Property Id
   $mcpEnterprise = Get-MgServicePrincipal -Filter "appId eq 'e8c77dc2-69b3-43f4-bc51-3213c9d915b4'" -Property Id

   Get-MgOauth2PermissionGrant -Filter "clientId eq '$($client.Id)'" -All |
       Where-Object ResourceId -eq $mcpEnterprise.Id |
       ForEach-Object { Remove-MgOauth2PermissionGrant -OAuth2PermissionGrantId $_.Id }
   ```

## Troubleshooting

| Symptom | Cause and fix |
|--|--|
| `AADSTS50011`: redirect URI mismatch | Add your client's redirect URI from the [Supported clients](#supported-clients) table under **Mobile and desktop applications**. Add `http://127.0.0.1` through the manifest. For Copilot Studio and Microsoft Foundry, add the redirect URL that the connector shows under **Web**. |
| `AADSTS7000218`: the request body must contain `client_assertion` or `client_secret` | The redirect URI is under **Web**, so Microsoft Entra expects a secret. For the clients in the [Supported clients](#supported-clients) table, move it to **Mobile and desktop applications**. For Copilot Studio and Microsoft Foundry, keep it under **Web** and check the connector's client secret or federated credential. |
| `AADSTS650057`: invalid resource | The client's app registration doesn't list the permissions that the client requests. Check that the client is configured with the client ID of your own app registration, not a vendor's app, and that your app has the two [required permissions](#required-permissions). |
| `AADSTS65001`: consent required | [Grant admin consent](#register-and-configure-an-mcp-client) for `MCP.Server.Access` and the other permissions that require it. |
| `AADSTS50105`: user not assigned | **Assignment required?** is set to **Yes** and the user isn't assigned. Assign the user, or one of their groups, to the app. |
| Invalid scope error | The client still uses the Microsoft MCP Server for Enterprise configuration (the `api://e8c77dc2-69b3-43f4-bc51-3213c9d915b4/.default` scope or `MCP.*` scopes such as `MCP.User.Read.All`). Remove the server, add it again with the `/admin` URL, and sign in again. |
| Microsoft Graph returns `403 Forbidden` | The app lacks the Graph permission, or the user lacks the role. Add the permission and grant consent, or let the agent call [`request_access`](overview.md#request-missing-permissions) to request it. |
| Write action denied, or no confirmation prompt | The client doesn't support elicitation on MCP protocol version 2026-07-28. Use a client that supports write actions from the [Supported clients](#supported-clients) table. |
| Write action denied in a client that supports write actions | The client fell back to an earlier MCP protocol version when it connected, so elicitation isn't available. Check the client's MCP logs for the negotiated protocol version, update the client to its latest version, and restart the server connection. |

## Related content

- [Overview of Microsoft MCP Server for IT Admins](overview.md)
- [Sample prompts for Microsoft MCP Server for IT Admins](mcp-server-sample-prompts.md)
- [Microsoft Graph permissions reference](../permissions-reference.md)
