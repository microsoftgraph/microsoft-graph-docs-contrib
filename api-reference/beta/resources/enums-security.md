---
title: "Security enum values"
description: "Microsoft Graph security subnamespace enumeration values."
doc_type: enumPageType
ms.localizationpriority: medium
ms.subservice: "security"
author: "BenAlfasi"
ms.date: 01/08/2026
---

# Security enum values

Namespace: microsoft.graph.security

### huntingFunctionType values

|Member|
|:---|
|defenderBuiltinFunction|
|logAnalyticsBuiltinFunction|
|defenderSavedFunction|
|logAnalyticsSavedFunction|
|unknownFutureValue|

### antispamDirectionality values

|Member|
|:---|
|unknown|
|inbound|
|outbound|
|intraOrg|
|unknownFutureValue|

### threatType values

|Member|
|:---|
|unknown|
|spam|
|malware|
|phish|
|none|
|unknownFutureValue|

### remediationSeverity values

|Member|
|:---|
|low|
|medium|
|high|
|unknownFutureValue|

### remediationAction values

|Member|
|:---|
|moveToJunk|
|moveToInbox|
|hardDelete|
|softDelete|
|moveToDeletedItems|
|unknownFutureValue|
|moveToQuarantine|

### appInfoCsaStarLevel values 

|Member|
|:---|
|selfAssessment|
|certification|
|attestation|
|cStarAssessment|
|continuousMonitoring|
|unknown|
|unknownFutureValue|

### appInfoDataAtRestEncryptionMethod values 

|Member|
|:---|
|aes|
|bitLocker|
|blowfish|
|des3|
|des|
|rc4|
|rsA|
|notSupported|
|unknown|
|unknownFutureValue|

### appInfoDataRetentionPolicy values 

|Member|
|:---|
|dataRetained|
|deletedImmediately|
|deletedWithinTwoWeeks|
|deletedWithinOneMonth|
|deletedWithinThreeMonths|
|deletedWithinMoreThanThreeMonths|
|unknown|
|unknownFutureValue|

### appInfoFedRampLevel values 

|Member|
|:---|
|high|
|moderate|
|low|
|liSaaS|
|unknown|
|unknownFutureValue|
|notSupported|

### appInfoHolding values 

|Member|
|:---|
|private|
|public|
|unknown|
|unknownFutureValue|

### appInfoPciDssVersion values 

|Member|
|:---|
|v1|
|v2|
|v3|
|v3_1|
|v3_2|
|v3_2_1|
|notSupported|
|unknown|
|unknownFutureValue|
|v4|

### appInfoEncryptionProtocol values 

|Member|
|:---|
|tls1_0|
|tls1_1|
|tls1_2|
|tls1_3|
|notApplicable|
|notSupported|
|unknown|
|unknownFutureValue|
|ssl3|

### appInfoUploadedDataTypes values 

|Member|
|:---|
|documents|
|mediaFiles|
|codingFiles|
|creditCards|
|databaseFiles|
|none|
|unknown|
|unknownFutureValue|

### cloudAppInfoState values 

|Member|
|:---|
|true|
|false|
|unknown|
|unknownFutureValue|

### entityDefinitionInputRole values

|Member|
|:---|
|impacted|
|related|
|unknownFutureValue|

### entityType values 

|Member|
|:---|
|userName|
|ipAddress|
|machineName|
|other|
|unknown|
|unknownFutureValue|

### mailboxConfigurationType values

|Member|
|:---|
|mailForwardingRule|
|owaSettings|
|ewsSettings|
|mailDelegation|
|userInboxRule|
|unknownFutureValue|

### manualAlertEntityType values

|Member|
|:---|
|user|
|device|
|file|
|ip|
|url|
|cloudApplication|
|mailbox|
|securityGroup|
|azureResource|
|amazonResource|
|googleCloudResource|
|oAuthApplication|
|emailMessage|
|emailCluster|
|process|
|registryKey|
|registryValue|
|unknownFutureValue|

