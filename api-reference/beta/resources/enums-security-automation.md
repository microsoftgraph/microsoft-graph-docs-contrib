---
title: "Security automation enum values"
description: "Microsoft Graph security automation enumeration values"
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: enumTypes
---

# Microsoft Graph security automation enumeration values

Namespace: microsoft.graph.security.automation

### actionProviderType values

|Member|
|:---|
|microsoft|
|unknownFutureValue|

### actionType values

|Member|
|:---|
|unknown|
|runPlaybook|
|updateAlert|
|sendCaseEmail|
|updateCase|
|createCaseTasks|
|unknownFutureValue|

### booleanConditionOperator values

|Member|
|:---|
|and|
|or|
|unknownFutureValue|

### caseClassification values

|Member|
|:---|
|unknown|
|falsePositive|
|truePositive|
|informationalExpectedActivity|
|unknownFutureValue|

### caseDetermination values

|Member|
|:---|
|unknown|
|apt|
|malware|
|securityPersonnel|
|securityTesting|
|unwantedSoftware|
|other|
|multiStagedAttack|
|compromisedAccount|
|phishing|
|maliciousUserActivity|
|notMalicious|
|notEnoughDataToValidate|
|confirmedActivity|
|lineOfBusinessApplication|
|unknownFutureValue|

### casePriority values

|Member|
|:---|
|veryLow|
|low|
|medium|
|high|
|critical|
|unknownFutureValue|

### caseSeverity values

|Member|
|:---|
|informational|
|low|
|medium|
|high|
|unknownFutureValue|

### caseTaskPriority values

|Member|
|:---|
|low|
|medium|
|high|
|unknownFutureValue|

### caseTaskStatus values

|Member|
|:---|
|new|
|inProgress|
|failed|
|partiallyCompleted|
|skipped|
|completed|
|unknownFutureValue|

### clientInfoType values

|Member|
|:---|
|user|
|application|
|group|
|unknown|
|unknownFutureValue|

### conditionOperator values

|Member|
|:---|
|is|
|isNot|
|contains|
|doesNotContain|
|isAnyOf|
|isNoneOf|
|isBefore|
|isAfter|
|startsWith|
|doesNotStartWith|
|endsWith|
|doesNotEndWith|
|unknownFutureValue|

### propertyArrayChangedChangeType values

|Member|
|:---|
|added|
|unknownFutureValue|

### propertyChangedConditionChangeType values

|Member|
|:---|
|changed|
|changedFrom|
|changedTo|
|unknownFutureValue|

### propertyConditionSupportedProperty values

|Member|
|:---|
|alertTitle|
|alertSeverity|
|alertStatus|
|alertProductName|
|alertCustomDetectionName|
|alertAnalyticRuleId|
|caseType|
|caseDisplayName|
|caseDescription|
|caseClosingNotes|
|caseAssignedTo|
|casePriority|
|caseStatus|
|caseDueDate|
|caseSlaPolicyDictionary|
|caseCustomField|
|caseIncidentTags|
|caseIncidentCategories|
|caseIncidentRelatedAnalyticRuleIds|
|caseIncidentLastModifiedBy|
|caseIncidentSeverity|
|caseIncidentCustomDetectionRuleIds|
|caseAlertTitle|
|caseAlertProductName|
|caseEvidenceUserAadTenantId|
|caseEvidenceUserAzureAdUserId|
|caseEvidenceUserAccountName|
|caseEvidenceUserDomainName|
|caseEvidenceUserUserPuid|
|caseEvidenceUserUserSid|
|caseEvidenceUserActiveDirectoryObjectGuid|
|caseEvidenceUserUserPrincipalName|
|caseEvidenceAzureResourceResourceId|
|caseEvidenceAzureResourceSubscriptionId|
|caseEvidenceCloudApplicationAppId|
|caseEvidenceCloudApplicationDisplayName|
|caseEvidenceDnsDomainName|
|caseEvidenceFileFilePath|
|caseEvidenceFileFileName|
|caseEvidenceFileHashValue|
|caseEvidenceDeviceAzureAdDeviceId|
|caseEvidenceDeviceHostName|
|caseEvidenceDeviceNTDomain|
|caseEvidenceDeviceVersion|
|caseEvidenceIoTDeviceDeviceId|
|caseEvidenceIoTDeviceDeviceName|
|caseEvidenceIoTDeviceDeviceType|
|caseEvidenceIoTDeviceManufacturer|
|caseEvidenceIoTDeviceModel|
|caseEvidenceIoTDeviceOperatingSystem|
|caseEvidenceIpIpAddress|
|caseEvidenceMailboxDisplayName|
|caseEvidenceMailboxPrimaryAddress|
|caseEvidenceMailboxUpn|
|caseEvidenceAnalyzedMessageDeliveryAction|
|caseEvidenceAnalyzedMessageDeliveryLocation|
|caseEvidenceAnalyzedMessageRecipientEmailAddress|
|caseEvidenceAnalyzedMessageSenderIp|
|caseEvidenceAnalyzedMessageSubject|
|caseEvidenceAnalyzedMessageP1Sender|
|caseEvidenceAnalyzedMessageP2Sender|
|caseEvidenceMalwareCategory|
|caseEvidenceMalwareName|
|caseEvidenceProcessProcessCommandLine|
|caseEvidenceProcessProcessId|
|caseEvidenceRegistryKeyRegistryKey|
|caseEvidenceRegistryValueRegistryValue|
|caseEvidenceUrlUrl|
|caseIncidentClassification|
|unknownFutureValue|

### resourceType values

|Member|
|:---|
|alert|
|case|
|unknownFutureValue|

### triggerEventType values

|Member|
|:---|
|created|
|updated|
|unknownFutureValue|

### updateAlertClassification values

|Member|
|:---|
|falsePositive|
|truePositive|
|informationalExpectedActivity|
|unknownFutureValue|

### updateAlertDetermination values

|Member|
|:---|
|malware|
|securityTesting|
|unwantedSoftware|
|other|
|multiStagedAttack|
|compromisedAccount|
|phishing|
|maliciousUserActivity|
|notMalicious|
|notEnoughDataToValidate|
|confirmedActivity|
|lineOfBusinessApplication|
|unknownFutureValue|

### updateAlertStatus values

|Member|
|:---|
|new|
|inProgress|
|resolved|
|unknownFutureValue|

<!-- {
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security.automation"
}
-->
