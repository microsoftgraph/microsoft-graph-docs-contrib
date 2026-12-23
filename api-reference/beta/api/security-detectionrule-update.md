---
title: "Update detectionRule"
description: "Update the properties of a detectionRule object."
author: "mmekler"
ms.localizationpriority: medium
ms.subservice: "security"
doc_type: apiPageType
ms.date: 05/25/2026
---

# Update detectionRule

Namespace: microsoft.graph.security

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Update the properties of a [detectionRule](../resources/security-detectionrule.md) object.

[!INCLUDE [national-cloud-support](../../includes/global-only.md)]

## Permissions

Choose the permission or permissions marked as least privileged for this API. Use a higher privileged permission or permissions [only if your app requires it](/graph/permissions-overview#best-practices-for-using-microsoft-graph-permissions). For details about delegated and application permissions, see [Permission types](/graph/permissions-overview#permission-types). To learn more about these permissions, see the [permissions reference](/graph/permissions-reference).

<!-- { "blockType": "permissions", "name": "security_detectionrule_update" } -->
[!INCLUDE [permissions-table](../includes/permissions/security-detectionrule-update-permissions.md)]

[!INCLUDE [rbac-security-detection-rules-apis-write](../includes/rbac-for-apis/rbac-security-detection-rules-apis-write.md)]

## HTTP request

<!-- {
  "blockType": "ignored"
}
-->
``` http
PATCH /security/rules/detectionRules/{detectionRuleId}
```

## Request headers

|Name|Description|
|:---|:---|
|Authorization|Bearer {token}. Required. Learn more about [authentication and authorization](/graph/auth/auth-concepts).|
|Content-Type|application/json. Required.|

## Request body

[!INCLUDE [table-intro](../../includes/update-property-table-intro.md)]

|Property|Type|Description|
|:---|:---|:---|
|description|String|A user-supplied description of the detection rule.|
|detectionAction|[microsoft.graph.security.detectionAction](../resources/security-detectionaction.md)|The actions taken when a detection is made by this rule, including the alert that is created and any automated response actions.|
|displayName|String|The display name of the rule.|
|isEnabled|Boolean|**Deprecated.** Use **status** instead. The `isEnabled` property will be removed from this resource on 2026-10-01.|
|queryCondition|[microsoft.graph.security.queryCondition](../resources/security-querycondition.md)|The advanced hunting query that defines the detection logic of this rule.|
|schedule|[microsoft.graph.security.ruleSchedule](../resources/security-ruleschedule.md)|The triggering schedule of this rule.|
|status|[microsoft.graph.security.detectionRuleStatus](../resources/enums-security.md#detectionrulestatus-values)|The current run status of the rule. The possible values are: `enabled`, `disabled`, `autoDisabled`, `unknownFutureValue`.|

To update the automatic incident correlation setting, specify `true` or `false` for **detectionAction**/**incidentConfiguration**/**isExcludedFromIncidentCorrelation**. A `null` or omitted value leaves the existing setting unchanged.

To update custom alert grouping, specify the complete **detectionAction**/**incidentConfiguration**/**alertGroupingConfiguration** object. Omitting this object preserves the existing custom grouping settings. Custom alert grouping and automatic incident correlation can be updated independently.

To change the lookback window, update **schedule**/**lookback** with an ISO 8601 duration that is at least **schedule**/**frequency**. To change event grouping, update **detectionAction**/**alertTemplate**/**eventGroupingKind** with `alertPerEvent` or `singleAlert`. The `singleAlert` setting groups matching events within one scheduled execution, not across executions.

To update entity mappings, supply **detectionAction**/**alertTemplate**/**entityMappings** with the complete configuration that you want to retain; the supplied configuration replaces the stored mappings, and mapping objects aren't merged individually. Omitting **entityMappings** leaves the stored mappings unchanged. An empty configuration (`"entityMappings": {}`) clears the mappings. Each property value is a query-column name, not a literal identifier. Multiple properties on one mapping object describe the same entity, and the query must return every mapped column. Each mapping must satisfy a supported [identifier group](../resources/security-entitymapping.md) for its type. See [entityMappingConfiguration](../resources/security-entitymappingconfiguration.md).

To change the target Microsoft Sentinel Log Analytics workspace, supply a single workspace ID GUID in **detectionAction**/**organizationalScope**/**logAnalyticsWorkspaceIds**. Omitting **logAnalyticsWorkspaceIds** or providing an empty collection (`[]`) preserves the existing workspace selection. For Microsoft Defender XDR-only queries, any supplied workspace ID is ignored.

## Response

If successful, this method returns a `200 OK` response code and a [microsoft.graph.security.detectionRule](../resources/security-detectionrule.md) object in the response body.

## Examples

### Example 1: Replace entity mappings and identify a Teams message by thread ID

The following example updates the rule from [Create a detectionRule](../api/security-rulesroot-post-detectionrules.md#example-1-create-a-rule-with-dns-registry-key-teams-message-and-ai-agent-mappings). It retains the host mapping and identifies the Teams message by **threadIdColumn** without supplying **teamsMessageSourceIdColumn**. The rule's query already projects `DeviceId` and `ChatThreadId`.

The DNS, registry key, and AI agent mappings aren't included, so they're removed.

#### Request

<!-- {
  "blockType": "request",
  "name": "update_detectionrule_entity_mappings"
}
-->
``` http
PATCH https://graph.microsoft.com/beta/security/rules/detectionRules/entity-investigation
Content-Type: application/json

{
  "detectionAction": {
    "alertTemplate": {
      "entityMappings": {
        "hosts": [
          { "deviceIdColumn": "DeviceId" }
        ],
        "teamsMessages": [
          { "threadIdColumn": "ChatThreadId" }
        ]
      }
    }
  }
}
```

#### Response

The following example shows the response.

> **Note:** The response object shown here is shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.detectionRule"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.security.detectionRule",
  "id": "entity-investigation",
  "detectionAction": {
    "alertTemplate": {
      "entityMappings": {
        "hosts": [
          { "deviceIdColumn": "DeviceId" }
        ],
        "teamsMessages": [
          { "threadIdColumn": "ChatThreadId" }
        ]
      }
    }
  }
}
```

### Example 2: Update lookback window, event grouping, and custom alert grouping

#### Request

The following example updates the lookback window to four hours, groups matching events from each scheduled execution into a single alert, enables custom alert grouping, and excludes the rule's alerts from incident correlation. It also maps multiple host and process identifiers. The existing rule query returns every mapped column.

# [HTTP](#tab/http)
<!-- {
  "blockType": "request",
  "name": "update_detectionrule"
}
-->
``` http
PATCH https://graph.microsoft.com/beta/security/rules/detectionRules/office-encoded-powershell
Content-Type: application/json

{
  "schedule": {
    "frequency": "PT1H",
    "lookback": "PT4H"
  },
  "detectionAction": {
    "alertTemplate": {
      "eventGroupingKind": "singleAlert",
      "entityMappings": {
        "accounts": [
          {
            "nameColumn": "AccountName",
            "ntDomainColumn": "AccountDomain",
            "sidColumn": "AccountSid"
          }
        ],
        "hosts": [
          {
            "deviceIdColumn": "DeviceId",
            "fullNameColumn": "DeviceName",
            "nameColumn": "ShortHostName"
          }
        ],
        "files": [
          {
            "directoryColumn": "FolderPath",
            "nameColumn": "FileName",
            "sha1Column": "SHA1",
            "sha256Column": "SHA256"
          }
        ],
        "processes": [
          {
            "commandLineColumn": "ProcessCommandLine",
            "idColumn": "ProcessId",
            "sha1Column": "SHA1"
          }
        ]
      }
    },
    "incidentConfiguration": {
      "isExcludedFromIncidentCorrelation": true,
      "alertGroupingConfiguration": {
        "isEnabled": true,
        "lookbackDuration": "P1D",
        "matchingMethod": "allEntities",
        "groupByEntities": "none",
        "groupByAlertFields": "none",
        "groupByCustomFields": []
      }
    }
  }
}
```

# [C#](#tab/csharp)
[!INCLUDE [sample-code](../includes/snippets/csharp/update-detectionrule-csharp-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Go](#tab/go)
[!INCLUDE [sample-code](../includes/snippets/go/update-detectionrule-go-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Java](#tab/java)
[!INCLUDE [sample-code](../includes/snippets/java/update-detectionrule-java-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [JavaScript](#tab/javascript)
[!INCLUDE [sample-code](../includes/snippets/javascript/update-detectionrule-javascript-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PHP](#tab/php)
[!INCLUDE [sample-code](../includes/snippets/php/update-detectionrule-php-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [PowerShell](#tab/powershell)
[!INCLUDE [sample-code](../includes/snippets/powershell/update-detectionrule-powershell-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

# [Python](#tab/python)
[!INCLUDE [sample-code](../includes/snippets/python/update-detectionrule-python-snippets.md)]
[!INCLUDE [sdk-documentation](../includes/snippets/snippets-sdk-documentation-link.md)]

---

#### Response

The following example shows the response.

>**Note:** The response object shown here might be shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.detectionRule"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.security.detectionRule",
  "id": "office-encoded-powershell",
  "displayName": "Suspicious encoded PowerShell from Office",
  "description": "Detects encoded PowerShell processes launched by Office applications, a common phishing payload pattern.",
  "status": "enabled",
  "createdBy": "alice@contoso.com",
  "createdDateTime": "2026-05-25T10:15:00Z",
  "lastModifiedBy": "alice@contoso.com",
  "lastModifiedDateTime": "2026-05-28T14:30:00Z",
  "queryCondition": {
    "queryText": "DeviceProcessEvents | where InitiatingProcessFileName in~ ('winword.exe','excel.exe','outlook.exe') | where FileName == 'powershell.exe' | where ProcessCommandLine has '-enc' | extend ShortHostName = tostring(split(DeviceName, '.')[0]) | project Timestamp, DeviceId, ReportId, AccountName, AccountDomain, AccountSid, DeviceName, ShortHostName, FileName, FolderPath, SHA1, SHA256, ProcessId, ProcessCommandLine"
  },
  "schedule": {
    "frequency": "PT1H",
    "lookback": "PT4H"
  },
  "detectionAction": {
    "alertTemplate": {
      "title": "Suspicious encoded PowerShell from Office",
      "description": "An Office app launched an encoded PowerShell command, which may indicate phishing-driven code execution.",
      "severity": "high",
      "eventGroupingKind": "singleAlert",
      "recommendedActions": "Investigate the parent Office document, isolate the device, and review the user's recent email activity.",
      "entityMappings": {
        "accounts": [
          {
            "nameColumn": "AccountName",
            "ntDomainColumn": "AccountDomain",
            "sidColumn": "AccountSid"
          }
        ],
        "hosts": [
          {
            "deviceIdColumn": "DeviceId",
            "fullNameColumn": "DeviceName",
            "nameColumn": "ShortHostName"
          }
        ],
        "files": [
          {
            "directoryColumn": "FolderPath",
            "nameColumn": "FileName",
            "sha1Column": "SHA1",
            "sha256Column": "SHA256"
          }
        ],
        "processes": [
          {
            "commandLineColumn": "ProcessCommandLine",
            "idColumn": "ProcessId",
            "sha1Column": "SHA1"
          }
        ]
      },
      "tactics": [
        {
          "tactic": "Execution",
          "techniques": [
            {
              "technique": "T1059.001"
            }
          ]
        }
      ]
    },
    "automatedActions": {
      "isolateDevices": [
        {
          "deviceIdColumn": "DeviceId",
          "isolationType": "full"
        }
      ],
      "initiateInvestigations": [
        {
          "deviceIdColumn": "DeviceId"
        }
      ]
    },
    "incidentConfiguration": {
      "isExcludedFromIncidentCorrelation": true,
      "alertGroupingConfiguration": {
        "isEnabled": true,
        "lookbackDuration": "P1D",
        "matchingMethod": "allEntities",
        "groupByEntities": "none",
        "groupByAlertFields": "none",
        "groupByCustomFields": []
      }
    }
  }
}
```

### Example 3: Update the target Microsoft Sentinel Log Analytics workspace

#### Request

The following example replaces the target Log Analytics workspace for an existing Sentinel custom detection rule.

<!-- {
  "blockType": "request",
  "name": "update_detectionrule_workspace"
}
-->
``` http
PATCH https://graph.microsoft.com/beta/security/rules/detectionRules/sentinel-failed-logons-secondary-ws
Content-Type: application/json

{
  "detectionAction": {
    "organizationalScope": {
      "logAnalyticsWorkspaceIds": [
        "66666666-7777-8888-9999-000000000000"
      ]
    }
  }
}
```

#### Response

The following example shows the response.

>**Note:** The response object shown here might be shortened for readability.

<!-- {
  "blockType": "response",
  "truncated": true,
  "@odata.type": "microsoft.graph.security.detectionRule"
}
-->
``` http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "@odata.type": "#microsoft.graph.security.detectionRule",
  "id": "sentinel-failed-logons-secondary-ws",
  "displayName": "Repeated failed Windows logons",
  "description": "Detects repeated failed logon attempts in a secondary Microsoft Sentinel Log Analytics workspace.",
  "status": "enabled",
  "createdBy": "alice@contoso.com",
  "createdDateTime": "2026-12-15T10:15:00Z",
  "lastModifiedBy": "alice@contoso.com",
  "lastModifiedDateTime": "2026-12-15T11:30:00Z",
  "queryCondition": {
    "queryText": "SecurityEvent | where EventID == 4625 | summarize FailedLogons = count() by Account, Computer, bin(TimeGenerated, 1h) | where FailedLogons >= 10"
  },
  "schedule": {
    "frequency": "PT1H"
  },
  "detectionAction": {
    "organizationalScope": {
      "logAnalyticsWorkspaceIds": [
        "66666666-7777-8888-9999-000000000000"
      ]
    },
    "alertTemplate": {
      "title": "Repeated failed Windows logons",
      "description": "Multiple failed logon attempts were observed on a host within one hour.",
      "severity": "medium"
    }
  }
}
```