### logDataProvider values 

|Member|
|:---|
|barracuda|
|bluecoat|
|checkpoint|
|ciscoAsa|
|ciscoIronportProxy|
|fortigate|
|paloAlto|
|squid|
|zscaler|
|mcafeeSwg|
|ciscoScanSafe|
|juniperSrx|
|sophosSg|
|websenseV75|
|websenseSiemCef|
|machineZoneMeraki|
|squidNative|
|ciscoFwsm|
|microsoftIsaW3C|
|sonicwall|
|sophosCyberoam|
|clavister|
|customParser|
|juniperSsg|
|zscalerQradar|
|juniperSrxSd|
|juniperSrxWelf|
|microsoftConditionalAppAccess|
|ciscoAsaFirepower|
|genericCef|
|genericLeef|
|genericW3C|
|iFilter|
|checkpointXml|
|checkpointSmartViewTracker|
|barracudaNextGenFw|
|barracudaNextGenFwWeblog|
|microsoftDefenderForEndpoint|
|zscalerCef|
|sophosXg|
|iboss|
|forcepoint|
|fortios|
|ciscoIronportWsaIi|
|paloAltoLeef|
|forcepointLeef|
|stormshield|
|contentkeeper|
|ciscoIronportWsaIii|
|checkpointCef|
|corrata|
|ciscoFirepowerV6|
|menloSecurityCef|
|watchguardXtm|
|openSystemsSecureWebGateway|
|wandera|
|unknownFutureValue|

### receiverProtocol values 

|Member|
|:---|
|ftp|
|ftps|
|syslogUdp|
|syslogTcp|
|syslogTls|
|unknownFutureValue|

### trafficType values 

|Member|
|:---|
|downloadedBytes|
|uploadedBytes|
|unknown|
|unknownFutureValue|

### auditLogQueryStatus values

|Member|
|:---|
|notStarted|
|running|
|succeeded|
|failed|
|cancelled|
|unknownFutureValue|

### auditLogUserType values



|Member|
|:---|
|regular|
|reserved|
|admin|
|dcAdmin|
|system|
|application|
|servicePrincipal|
|customPolicy|
|systemPolicy|
|partnerTechnician|
|guest|
|unknownFutureValue|
### actionAfterRetentionPeriod values

| Member                 |
| :--------------------- |
| none                   |
| delete                 |
| startDispositionReview |
| unknownFutureValue     |

### behaviorDuringRetentionPeriod values

| Member                   |
| :----------------------- |
| doNotRetain              |
| retain                   |
| retainAsRecord           |
| retainAsRegulatoryRecord |
| unknownFutureValue       |

## contentFormat values

| Member             |
| :----------------- |
| text               |
| html               |
| markdown           |
| unknownFutureValue |

### defaultRecordBehavior values

| Member             |
| :----------------- |
| startLocked        |
| startUnlocked      |
| unknownFutureValue |

### detectionStatus values

| Member
|:--------------
| detected
| blocked
| prevented
| unknownFutureValue

### detectionRuleStatus values

| Member             |
| :----------------- |
| enabled            |
| disabled           |
| autoDisabled       |
| unknownFutureValue |

### alertGroupingFields values

| Member             |
| :----------------- |
| none               |
| displayName        |
| severity           |
| unknownFutureValue |

### alertGroupingMatchingMethod values

| Member             |
| :----------------- |
| allEntities        |
| ruleOnly           |
| selected           |
| unknownFutureValue |

### eventGroupingKind values

| Member             |
| :----------------- |
| alertPerEvent      |
| singleAlert        |
| unknownFutureValue |

### eventPropagationStatus values

| Member             |
| :----------------- |
| none               |
| inProcessing       |
| failed             |
| success            |
| unknownFutureValue |

### eventStatusType values

