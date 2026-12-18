---
title: "updateCaseActionPayload resource type"
description: "Defines the case fields to update for a security automation rule action."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# updateCaseActionPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this payload to change fields on the case that triggered the rule. For example, set **priority** and **assignedTo** together in one action on a `Default` case.

Set the [rule action's](../resources/security-automation-ruleaction.md) **actionType** to `updateCase` and use this type in **actionRequestPayload**. Every property is optional, but you must supply at least one effective case-field update; empty collections and notification recipients alone don't update a case. On rule PATCH, omitted settings are preserved, `null` removes a nullable scalar setting, and supplied collections replace the rule configuration rather than the case's current values.

To set a configured text field such as **Review decision**, select one case type in the rule and replace the sample ID with the ID of the text field for that case type. Use [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md) to find it.

<!-- { "blockType": "ignored" } -->
```json
{
  "@odata.type": "#microsoft.graph.security.automation.updateCaseActionPayload",
  "customFields": [
    {
      "@odata.type": "#microsoft.graph.security.automation.customFieldString",
      "fieldId": "11111111-2222-4333-8444-555555555555",
      "value": "Approved"
    }
  ]
}
```

The concrete custom-field type specifies how to interpret the value. The field ID identifies which case field the action sets.

Inherits from [microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|assignedTo|String|The user to assign the case to. The maximum length is 150 characters.|
|caseStatusId|String|The globally unique identifier (GUID) of the built-in or tenant-defined case status to set. Get valid identifiers by using [List case statuses](../api/security-casemanagement-casetypeconfiguration-list-statuses.md).|
|classification|microsoft.graph.security.automation.caseClassification|The classification to set on the case. The possible values are: `unknown`, `falsePositive`, `truePositive`, `informationalExpectedActivity`, `unknownFutureValue` (don't send this value in requests).|
|closingNotes|String|The notes to record when closing the case. The maximum length is 5,000 characters.|
|customFields|[microsoft.graph.security.automation.customField](../resources/security-automation-customfield.md) collection|The configured typed custom field updates for a single selected case type. On PATCH, omit this collection to preserve the configuration or supply an empty collection to remove it without clearing case fields. A nonempty collection requires unique field IDs and non-null typed items with their required values; the collection can't be null.|
|description|String|The description to set on the case. The maximum length is 5,000 characters.|
|determination|microsoft.graph.security.automation.caseDetermination|The determination to set on the case. The possible values are: `unknown`, `apt`, `malware`, `securityPersonnel`, `securityTesting`, `unwantedSoftware`, `other`, `multiStagedAttack`, `compromisedAccount`, `phishing`, `maliciousUserActivity`, `notMalicious`, `notEnoughDataToValidate`, `confirmedActivity`, `lineOfBusinessApplication`, `unknownFutureValue` (don't send this value in requests).|
|displayName|String|The display name to set on the case. The maximum length is 150 characters.|
|dueDateTime|DateTimeOffset|The due date and time to set on the case, in UTC.|
|emailNotificationRecipients|String collection|The optional recipients to notify about an effective update. Provide at most 30 recipients. On PATCH, omit this collection to preserve the configuration or supply an empty collection to remove it. The collection and its elements can't be null.|
|priority|microsoft.graph.security.automation.casePriority|The priority to set on a `Default` case. The possible values are: `veryLow`, `low`, `medium`, `high`, `critical`, `unknownFutureValue` (don't send this value in requests).|
|severity|microsoft.graph.security.automation.caseSeverity|The severity to set on the case. The possible values are: `informational`, `low`, `medium`, `high`, `unknownFutureValue` (don't send this value in requests).|
|summary|String|The summary to set on the case. The maximum length is 5,000 characters.|
|tags|String collection|The tags to add when the action runs. On PATCH, omit this collection to preserve configured additions or supply an empty collection to remove them without clearing case tags. Provide at most 30 non-null tags, each with at most 50 UTF-16 code units after trimming. The service merges existing tags first, trims and deduplicates case-insensitively, and caps the result at 30.|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.updateCaseActionPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.updateCaseActionPayload",
  "displayName": "String",
  "description": "String",
  "assignedTo": "String",
  "priority": "String",
  "caseStatusId": "String",
  "dueDateTime": "String (timestamp)",
  "closingNotes": "String",
  "emailNotificationRecipients": [
    "String"
  ],
  "severity": "String",
  "classification": "String",
  "determination": "String",
  "summary": "String",
  "customFields": [
    {
      "@odata.type": "microsoft.graph.security.automation.customFieldString"
    }
  ],
  "tags": [
    "String"
  ]
}
```
