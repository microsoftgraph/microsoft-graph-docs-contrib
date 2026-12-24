---
title: "What's new in Microsoft Graph"
description: "Find out what's new in Microsoft Graph APIs, SDKs, documentation, and other resources."
author: "lauragra"
ms.localizationpriority: high
ms.date: 12/11/2026
ms.topic: whats-new
---

# What's new in Microsoft Graph

Microsoft Graph provides a unified programmability model that you can use to access data in Microsoft 365, Windows, and Enterprise Mobility + Security. This article provides information about what's new in Microsoft Graph APIs, documentation, SDKs, and more.

For more detailed API-level updates, see the [Microsoft Graph API changelog](https://developer.microsoft.com/graph/changelog/).

For details about previous updates to Microsoft Graph, see [Microsoft Graph what's new history](../concepts/whats-new-earlier.md).

> [!IMPORTANT]
> Features in _preview_ status are subject to change without notice, and might not be promoted to generally available (GA) status. Don't use preview features in production apps.

## December 2026: New and generally available

### Change notifications

Use the Copilot change notifications API for meetings AI insights to subscribe to notifications for the generation of meeting AI summaries and receive a notification when the summaries are fully generated and available. For more information, see [Get change notifications for Copilot AI insights using Microsoft Graph](/microsoft-365/copilot/extensibility/api/ai-services/change-notifications/aiinsights-changenotifications).

### Device and app management | Cloud printing

- Use the [List jobs](/graph/api/pullprintprinter-list-jobs) and [Get printJob](/graph/api/printjob-get) methods to view the print jobs that are submitted to a [pullPrintPrinter](/graph/api/resources/pullprintprinter) and held until they're released at a member printer.

### Identity and access | Governance

- Added the `warning` member to the **lifecyclePolicyComplianceStatus** enumeration used by the [lifecyclePolicySubjectCompliance](/graph/api/resources/identitygovernance-lifecyclepolicysubjectcompliance) resource to report warning compliance outcomes.

### Microsoft MCP Server for IT Admins

- Updated the [Microsoft MCP Server for IT Admins](/graph/mcp-server/get-started) setup. The server now requires only the `MCP.Server.Access` and `User.Read` delegated permissions, and `EntitlementMgmt-SubjectAccess.ReadWrite` is no longer needed. MCP clients that support Client ID Metadata Documents (CIMD), such as Claude Code, can connect without an app registration.

### Security | Advanced hunting

Clarified that the optional **workspaceId** parameter for [runHuntingQuery](/graph/api/security-security-runhuntingquery) is available only in the global service. This guidance also applies to the [beta action](/graph/api/security-security-runhuntingquery?view=graph-rest-beta&preserve-view=true). The API contract is unchanged.

### Teamwork and communications | Messaging

- Added private-channel support to the [add teamsApp](/graph/api/channel-post-enabledapps) and [remove teamsApp](/graph/api/channel-delete-enabledapps) operations.

## December 2026: New in preview only

### Applications

- Added **extendRefreshTokenLifetime** property on the [authenticationBehaviors](/graph/api/resources/authenticationbehaviors?view=graph-rest-beta&preserve-view=true) resource to extend or shorten the maximum refresh token lifetime.

### Calendars

- The [List calendars](/graph/api/user-list-calendars?view=graph-rest-beta&preserve-view=true) API can also return all shared calendars.

### Device and app management | Cloud PC

- Added the [relocate](/graph/api/cloudpc-relocate?view=graph-rest-beta&preserve-view=true) action and [cloudPcBulkRelocate](/graph/api/resources/cloudpcbulkrelocate?view=graph-rest-beta&preserve-view=true) resource type to move one or more Cloud PCs to a different region or network without modifying their associated provisioning policy.
- Deprecated the `crossRegionDisasterRecoveryReport` member of the [cloudPcDisasterRecoveryReportName](/graph/api/cloudpcreports-retrievecrossregiondisasterrecoveryreport?view=graph-rest-beta&preserve-view=true#cloudpcdisasterrecoveryreportname-values) enumeration type. This enum member is deprecated and will stop returning data on February 16, 2027. Explicit requests using `crossRegionDisasterRecoveryReport` return `400 Bad Request`. Use `disasterRecoveryReport` instead, or omit **reportName** to use its default value.

### Device and app management | Cloud printing

- Use the [List jobs](/graph/api/pullprintprinter-list-jobs?view=graph-rest-beta&preserve-view=true) and [Get printJob](/graph/api/printjob-get?view=graph-rest-beta&preserve-view=true) methods to view the print jobs that are submitted to a [pullPrintPrinter](/graph/api/resources/pullprintprinter?view=graph-rest-beta&preserve-view=true) and held until they're released at a member printer.

### Groups

- Added guidance that **disableNesting** can be set only when you [create a security group](/graph/api/group-post-groups?view=graph-rest-beta&preserve-view=true). Apps setting this property also need the `Group-NestingSupport.ReadWrite.All` permission.

### Identity and access | Governance

- Added documentation for the existing **uniqueName** property on [accessPackage](/graph/api/resources/accesspackage?view=graph-rest-beta&preserve-view=true) and [accessPackageCatalog](/graph/api/resources/accesspackagecatalog?view=graph-rest-beta&preserve-view=true) to assign stable, client-provided names that are unique among resources of the same type within a tenant.

### Identity and access | Identity and sign-in

- Added public-preview documentation for the existing [passwordAuthenticationMethodConfiguration](/graph/api/resources/passwordauthenticationmethodconfiguration?view=graph-rest-beta&preserve-view=true) resource and related methods. Administrators in workforce tenants can read and update a tenant-wide setting that, when enabled, allows users registered only for passwordless authentication methods to change their password through My Sign-ins.

### Identity and access | Partner customer administration

- Added the [filterByCurrentUser](/graph/api/delegatedadmincustomer-filterbycurrentuser?view=graph-rest-beta&preserve-view=true) function to the [delegatedAdminCustomer](/graph/api/resources/delegatedadmincustomer?view=graph-rest-beta&preserve-view=true) resource to discover the customers the signed-in user can administer through GDAP. Select the new **viewpoint** property, of type [delegatedAdminCustomerViewpoint](/graph/api/resources/delegatedadmincustomerviewpoint?view=graph-rest-beta&preserve-view=true), to retrieve the user's distinct assigned role definition IDs, or filter customers by an assigned role.

### Mailbox import and export

- Updated the [archive mailbox documentation](/graph/work-with-archive-mailboxes?view=graph-rest-beta&preserve-view=true#are-immutable-ids-supported-in-archive-mailboxes) to clarify that immutable IDs aren't supported for archive content because items can move internally between the main and auxiliary archive mailboxes.

### Reports | Microsoft 365 usage reports

- Added the [getClipchampActivityUserCounts](/graph/api/reportroot-getclipchampactivityusercounts?view=graph-rest-beta&preserve-view=true), [getClipchampActivityUserCountsTrend](/graph/api/reportroot-getclipchampactivityusercountstrend?view=graph-rest-beta&preserve-view=true), and [getClipchampActivityUserDetail](/graph/api/reportroot-getclipchampactivityuserdetail?view=graph-rest-beta&preserve-view=true) methods to the [reportRoot](/graph/api/resources/reportroot?view=graph-rest-beta&preserve-view=true) resource to retrieve Clipchamp active-user counts, daily activity trends, and user-level activity by offering.

### Security

- Added the **logAnalyticsWorkspaceIds** property to [organizationalScope](/graph/api/resources/security-organizationalscope?view=graph-rest-beta&preserve-view=true) so you can select the Microsoft Sentinel Log Analytics workspace for a custom detection rule.
- Added custom alert grouping settings to [incidentConfiguration](/graph/api/resources/security-incidentconfiguration?view=graph-rest-beta&preserve-view=true) so you can group alerts generated by a custom detection rule by mapped entities, alert fields, or custom fields within a configurable lookback period.
- Added support for mapping multiple identifiers and additional enrichment columns to the same alert entity in [custom detection rules](/graph/api/resources/security-entitymapping?view=graph-rest-beta&preserve-view=true). Use the expanded column mappings and alternative identifier groups when you create or update rules to enrich alerts without creating a separate entity for each identifier.

### Security | Advanced hunting

- Clarified how to pass optional parameters to [getRunHuntingQuery](/graph/api/security-security-getrunhuntingquery?view=graph-rest-beta&preserve-view=true) and interpret the rows and column metadata in [huntingQueryResults](/graph/api/resources/security-huntingqueryresults?view=graph-rest-beta&preserve-view=true). The API contract is unchanged.
- Added the [huntingSavedFunction](/graph/api/resources/security-huntingsavedfunction?view=graph-rest-beta&preserve-view=true) resource type and related methods to list, create, get, update, and delete saved Microsoft Defender XDR hunting functions. Use caller-provided IDs and PATCH upsert for repeatable deployments. Application-only callers can manage shared organizational functions.

### Security | Content management

- Added the `defenderAutomationRule`, `defenderAutomationPlaybook`, and `defenderAutomationIntegration` members to the **repositoryContentType** enumeration. Use them in the **contentTypes** property of [contentManagementRepository](/graph/api/resources/security-contentmanagement-contentmanagementrepository?view=graph-rest-beta&preserve-view=true) to deploy Defender automation content as code.

### Security | Security automation

- Added [security automation rules](/graph/api/resources/security-automation-rules-overview?view=graph-rest-beta&preserve-view=true) in public preview to automate responses to alerts and cases. You can [list rules](/graph/api/security-automationroot-list-rules?view=graph-rest-beta&preserve-view=true) with filtering, sorting, counts, and paging.

### Tasks and plans

- Added the **isFeatured** property to the [task](/graph/api/resources/task?view=graph-rest-beta&preserve-view=true) resource type to feature or unfeature a task. The featured state is shared by all users who can read the task.

### Teamwork and communications | Calls and online meetings

- Deprecated the [call delegation APIs](/graph/api/resources/calldelegation-api-overview?view=graph-rest-beta&preserve-view=true). The APIs will stop returning data on December 31, 2026. For administrative scenarios, use [Get-CsUserCallingSettings](/powershell/module/microsoftteams/get-csusercallingsettings) in Microsoft Teams PowerShell to view delegates and delegators. This cmdlet isn't a drop-in replacement for applications that require a Microsoft Graph REST API. Call delegation in Microsoft Teams isn't deprecated.
- Added support to [subscribe to call events](/graph/changenotifications-for-onlinemeeting#subscribe-to-call-events-across-meetings-channels-and-calls) scoped to a channel or a chat by using the **getAllCallEvents** function, and to [subscribe to per-participant roster changes](/graph/changenotifications-for-onlinemeeting#subscribe-to-per-participant-changes-by-using-getallcalleventsgetallmembers) by using the **getAllCallEvents/getAllMembers** resource.

### Teamwork and communications | Messaging

- Removed the **hasReplies** property of the [chatMessage](/graph/api/resources/chatmessage?view=graph-rest-beta&preserve-view=true) resource in favor of the **@microsoft.graph.hasReplies** instance annotation. The annotation returns `true` or `false` when the existence of replies is known and is omitted when unknown.
- Added the **channelMigrationDetails** property to the [chat](/graph/api/resources/chat?view=graph-rest-beta&preserve-view=true) resource. Use it to identify the channel and team that a chat was migrated to, when the migration occurred, and who initiated it.
- Added the **migrationDetails** property to the [chatMessage](/graph/api/resources/chatmessage?view=graph-rest-beta&preserve-view=true) resource to identify messages that were copied to a channel when their chat was converted to a channel.
- Added the [chatToChannelMigrationEventMessageDetail](/graph/api/resources/chattochannelmigrationeventmessagedetail?view=graph-rest-beta&preserve-view=true) resource type to represent the system event messages that record the migration.
- Added the [channelJoinRequest](/graph/api/resources/channeljoinrequest?view=graph-rest-beta&preserve-view=true) resource type and related methods for channel owners to manage pending requests to join a shared channel.
- Added the [teamJoinRequest](/graph/api/resources/teamjoinrequest?view=graph-rest-beta&preserve-view=true) resource type and related methods for team owners to manage pending requests to join a team.

### Tenants | Tenant governance

- Added documentation for setting a relationship lifetime on a [governance policy template](/graph/api/resources/tenantgovernanceservices-tenantgovernancepolicytemplate?view=graph-rest-beta&preserve-view=true) and requesting renewal through the [existing governance request flow](/graph/api/tenantgovernanceservices-post-governancerequests?view=graph-rest-beta&preserve-view=true).

## November 2026: New and generally available

### Backup and recovery | Microsoft 365 backup and storage

- Added support for retrieving files and folders directly from a single-site, single-document-library artifact with the [sharePointBrowseSession: browse](/graph/api/sharepointbrowsesession-browse) and [oneDriveForBusinessBrowseSession: browse](/graph/api/onedriveforbusinessbrowsesession-browse) methods. Set **optimizedBrowse** to `true` to skip browsing sites and document libraries.
- Added support for in-place granular restore when you create [SharePoint](/graph/api/backuprestoreroot-post-sharepointrestoresessions) and [OneDrive for Business](/graph/api/backuprestoreroot-post-onedriveforbusinessrestoresessions) restore sessions. Use the **@microsoft.graph.conflictBehavior** instance annotation to fail, replace, or rename restored items when items with the same name exist.
- Added request guidance and examples for using **retentionSettings** when you create or update [Exchange](/graph/api/resources/exchangeprotectionpolicy), [OneDrive for Business](/graph/api/resources/onedriveforbusinessprotectionpolicy), and [SharePoint](/graph/api/resources/sharepointprotectionpolicy) protection policies to configure how long backups are retained.
- Added the **error** property to the [granularRestoreArtifactBase](/graph/api/resources/granularrestoreartifactbase) resource and its derived types. Use this property to get error details when a granular restore operation for an individual artifact fails or completes with an error.
- Added audit metadata to the [browseQueryResponseItem](/graph/api/resources/browsequeryresponseitem) resource. Use this metadata to identify when a file or folder was created or last modified and who made the change when you select items for granular restore.
- Added support for tracking backup retention periods and pending retention changes on [protectionUnitBase](/graph/api/resources/protectionunitbase). Use the **backupRetentionPeriodInDays** and **pendingRetentionPeriodChange** properties to monitor protection units as they move between policies with different retention periods.

### Device and app management | Cloud printing

- Added change notifications support for print jobs on a [pullPrintPrinter](/graph/api/resources/pullprintprinter). Subscribe to `print/pullPrintPrinters/{id}/jobs` to get notified when a print job is submitted to the pull print printer and is held for release. For more information, see [Subscribe to change notifications from cloud printing APIs](/graph/universal-print-webhook-notifications).
- Added the [pullPrintPrinter](/graph/api/resources/pullprintprinter) resource type and related methods to create and manage virtual printers. Users can submit print jobs to a pull print printer and release them at a member printer.
- Added support for secure release of print jobs. Set **holdJobsForSecureRelease** on a [printerShare](/graph/api/resources/printershare) to hold submitted jobs, then use [release](/graph/api/printjob-release) to release a job at a printer.

### Identity and access | Directory management

- Added the **isPrivileged** property to the [unifiedRoleDefinition](/graph/api/resources/unifiedroledefinition) resource type. Use it to identify roles that contain sensitive Microsoft Entra resource actions.
- Promoted the **lifecycle** relationship on [user](/graph/api/resources/user) to v1.0 to read guest lifecycle and compliance information.
- Promoted the **lifecycle** relationship on [servicePrincipal](/graph/api/resources/serviceprincipal) from beta to v1.0 to read agent identity lifecycle and compliance information. [agentIdentity](/graph/api/resources/agentidentity) inherits this relationship.
- Promoted the [user: attest](/graph/api/user-attest), [servicePrincipal: attest](/graph/api/serviceprincipal-attest), and [agentIdentity: attest](/graph/api/agentidentity-attest) methods from beta to v1.0 to attest to an identity's continued need.
- Promoted the [addSelfAsSponsor](/graph/api/user-addselfassponsor) and [removeSelfAsSponsor](/graph/api/user-removeselfassponsor) methods on [user](/graph/api/resources/user) from beta to v1.0 for self-service guest sponsorship.

### Identity and access | Governance

- Promoted the **resourceRoleRiskAnalysisResults** property on [accessPackageAssignmentRequest](/graph/api/resources/accesspackageassignmentrequest) from beta to v1.0 to read role-grouped separation-of-duties findings through eligible requestor and approver views. Results include provider report references and violations; empty or withheld results don't establish that access is free of conflicts.
- Promoted SAP Access Control (SAP AC) support for [externalOriginResourceConnector](/graph/api/resources/externaloriginresourceconnector) from beta to v1.0. Use the `sapAc` connector type to configure connections to SAP AC systems for entitlement management.
- Promoted [lifecyclePolicy](/graph/api/resources/identitygovernance-lifecyclepolicy), [agentIdentityLifecyclePolicy](/graph/api/resources/identitygovernance-agentidentitylifecyclepolicy), and [guestLifecyclePolicy](/graph/api/resources/identitygovernance-guestlifecyclepolicy) from beta to v1.0 to manage policy-based governance of agent identities and guest users. Use the **lifecyclePolicies** and **lifecyclePolicyPriorityConfigurations** relationships on [lifecycleWorkflowsContainer](/graph/api/resources/identitygovernance-lifecycleworkflowscontainer) and the [lifecyclePolicyPriorityConfiguration](/graph/api/resources/identitygovernance-lifecyclepolicypriorityconfiguration) resource to manage policies and their evaluation order.
- Promoted the **lifecyclePolicies** relationship on [deletedItemContainer](/graph/api/resources/identitygovernance-deleteditemcontainer) and the [lifecyclePolicy: restore](/graph/api/identitygovernance-lifecyclepolicy-restore) method from beta to v1.0 to retrieve and restore soft-deleted policies.
- Promoted [lifecyclePolicyRule](/graph/api/resources/identitygovernance-lifecyclepolicyrule), [periodicAttestationRule](/graph/api/resources/identitygovernance-periodicattestationrule), [sponsorPresenceRule](/graph/api/resources/identitygovernance-sponsorpresencerule), [inactivityRule](/graph/api/resources/identitygovernance-inactivityrule), [accessPackageAssignmentRequiredRule](/graph/api/resources/identitygovernance-accesspackageassignmentrequiredrule), and [invitationRedemptionRule](/graph/api/resources/identitygovernance-invitationredemptionrule) from beta to v1.0 to define lifecycle compliance requirements.
- Promoted the policy scope types [selectedObjectsSubjectSet](/graph/api/resources/identitygovernance-selectedobjectssubjectset), [allExcludingSpecificObjectsSubjectSet](/graph/api/resources/identitygovernance-allexcludingspecificobjectssubjectset), [allExcludingGroupsSubjectSet](/graph/api/resources/identitygovernance-allexcludinggroupssubjectset), [selectedAgentBuilderPlatformsSubjectSet](/graph/api/resources/identitygovernance-selectedagentbuilderplatformssubjectset), and [allExcludingAgentBuilderPlatformsSubjectSet](/graph/api/resources/identitygovernance-allexcludingagentbuilderplatformssubjectset) from beta to v1.0.
- Promoted [lifecyclePolicyEnforcementAction](/graph/api/resources/identitygovernance-lifecyclepolicyenforcementaction), [deleteOnlyEnforcementAction](/graph/api/resources/identitygovernance-deleteonlyenforcementaction), [disableOnlyEnforcementAction](/graph/api/resources/identitygovernance-disableonlyenforcementaction), [disableThenDeleteEnforcementAction](/graph/api/resources/identitygovernance-disablethendeleteenforcementaction), and [lifecyclePolicyNotificationSettings](/graph/api/resources/identitygovernance-lifecyclepolicynotificationsettings) from beta to v1.0 to configure enforcement and notifications.
- Promoted [lifecyclePolicyReport](/graph/api/resources/identitygovernance-lifecyclepolicyreport), [lifecyclePolicySubjectReport](/graph/api/resources/identitygovernance-lifecyclepolicysubjectreport), [lifecyclePolicyScopeProcessing](/graph/api/resources/identitygovernance-lifecyclepolicyscopeprocessing), and [lifecyclePolicyScopeProcessingAttempt](/graph/api/resources/identitygovernance-lifecyclepolicyscopeprocessingattempt) from beta to v1.0 to report policy evaluation and processing outcomes.
- Promoted the report value types [lifecyclePolicyReference](/graph/api/resources/identitygovernance-lifecyclepolicyreference), [lifecyclePolicySubjectReference](/graph/api/resources/identitygovernance-lifecyclepolicysubjectreference), [lifecyclePolicyUserSubjectReference](/graph/api/resources/identitygovernance-lifecyclepolicyusersubjectreference), [lifecyclePolicyAgentIdentitySubjectReference](/graph/api/resources/identitygovernance-lifecyclepolicyagentidentitysubjectreference), [lifecyclePolicySubjectCompliance](/graph/api/resources/identitygovernance-lifecyclepolicysubjectcompliance), and [lifecyclePolicySubjectEnforcement](/graph/api/resources/identitygovernance-lifecyclepolicysubjectenforcement) from beta to v1.0.
- Promoted [identityLifecycle](/graph/api/resources/identitygovernance-identitylifecycle), [userIdentityLifecycle](/graph/api/resources/identitygovernance-useridentitylifecycle), [agentIdentityLifecycle](/graph/api/resources/identitygovernance-agentidentitylifecycle), [complianceIssue](/graph/api/resources/identitygovernance-complianceissue), and [attestationComplianceIssue](/graph/api/resources/identitygovernance-attestationcomplianceissue) from beta to v1.0 to read lifecycle state and compliance issues.
- Promoted the **agentBuilderPlatforms**, **complianceState**, **lifecyclePolicyRelationship**, **lifecyclePolicyComplianceStatus**, **lifecyclePolicyEnforcementStatus**, **lifecyclePolicyScopeProcessingStatus**, **lifecyclePolicyScopeProcessingAttemptStatus**, **lifecyclePolicyEnforcementActionState**, **lifecyclePolicyNextEnforcementAction**, and **lifecyclePolicySource** enumerations from beta to v1.0. Added the `agentIdentity` member to **subjectType** for agent policy priority configuration.

### Identity and access | Identity and sign-in

- Added the **lastUsedDateTime** property to the [authenticationMethod](/graph/api/resources/authenticationmethod) resource to retrieve the latest successful use when usage data is available. The value is best effort; a `null` or absent value doesn't mean that the method was never used.

### Mail

- Updated national cloud availability in China operated by 21Vianet for the [mailFolder: delta](/graph/api/mailfolder-delta) and [message: delta](/graph/api/message-delta) methods. Use these methods to track incremental changes to mail folders and messages within a mail folder.
- Added the [distributionList](/graph/api/resources/distributionlist) resource type and related methods for managing personal distribution lists in a user's mailbox. Use these APIs to create, read, update, and delete distribution lists, and add or remove members.
- Promoted the [reportMessage](/graph/api/message-reportmessage) method on the [message](/graph/api/resources/message) resource from beta to v1.0. Use this method to report a message as junk, phishing, or not junk, which improves mail filtering.

### Mailbox import and export

- Added the **isHidden** property to the [mailboxFolder](/graph/api/resources/mailboxfolder) resource to identify hidden mailbox folders.
- Use the existing **includeHiddenFolders** query parameter for [listing folders](/graph/api/mailbox-list-folders) and [listing child folders](/graph/api/mailboxfolder-list-childfolders). Set it to `true` to include both hidden and nonhidden folders.

### Microsoft MCP Server for IT Admins

- Updated the [Microsoft MCP Server for IT Admins](/graph/mcp-server/overview) documentation. Microsoft MCP Server for Enterprise is now Microsoft MCP Server for IT Admins at `https://mcp.svc.cloud.microsoft/admin`, and the `/enterprise` endpoint is deprecated. AI agents can now create, update, and delete Microsoft Entra data after the user confirms each change, and read Microsoft Intune data. Setup takes an app registration with Microsoft Graph delegated permissions, and no longer requires provisioning the MCP server or granting its `MCP.*` scopes.

### Security | Data security and compliance

- Applications can now supply one or more sensitivity labels with file content submitted to the [processContent](/graph/api/userdatasecurityandgovernance-processcontent) API by using the **sensitivityLabels** property of [processContentMetadataBase](/graph/api/resources/processcontentmetadatabase).
- Added the `copyToClipboard`, `pasteFromClipboard`, `print`, and `accessDebugTools` members to the **userActivityType** and **userActivityTypes** enumerations in v1.0. These enumerations are used by [activityMetadata](/graph/api/resources/activitymetadata) and [policyScopeBase](/graph/api/resources/policyscopebase) to represent activities evaluated against data protection policies. Use the `Prefer: include-unknown-enum-members` request header to retrieve these values.

### Teamwork and communications | Calls and online meetings

Don't use the **capacity**, **isWaitlistEnabled**, and **isManualApprovalEnabled** properties of the [virtualEventTownhallRegistrationConfiguration](/graph/api/resources/virtualeventtownhallregistrationconfiguration) and [virtualEventWebinarRegistrationConfiguration](/graph/api/resources/virtualeventwebinarregistrationconfiguration) resources. These properties aren't currently supported and return `null` in responses.

## November 2026: New in preview only

### Applications

- Added support for restricting password and certificate additions to service principals through tenant-wide and custom [app management policies](/graph/api/resources/applicationauthenticationmethodpolicy?view=graph-rest-beta&preserve-view=true). Use these restrictions to target service principals regardless of where their backing application is registered, or only those whose backing application is registered in another tenant.

### Backup and recovery | Microsoft 365 backup and storage

- Added request guidance and examples for using **retentionSettings** when you create or update [Exchange](/graph/api/resources/exchangeprotectionpolicy?view=graph-rest-beta&preserve-view=true), [OneDrive for Business](/graph/api/resources/onedriveforbusinessprotectionpolicy?view=graph-rest-beta&preserve-view=true), and [SharePoint](/graph/api/resources/sharepointprotectionpolicy?view=graph-rest-beta&preserve-view=true) protection policies to configure how long backups are retained.

### Calendars

Added the **sharingLevel** property to the [calendar](/graph/api/resources/calendar?view=graph-rest-beta&preserve-view=true) resource. Use this property to get the effective level of calendar event information visible to the current share recipient, separately from edit or delegate rights.

### Device and app management | Cloud PC

- Added the [retrieveFlexCloudPcAccessConfiguration](/graph/api/cloudpc-retrieveflexcloudpcaccessconfiguration?view=graph-rest-beta&preserve-view=true) and [retrieveFlexCloudPcConfigurationDetail](/graph/api/cloudpc-retrieveflexcloudpcconfigurationdetail?view=graph-rest-beta&preserve-view=true) functions on the [cloudPC](/graph/api/resources/cloudpc?view=graph-rest-beta&preserve-view=true) resource to retrieve live Windows 365 Flex access state and Flex license availability.
- Added the `cloudPcReserveHealthScenario` member to the **alertRuleTemplate** enumeration type used by [alertRule](/graph/api/resources/devicemanagement-alertrule?view=graph-rest-beta&preserve-view=true) to monitor Windows 365 Reserve Cloud PC health conditions.
- Added the `cloudPcReserveLicensesAvailabilityBelowThreshold`, `reserveCloudPcUnlicensedUsersAssignment`, and `cloudPcMaxUserStorageUsageThresholdExceeded` members to the **conditionCategory** enumeration type used by [ruleCondition](/graph/api/resources/devicemanagement-rulecondition?view=graph-rest-beta&preserve-view=true) to monitor available Reserve licenses, unlicensed user assignments, and maximum user storage usage.
- Added support for managing Cloud PC user settings persistence storage sizing, automatic cleanup, and automatic snapshots. Use the [cloudPCUserSettingsPersistenceDetail](/graph/api/resources/cloudpcusersettingspersistencedetail?view=graph-rest-beta&preserve-view=true) resource to configure these settings and access related operations.
- Added the [cloudPcUserProfileSnapshot](/graph/api/resources/cloudpcuserprofilesnapshot?view=graph-rest-beta&preserve-view=true) resource type and related methods for creating, exporting, and restoring user settings persistence cloud profile snapshots.
- Deprecated the **userSettingsPersistenceStorageSizeCategory** property on the [cloudPcUserSettingsPersistenceConfiguration](/graph/api/resources/cloudpcusersettingspersistenceconfiguration?view=graph-rest-beta&preserve-view=true) resource type. After December 11, 2026, use the **allocatedStorageSizeCategory** property on the [cloudPcStorageConfiguration](/graph/api/resources/cloudpcstorageconfiguration?view=graph-rest-beta&preserve-view=true) resource type instead.

### Device and app management | Cloud printing

- Added the [pullPrintPrinter](/graph/api/resources/pullprintprinter?view=graph-rest-beta&preserve-view=true) resource type and related methods to create and manage virtual printers. Users can submit print jobs to a pull print printer and release them at a member printer.
- Added support for secure release of print jobs. Set **holdJobsForSecureRelease** on a [printerShare](/graph/api/resources/printershare?view=graph-rest-beta&preserve-view=true) to hold submitted jobs, then use [release](/graph/api/printjob-release?view=graph-rest-beta&preserve-view=true) to release a job at a printer.

### Device and app management | Corporate management

- Updated the [deployment plan](/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentplan?view=graph-rest-beta&preserve-view=true) documentation to use ring templates for reusable staged rollouts. Removed the deprecated **topologyDefinitions**, **allowedPlatform**, and **topologyCount** properties; use **ringTemplates**, **allowedAssignmentFilterPlatform**, and **ringCount** instead.
- Updated the [deployment assignment](/graph/api/resources/intune-apps-deviceandappmanagementdeploymentassignment?view=graph-rest-beta&preserve-view=true) documentation to use **assignmentConfigurationId** instead of the removed **referenceAssignmentId** property. Use the inherited **assignmentDetails** property and pluralized assignment-details types instead of **assignmentDetail** and the singular types.
- Updated rollout-status guidance to use the **assignmentResults** relationship on [deviceAndAppManagementDeployment](/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeployment?view=graph-rest-beta&preserve-view=true) instead of the deprecated property on ring assignment configurations.
- Added documentation for [configuring deployment assignments for a configuration policy](/graph/api/intune-deviceconfigv2-devicemanagementconfigurationpolicy-configureassignments?view=graph-rest-beta&preserve-view=true). Use this action to submit workload assignments in a batch.
- Updated [deployment payload](/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentpayload?view=graph-rest-beta&preserve-view=true) documentation to identify the workload, entity set, and platform of each payload. Use **workloadType** instead of the deprecated **payloadType** property.
- Added the `pendingApproval` member to the documented [deployment states](/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymentstate?view=graph-rest-beta&preserve-view=true). Use the `Prefer: include-unknown-enum-members` request header to retrieve this member.
- Documented the deprecation of legacy [topology definitions](/graph/api/resources/intune-gntgraphservice-deviceandappmanagementdeploymenttopologydefinition?view=graph-rest-beta&preserve-view=true) and their assignment configurations. Use ring templates and ring-template assignment configurations instead.

### Identity and access | Directory management

- Added the **clientIdMetadataDocumentUrl** and read-only **hasClientIdMetadataDocument** properties to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) resource type. Use them to create agent identities backed by a client ID metadata document (CIMD), read their immutable document URLs, and find CIMD-backed identities with `$filter`.
- Added the **lifecyclePolicyComplianceState**, **lifecyclePolicyComplianceStateLastModifiedDateTime**, **lifecyclePolicyComplianceStateReason**, and **lifecyclePolicyNonComplianceDisablementDateTime** properties to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) and [agentIdentityBlueprintPrincipal](/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-beta&preserve-view=true) resources to report lifecycle policy compliance status, context, and enforcement timestamps.
- Added the **lifecyclePolicyComplianceState** enumeration type to represent lifecycle policy compliance states.
- Added the **isSingleInstance** property to the [application](/graph/api/resources/application?view=graph-rest-beta&preserve-view=true) resource, inherited by [agentIdentityBlueprint](/graph/api/resources/agentidentityblueprint?view=graph-rest-beta&preserve-view=true). Set it when creating a blueprint to support at most one active agent identity per tenant without an agent identity blueprint principal.
- Added the **instanceMode** property to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) resource and the **instanceMode** enumeration to identify the single-instance or multi-instance topology.
- Devices now support soft-deletion and restoration. When a device is deleted, it's moved to the [deleted items container](/graph/api/resources/directory?view=graph-rest-beta&preserve-view=true) and can be restored within 30 days. After 30 days, it's permanently deleted.
- Added the **sponsorOf** relationship to the [group](/graph/api/resources/group?view=graph-rest-beta&preserve-view=true) resource. Use it to discover the directory objects that a group directly sponsors and filter the results by resource type.
- Added the **isHardDeleteProtectionEnabled** property to the [user](/graph/api/resources/user?view=graph-rest-beta&preserve-view=true) (excluding on-premises synchronized users), [group](/graph/api/resources/group?view=graph-rest-beta&preserve-view=true), [application](/graph/api/resources/application?view=graph-rest-beta&preserve-view=true), and [servicePrincipal](/graph/api/resources/serviceprincipal?view=graph-rest-beta&preserve-view=true) resources. Enable hard deletion protection on existing objects to block permanent deletion for seven days after soft deletion. Once enabled, protection can't be disabled.

### Identity and access | Governance

- Added the `warning` member to the **lifecyclePolicyComplianceStatus** enumeration type used by [lifecyclePolicySubjectCompliance](/graph/api/resources/identitygovernance-lifecyclepolicysubjectcompliance?view=graph-rest-beta&preserve-view=true) in lifecycle policy subject reports. Use the `Prefer: include-unknown-enum-members` request header to retrieve this value.
- Added the **resourceRoleRiskAnalysisResults** property to the [accessPackageAssignmentRequest](/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-beta&preserve-view=true) resource to read separation of duties (SoD) findings for requested resource roles. Use eligible [caller-specific request views](/graph/api/accesspackageassignmentrequest-filterbycurrentuser?view=graph-rest-beta&preserve-view=true) to retrieve findings, subject to caller authorization and feature availability.
- Added three predefined tasks to the [Lifecycle Workflows task catalog](/graph/api/resources/identitygovernance-lifecycleworkflows-overview?view=graph-rest-beta&preserve-view=true) to send identity-verification links, request Verified ID presentation, and email verification status to a manager.
- Added the **Pre-hire identity verification initiation (Preview)** and **New Hire employee onboarding with identity verification (Preview)** Joiner templates to the [Lifecycle Workflows template catalog](/graph/api/resources/identitygovernance-workflowtemplate?view=graph-rest-beta&preserve-view=true).

### Identity and access | Identity and sign-in

- Added the [authenticationFeatureTogglePolicy](/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-beta&preserve-view=true) resource type and related methods for reading and updating tenant-wide Kerberos channel-binding enforcement for Desktop SSO.
- Added the `aiElevatedAccountRisk` member to the [riskDetail](/graph/api/resources/riskdetail?view=graph-rest-beta&preserve-view=true) enumeration to indicate that the user completed Microsoft-managed remediation to address their risk.
- Added the `userPassedVerifiedIdDrivenByRiskBasedPolicy` member to the [riskDetail](/graph/api/resources/riskdetail?view=graph-rest-beta&preserve-view=true) enumeration to indicate that the user remediated their risk by completing Verified ID verification under a risk-based Conditional Access policy.
- Added the `verifiedID` member to the **conditionalAccessGrantControl** enumeration type to require identity verification through Microsoft Entra Verified ID. Use this control in the **builtInControls** property of [conditionalAccessGrantControls](/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-beta&preserve-view=true).

### Identity and access | Monitoring & health

- Added Agent ID autonomous and interactive sign-in failure monitoring to the [health monitoring alert](/graph/api/resources/healthmonitoring-alert?view=graph-rest-beta&preserve-view=true) resource. Use the `agentId` scenario with the `agentIdAutonomousSignInFailure` and `agentIdInteractiveSignInFailure` alert types to monitor Agent ID sign-in health.

### Identity and access | Network access

- Added the `entra` member to the **trafficForwardingType** enumeration used by [forwardingProfile](/graph/api/resources/networkaccess-forwardingprofile?view=graph-rest-beta&preserve-view=true) and [forwardingPolicy](/graph/api/resources/networkaccess-forwardingpolicy?view=graph-rest-beta&preserve-view=true).
- Added the [webFilteringPolicy](/graph/api/resources/networkaccess-webfilteringpolicy?view=graph-rest-beta&preserve-view=true) resource type and related methods for configuring how Global Secure Access allows or blocks web traffic based on source sessions, URLs, web categories, and HTTP request methods.

### Mail

- [Use the mailbox import and export APIs with archive mailboxes](/graph/work-with-archive-mailboxes). Learn how to discover an archive mailbox, manage its folders, and export and import archive mailbox items by using Microsoft Graph.
- [Use mail APIs with Exchange archive mailboxes](/graph/archive-mailbox-mail-api). Learn how to access Exchange archive folders and messages, follow redirects, create folders, and synchronize changes with Microsoft Graph beta mail APIs.

### Reports | Identity and access reports

- Added the [resourcePolicyEvaluationEvent](/graph/api/resources/resourcepolicyevaluationevent?view=graph-rest-beta&preserve-view=true) resource type and related read-only methods to audit Entra Resource Policy evaluations for Microsoft Graph requests. Use it to inspect net policy decisions and opt in to per-policy evaluation results for troubleshooting.

### Security

- Added the **lookback** property to the [ruleSchedule](/graph/api/resources/security-ruleschedule?view=graph-rest-beta&preserve-view=true) resource to control the time window evaluated by each scheduled custom detection rule run.
- Added the **eventGroupingKind** property to the [alertTemplate](/graph/api/resources/security-alerttemplate?view=graph-rest-beta&preserve-view=true) resource and the **eventGroupingKind** enumeration type. Use `singleAlert` to group matching events from one scheduled execution into a single alert, or `alertPerEvent` to create a separate alert for each matching event.
- Added the [resourceQuota](/graph/api/resources/resourcequota?view=graph-rest-beta&preserve-view=true) resource type and the **resourceQuotas** property on the [organization](/graph/api/resources/organization?view=graph-rest-beta&preserve-view=true) resource to let administrators monitor and configure quota allocations for resource types in their Microsoft Entra organization.

### Security | Advanced hunting

- Updated the [getHuntingSchema](/graph/api/security-security-gethuntingschema?view=graph-rest-beta&preserve-view=true) documentation and permission mapping as part of its migration to the dedicated Hunting workload. Continue using the same API to retrieve the tables and functions available to the caller; the request URL and response format are unchanged.

### Security | Case management

- Added the **description** property to the [incidentCase](/graph/api/resources/security-casemanagement-incidentcase?view=graph-rest-beta&preserve-view=true) resource. Use it to read and update incident case descriptions.
- Removed support for the `$skip` query parameter in the [case management APIs](/graph/api/resources/security-casemanagementroot?view=graph-rest-beta&preserve-view=true). Update affected requests to omit `$skip`.

### Security | Content management

- Added support for browsing the security content catalog and managing installed content packages in a tenant by using the [contentPackage](/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta&preserve-view=true) resource.
- Added support for connecting and managing source-control repositories that deploy security content as code by using the [contentManagementRepository](/graph/api/resources/security-contentmanagement-contentmanagementrepository?view=graph-rest-beta&preserve-view=true) resource.

### Security | Data security and compliance

Added the [classificationGradingJobResponse](/graph/api/resources/classificationgradingjobresponse?view=graph-rest-beta&preserve-view=true) resource type and [classificationGradingContentLocation](/graph/api/resources/classificationgradingcontentlocation?view=graph-rest-beta&preserve-view=true) complex type to return matched text and surrounding context through the optional **contextText** property in classification grading results.

### Teamwork and communications | Calls and online meetings

Don't use the **capacity**, **isWaitlistEnabled**, and **isManualApprovalEnabled** properties of the [virtualEventTownhallRegistrationConfiguration](/graph/api/resources/virtualeventtownhallregistrationconfiguration?view=graph-rest-beta&preserve-view=true) and [virtualEventWebinarRegistrationConfiguration](/graph/api/resources/virtualeventwebinarregistrationconfiguration?view=graph-rest-beta&preserve-view=true) resources. These properties aren't currently supported and return `null` in responses.

### Teamwork and communications | Messaging

- Removed the `If-Match` header from [create section](/graph/api/userteamwork-post-sections?view=graph-rest-beta&preserve-view=true), [update section](/graph/api/teamworksection-update?view=graph-rest-beta&preserve-view=true), [delete section](/graph/api/teamworksection-delete?view=graph-rest-beta&preserve-view=true), [reorder sections](/graph/api/teamworksection-reorder?view=graph-rest-beta&preserve-view=true), [create section item](/graph/api/teamworksection-post-items?view=graph-rest-beta&preserve-view=true), [move section item](/graph/api/teamworksectionitem-move?view=graph-rest-beta&preserve-view=true), [reorder section items](/graph/api/teamworksectionitem-reorder?view=graph-rest-beta&preserve-view=true), and [delete section item](/graph/api/teamworksectionitem-delete?view=graph-rest-beta&preserve-view=true) methods of the [teamworkSection](/graph/api/resources/teamworksection?view=graph-rest-beta&preserve-view=true) and [teamworkSectionItem](/graph/api/resources/teamworksectionitem?view=graph-rest-beta&preserve-view=true) resources. These operations now return a `409 Conflict` response code for concurrent changes, and no longer return `412 Precondition Failed` or `428 Precondition Required`.
- Updated the [add teamworkSectionItem](/graph/api/teamworksection-post-items?view=graph-rest-beta&preserve-view=true) method to move an item from another user-defined section.
- Added the [teamworkChannelTag](/graph/api/resources/teamworkchanneltag?view=graph-rest-beta&preserve-view=true) resource type and associated methods for managing tags owned by a Microsoft Teams channel. Use channel tags to group users within a channel and manage their tag assignments.
- Added support for [listing replies to a chat message](/graph/api/chatmessage-list-replies?view=graph-rest-beta&preserve-view=true).
- Added support for [getting a specific reply to a chat message](/graph/api/chatmessage-get?view=graph-rest-beta&preserve-view=true).
- Added support for [replying to a chat message](/graph/api/chatmessage-post-replies?view=graph-rest-beta&preserve-view=true).
- Added support for [updating](/graph/api/chatmessage-update?view=graph-rest-beta&preserve-view=true), [soft-deleting](/graph/api/chatmessage-softdelete?view=graph-rest-beta&preserve-view=true), and [restoring](/graph/api/chatmessage-undosoftdelete?view=graph-rest-beta&preserve-view=true) replies to chat messages.
- Added support for [listing hosted content](/graph/api/chatmessage-list-hostedcontents?view=graph-rest-beta&preserve-view=true) and [getting hosted content or its raw bytes](/graph/api/chatmessagehostedcontent-get?view=graph-rest-beta&preserve-view=true) in chat replies.

### Tenants | Configuration management

- Added the [configurationTemplate](/graph/api/resources/configurationtemplate?view=graph-rest-beta&preserve-view=true) resource type and related methods to manage reusable, versioned baselines and reference them from monitors.
- Added the `applyOnce` mode to [configurationMonitor](/graph/api/resources/configurationmonitor?view=graph-rest-beta&preserve-view=true). Use it to apply a desired-state baseline once on behalf of the signed-in administrator.
- Added the [remediate](/graph/api/configurationdrift-remediate?view=graph-rest-beta&preserve-view=true) action to restore drifted resource properties to their baseline values and inspect the success or failure result.

### Tenants | Tenant governance

- Added the [resource policy](/graph/api/resources/entra-resource-policy-overview) APIs to define and assign Rego policies that govern Microsoft Graph resource changes. Manage customer-authored and read-only built-in definitions, definition versions, assignments, deleted items, and tenant-wide privileged-read configuration. Evaluate assigned or inline policies with detailed diagnostics before enabling enforcement. Inline policy evaluations also support simulated fetch responses.

## Contribute to Microsoft Graph

Are there scenarios you'd like Microsoft Graph to support?

- Suggest and vote for new features by using the [Microsoft Graph Feedback Portal](https://aka.ms/graphfeedback). Some new features originate as popular requests from the developer community. The Microsoft Graph team regularly evaluates customer needs and releases new features to the beta (`https://graph.microsoft.com/beta`) and v1.0 (`https://graph.microsoft.com/v1.0`) endpoints.

- [Join](https://aka.ms/m365-dev-call) the weekly Microsoft 365 platform community call and become an active member of the Microsoft Graph community. To discover the full calendar of developer calls, visit the [Microsoft 365 and Power Platform community page](https://aka.ms/community/calls).

- [Join](https://ux.microsoft.com/Panel/M365Devs?utm_source=graphDocs) our research panel to provide your input on our developer experiences.

## Related content
- [Microsoft Graph developer blog](https://devblogs.microsoft.com/microsoft365dev/category/microsoft-graph/).
- [Microsoft Graph API changelog](https://developer.microsoft.com/graph/changelog/).
- [Microsoft Graph what's new history](whats-new-earlier.md).