| Member             |
| :----------------- |
| pending            |
| error              |
| success            |
| notAvaliable       |
| unknownFutureValue |

### hostPortProtocol values

| Member             |
| :----------------- |
| tcp                |
| udp                |
| unknownFutureValue |

### hostPortStatus values

| Member             |
| :----------------- |
| open               |
| filtered           |
| closed             |
| unknownFutureValue |

### hostReputationClassification values

| Member             |
| :----------------- |
| unknown            |
| neutral            |
| suspicious         |
| malicious          |
| unknownFutureValue |

### hostReputationRuleSeverity values

| Member             |
| :----------------- |
| unknown            |
| low                |
| medium             |
| high               |
| unknownFutureValue |

### indicatorSource values

| Member             |
| :----------------- |
| microsoft          |
| osint              |
| public             |
| unknownFutureValue |

### intelligenceProfileKind values

| Member             |
| :----------------- |
| actor              |
| tool               |
| unknownFutureValue |

### queryType values

| Member             |
| :----------------- |
| files              |
| messages           |
| unknownFutureValue |

### retentionTrigger values

| Member             |
| :----------------- |
| dateLabeled        |
| dateCreated        |
| dateModified       |
| dateOfEvent        |
| unknownFutureValue |

### vulnerabilitySeverity values

| Member             |
| :----------------- |
| none               |
| low                |
| medium             |
| high               |
| critical           |
| unknownFutureValue |

### deviceAssetIdentifier values

| Member                |
|:----------------------|
| deviceId              |
| deviceName            |
| remoteDeviceName      |
| targetDeviceName      |
| destinationDeviceName |
| unknownFutureValue    |

### deviceIdEntityIdentifier values

| Member             |
|:-------------------|
| deviceId           |
| unknownFutureValue |

### disableUserEntityIdentifier values

| Member                      |
|:----------------------------|
| accountSid                  |
| initiatingProcessAccountSid |
| requestAccountSid           |
| onPremSid                   |
| unknownFutureValue          |

### emailEntityIdentifier values

| Member                |
|:----------------------|
| networkMessageId      |
| recipientEmailAddress |
| unknownFutureValue    |

### fileEntityIdentifier values

| Member                  |
|:------------------------|
| sha1                    |
| initiatingProcessSHA1   |
| sha256                  |
| initiatingProcessSHA256 |
| unknownFutureValue      |

### forceUserPasswordResetEntityIdentifier values

| Member                      |
|:----------------------------|
| accountSid                  |
| initiatingProcessAccountSid |
| requestAccountSid           |
| onPremSid                   |
| unknownFutureValue          |

### huntingRuleErrorCode values

| Member                   |
|:-------------------------|
| queryExecutionFailed     |
| queryExecutionThrottling |
| queryExceededResultSize  |
| queryLimitsExceeded      |
| queryTimeout             |
| alertCreationFailed      |
| alertReportNotFound      |
| partialRowsFailed        |
| unknownFutureValue       |
| noImpactedEntity         |

### huntingRuleRunStatus values

| Member             |
|:-------------------|
| running            |
| completed          |
| failed             |
| partiallyFailed    |
| unknownFutureValue |

### incidentGroupingEntityTypes values

| Member              |
| :------------------ |
| none                |
| url                 |
| user                |
| file                |
| machine             |
| ip                  |
| process             |
| mailbox             |
| mailCluster         |
| mailMessage         |
| securityGroup       |
| registryValue       |
| cloudApplication    |
| oAuthApplication    |
| cloudLogonSession   |
| azureResource       |
| amazonResource      |
| googleCloudResource |
| teamsMessage        |
| iotDevice           |
| dns                 |
| aiAgent             |
| unknownFutureValue  |

### isolationType values

| Member             |
|:-------------------|
| full               |
| selective          |
| unknownFutureValue |

### mailboxAssetIdentifier values

