---
title: "Supported properties and operators for security automation rule conditions"
description: "Find the properties, operators, and condition types to use in Microsoft Graph security automation rules."
author: "idansabov"
ms.date: 11/22/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: conceptualPageType
---

# Supported properties and operators for security automation rule conditions

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this reference to choose a property and a compatible operator for your rule. For help choosing a condition type, see [Choose a condition](../resources/security-automation-rules-overview.md#choose-a-condition).

## Alert properties

Alert rules run on alert creation. Use [propertyCondition](../resources/security-automation-propertycondition.md) for all alert properties.

|Property|Operators|
|:---|:---|
|`alertAnalyticRuleId`, `alertCustomDetectionName`, `alertProductName`, `alertSeverity`, `alertStatus`|`is`, `isNot`|
|`alertTitle`|`contains`, `doesNotContain`|

Use the product name as the comparison value, for example `Microsoft Defender for Endpoint`. To match high severity, use `High`.

## Case properties

Case rules run on case creation or update. Every case rule must have one `caseType` condition that uses `is` and selects `Incident`, `Default`, or both without duplicates. Put it at the root of the condition tree or directly in a root `and` group. If you select both types, use only properties and actions that apply to both.

|Property|Case type|Compare the current value|Check a reported change on update|
|:---|:---|:---|:---|
|`caseType`|Either|`propertyCondition`: `is`|Not supported|
|`caseAssignedTo`, `caseStatus`|Either|`propertyCondition`: `is`, `isNot`|`propertyChangedCondition`|
|`caseDescription`, `caseDisplayName`|Either|`propertyCondition`: `contains`, `doesNotContain`|`propertyChangedCondition`|
|`caseDueDate`|Either|`propertyCondition`: `is`, `isBefore`, `isAfter`|Not supported|
|`caseClosingNotes`|`Default`|`propertyCondition`: `contains`, `doesNotContain`|`propertyChangedCondition`|
|`casePriority`|`Default`|`propertyCondition`: `is`, `isNot`|`propertyChangedCondition`|
|`caseIncidentSeverity`|`Incident`|`propertyCondition`: `is`, `isNot`|`propertyChangedCondition`|
|`caseAlertProductName`, `caseAlertTitle`, `caseIncidentCategories`, `caseIncidentCustomDetectionRuleIds`, `caseIncidentRelatedAnalyticRuleIds`|`Incident`|`propertyArrayCondition`: `isAnyOf`, `isNoneOf`|Not supported|
|`caseIncidentTags`|`Incident`|`propertyArrayCondition`: `isAnyOf`, `isNoneOf`|`propertyArrayChangedCondition`: `added` checks for any new value.|
|`caseCustomField`|Select one type|`propertyDynamicCondition`: operators depend on the field type.|`propertyDynamicChangedCondition`|
|`caseSlaPolicyDictionary`|Select one type|Not supported|`propertyDynamicChangedCondition`: `changedFrom` or `changedTo` only.|

For change conditions, use `is` as the **operator** and use **changeType** to choose what change to check. For `changedFrom` and `changedTo`, supply at least one nonblank comparison value. For `changed`, use an empty **propertyValues** collection.

For `casePriority`, use [priority names](../resources/security-automation-propertycondition.md#values-by-property) such as `high`, not numeric strings, for both current-value and change comparisons.

For `caseStatus`, use a status ID valid for every selected case type. See [List case statuses](../api/security-casemanagement-casetypeconfiguration-list-statuses.md). For tag comparisons, use an existing tenant tag.

For custom fields, use `<fieldId>.value` as **propertyPath**. See [List case custom fields](../api/security-casemanagement-casetypeconfiguration-list-customfields.md) to find a field for your selected case type. The current-value operators depend on the field type:

|Custom field type|Operators|
|:---|:---|
|Text|`contains`, `doesNotContain`|
|Number|`is`, `isNot`|
|Date and time|`is`, `isBefore`, `isAfter`|
|Options|`is`, `isAnyOf`|

For a service-level agreement (SLA) policy status change, use `<policyId>.status` and include at most one SLA policy condition per rule.

The property enum also includes `caseIncidentLastModifiedBy` and `caseIncidentClassification`. Don't use these values unless the service supports them. Where supported, `caseIncidentClassification` applies only to case updates with `propertyCondition` or `propertyChangedCondition`.

## Evidence properties

Evidence properties are available only for `Incident` cases. Use [propertyArrayCondition](../resources/security-automation-propertyarraycondition.md) with `isAnyOf` or `isNoneOf`. These comparisons check a flat list of values: two checks don't have to match the same evidence item, and an empty or missing list doesn't match either operator.

|Evidence|Properties|
|:---|:---|
|Analyzed message|`caseEvidenceAnalyzedMessageDeliveryAction`, `caseEvidenceAnalyzedMessageDeliveryLocation`, `caseEvidenceAnalyzedMessageP1Sender`, `caseEvidenceAnalyzedMessageP2Sender`, `caseEvidenceAnalyzedMessageRecipientEmailAddress`, `caseEvidenceAnalyzedMessageSenderIp`, `caseEvidenceAnalyzedMessageSubject`|
|Azure resource|`caseEvidenceAzureResourceResourceId`, `caseEvidenceAzureResourceSubscriptionId`|
|Cloud application|`caseEvidenceCloudApplicationAppId`, `caseEvidenceCloudApplicationDisplayName`|
|Device|`caseEvidenceDeviceAzureAdDeviceId`, `caseEvidenceDeviceHostName`, `caseEvidenceDeviceNTDomain`, `caseEvidenceDeviceVersion`|
|DNS|`caseEvidenceDnsDomainName`|
|File|`caseEvidenceFileFileName`, `caseEvidenceFileFilePath`, `caseEvidenceFileHashValue`|
|IoT device|`caseEvidenceIoTDeviceDeviceId`, `caseEvidenceIoTDeviceDeviceName`, `caseEvidenceIoTDeviceDeviceType`, `caseEvidenceIoTDeviceManufacturer`, `caseEvidenceIoTDeviceModel`, `caseEvidenceIoTDeviceOperatingSystem`|
|IP address|`caseEvidenceIpIpAddress`|
|Mailbox|`caseEvidenceMailboxDisplayName`, `caseEvidenceMailboxPrimaryAddress`, `caseEvidenceMailboxUpn`|
|Malware|`caseEvidenceMalwareCategory`, `caseEvidenceMalwareName`|
|Process|`caseEvidenceProcessProcessCommandLine`, `caseEvidenceProcessProcessId`|
|Registry|`caseEvidenceRegistryKeyRegistryKey`, `caseEvidenceRegistryValueRegistryValue`|
|URL|`caseEvidenceUrlUrl`|
|User|`caseEvidenceUserAadTenantId`, `caseEvidenceUserAccountName`, `caseEvidenceUserActiveDirectoryObjectGuid`, `caseEvidenceUserAzureAdUserId`, `caseEvidenceUserDomainName`, `caseEvidenceUserUserPrincipalName`, `caseEvidenceUserUserPuid`, `caseEvidenceUserUserSid`|
