---
title: "Use the Microsoft Graph security automation integrations API (preview)"
description: "Connect security automation to external services by configuring custom integrations."
author: "idansabov"
ms.date: 11/21/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: conceptualPageType
---

# Use the Microsoft Graph security automation integrations API (preview)

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Configure how security automation connects to an external service, such as a ticketing system. A custom [integration](../resources/security-automation-integration.md) stores the service URL, the authentication method, and any credentials that method requires.

## Configure a ticketing service

Suppose your ticketing service requires HTTP Basic authentication. Set `authenticationType` to `basic` and supply the matching credential type in `credentials`. Replace the example URL, username, and password with the values for your service.

```http
POST https://graph.microsoft.com/beta/security/automation/integrations
Content-Type: application/json

{
  "displayName": "Support ticket service",
  "baseUrl": "https://support.contoso.com/api",
  "authenticationType": "basic",
  "credentials": {
    "@odata.type": "#microsoft.graph.security.automation.integrationBasicCredentials",
    "username": "automation-reader",
    "password": "{password}"
  }
}
```

`201 Created` confirms that Microsoft Graph saved the configuration. The response includes the integration ID and omits the password. Use that ID to check the saved configuration:

```http
GET https://graph.microsoft.com/beta/security/automation/integrations/{integrationId}?$select=displayName,baseUrl,authenticationType,credentials
```

The response includes the ID, display name, service URL, authentication type, and nonsecret credential details such as the username. It doesn't show whether the ticketing service accepted the credentials or whether a ticket was created. See [Create an integration](../api/security-automationroot-post-integrations.md) and [Get an integration](../api/security-automation-integration-get.md) for the full requests and responses.

## Choose an authentication method

Use the method the external service requires, not the method you use to authenticate to Microsoft Graph.

| If the external service requires... | Set `authenticationType` to... |
|:---|:---|
| An API key | `apiKey` |
| A static bearer token | `bearer` |
| A username and password for HTTP Basic authentication | `basic` |
| OAuth 2.0 client credentials | `oauth2ClientCredentials` |
| An OAuth 2.0 access token from an authorization-code flow | `oauth2AuthorizationCode` |
| No authentication | `none` |

See [integration credential types](../resources/security-automation-integrationcredentials.md) for the matching `@odata.type` values and other methods. For `oauth2AuthorizationCode`, supply a token you obtained separately; this API doesn't perform the authorization-code flow.

## Manage integrations

- [List integrations](../api/security-automationroot-list-integrations.md) to discover or count custom integrations.
- [Create or update an integration](../api/security-automation-integration-update.md) to edit the configuration, replace credentials, or create an integration with a GUID you choose.
- [Delete an integration](../api/security-automation-integration-delete.md) when you no longer need its configuration.

## Protect credentials when updating an integration

Omit `credentials` from an update to keep the current credentials. To replace them, send the complete replacement object and set the matching `authenticationType`. Responses never return passwords, tokens, private keys, or other secret fields.

If you change the external service URL, explicitly choose the authentication method and provide replacement credentials, or explicitly choose no authentication. This prevents sending existing credentials to a different destination.

## Related content

- [Microsoft Graph security API overview](../resources/security-api-overview.md)