| Member                      |
|:----------------------------|
| accountUpn                  |
| fileOwnerUpn                |
| initiatingProcessAccountUpn |
| lastModifyingAccountUpn     |
| targetAccountUpn            |
| senderFromAddress           |
| senderDisplayName           |
| recipientEmailAddress       |
| senderMailFromAddress       |
| unknownFutureValue          |

### markUserAsCompromisedEntityIdentifier values

| Member                           |
|:---------------------------------|
| accountObjectId                  |
| initiatingProcessAccountObjectId |
| servicePrincipalId               |
| recipientObjectId                |
| unknownFutureValue               |

### scopeType values

| Member             |
|:-------------------|
| deviceGroup        |
| unknownFutureValue |

### stopAndQuarantineFileEntityIdentifier values

| Member                |
|:----------------------|
| deviceId              |
| sha1                  |
| initiatingProcessSHA1 |
| unknownFutureValue    |

### userAssetIdentifier values

| Member                      |
|:----------------------------|
| accountObjectId             |
| accountSid                  |
| accountUpn                  |
| accountName                 |
| accountDomain               |
| accountId                   |
| requestAccountSid           |
| requestAccountName          |
| requestAccountDomain        |
| recipientObjectId           |
| processAccountObjectId      |
| initiatingAccountSid        |
| initiatingProcessAccountUpn |
| initiatingAccountName       |
| initiatingAccountDomain     |
| servicePrincipalId          |
| servicePrincipalName        |
| targetAccountUpn            |
| unknownFutureValue          |

### submissionResultCategory values

| Member             |
| :----------------- |
| notJunk            |
| spam               |
| phishing           |
| malware            |
| allowedByPolicy    |
| blockedByPolicy    |
| spoof              |
| unknown            |
| noResultAvailable  |
| unknownFutureValue |
| beingAnalyzed |
| notSubmittedToMicrosoft |
| phishingSimulation |
| allowedDueToOrganizationOverride |
| blockedDueToOrganizationOverride |
| allowedDueToUserOverride |
| blockedDueToUserOverride |
| itemNotfound |
| threatsFound |
| noThreatsFound |
| domainImpersonation |
| userImpersonation |
| brandImpersonation |
| authenticationFailure |
| spoofedBlocked |
| spoofedAllowed |
| reasonLostInTransit |
| bulk |

### antispamTeamsDirection values

| Member |
| :------|
|  unknown   |
|  inbound   |
|  outbound  |
|  intraorg  |
|  unknownFutureValue  |

### teamsDeliveryLocation values

| Member |
| :------|
|  unknown   |
|  teams     |
|  quarantine     |
|  failed    |
|  unknownFutureValue  |

### teamsMessageDeliveryAction values

| Member |
| :------|
|  unknown   |
|  deliveredAsSpam     |
|  delivered |
|  blocked   |
|  replaced  |
|  unknownFutureValue  |

### cloudAttachmentVersion values

|Member|
|:----|
|latest     |
|recent10   |
|recent100  |
|all        |
|unknownFutureValue|

### documentVersion values

|Member|
|:----|
|latest     |
|recent10   |
|recent100  |
|all        |
|unknownFutureValue|

### recipientType values

|Member|
|:---|
|user|
|roleGroup|
|unknownFutureValue|

### contentProcessingErrorType values

|Member|
|:---|
|transient|
|permanent|
|unknownFutureValue|

### dlpAction values

|Member|
|:---|
|notifyUser|
|blockAccess|
|deviceRestriction|
|browserRestriction|
|unknownFutureValue|
|restrictAccess|
|generateAlert|
|generateIncidentReportAction|
|sPBlockAnonymousAccess|
|sPRuntimeAccessControl|
|sPSharingNotifyUser|
|sPSharingGenerateIncidentReport|
|restrictWebGrounding|
|policyTip|

### executionMode values

|Member|
|:---|
|evaluateInline|
|evaluateOffline|
|unknownFutureValue|

### overrideOption values

|Member|
|:---|
|notAllowed|
|allowFalsePositiveOverride|
|allowWithJustification|
|allowWithoutJustification|
|unknownFutureValue|
|allowWithAcknowledgement|

### policyPivotProperty values

|Member|
|:---|
|none|
|activity|
|location|
|unknownFutureValue|

### protectionScopeState values

|Member|
|:---|
|notModified|
|modified|
|unknownFutureValue|

### userActivityTypes values

|Member|
|:---|
|none|
|uploadText|
|uploadFile|
|downloadText|
|downloadFile|
|unknownFutureValue|
|copyToClipboard|
|pasteFromClipboard|
|print|
|accessDebugTools|
|contentFiltering|

### userActivityType values

|Member|
|:---|
|uploadText|
|uploadFile|
|downloadText|
|downloadFile|
|unknownFutureValue|
|copyToClipboard|
|pasteFromClipboard|
|print|
|accessDebugTools|

### labelActionSource values

|Member|
|:---|
|manual|
|automatic|
|recommended|
|none|
|unknownFutureValue|

### sensitivityLabelTarget values

|Member|
|:---|
|email|
|site|
|unifiedGroup|
|teamwork|
|unknownFutureValue|

### applicationMode values

|Member|
|:---|
|manual|
|automatic|
|recommended|

### restrictionAction values

|Member|
|:---|
|warn|
|audit|
|block|

### action values

|Member|
|:---|
|disable|
|enable|
|forcePasswordReset|
|revokeAllSessions|
|requireUserToSignInAgain|
|markUserAsCompromised|
|unknownFutureValue|

### alertStatus values

|Member|
|:---|
|unknown|
|new|
|inProgress|
|resolved|
|unknownFutureValue|

### identityProvider values

|Member|
|:---|
|entraID|
|activeDirectory|
|okta|
|unknownFutureValue|

### sensorCandidateActivationMode values

|Member|
|:---|
|manual|
|automated|
|unknownFutureValue|

### migrationState values

|Member|
|:---|
|readyForMigration|
|notReadyForMigration|
|upToDate|
|migrationFailed|
|migrating|
|unknownFutureValue|

### sensorHealthStatus values

|Member|
|:---|
|healthy|
|notHealthyLow|
|notHealthyMedium|
|notHealthyHigh|
|unknownFutureValue|

### sensorType values

|Member|
|:---|
|adConnectIntegrated|
|adcsIntegrated|
|adfsIntegrated|
|domainControllerIntegrated|
|domainControllerStandalone|
|unknownFutureValue|

### serviceStatus values

|Member|
|:---|
|stopped|
|starting|
|running|
|disabled|
|onboarding|
|unknown|
|unknownFutureValue|

### serviceSource values

|Member|
|:---|
|unknown|
|microsoftDefenderForEndpoint|
|microsoftDefenderForIdentity|
|microsoftDefenderForCloudApps|
|microsoftDefenderForOffice365|
|microsoft365Defender|
|azureAdIdentityProtection|
|microsoftAppGovernance|
|dataLossPrevention|
|unknownFutureValue|
|microsoftDefenderForCloud|
|microsoftSentinel|
|microsoftThreatIntelligence|
|microsoftSecurityForAI|

### environmentKind values 

|Member|
|:---|
|azureSubscription|
|awsOrganization|
|awsAccount|
|gcpOrganization|
|gcpProject|
|dockersHubOrganization|
|devOpsConnection|
|azureDevOpsOrganization|
|gitHubOrganization|
|gitLabGroup|
|jFrogArtifactory|
|unknownFutureValue|

### deviceType values

| Member                     |
| :--------------------------|
| domainController |
| adfs |
| adcs |
| entraConnect |
| unknownFutureValue |

<!--
{
  "type": "#page.annotation",
  "namespace": "microsoft.graph.security"
}
-->
