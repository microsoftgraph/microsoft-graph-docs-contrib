---
title: "What's new in Microsoft Graph"
description: "Find out what's new in Microsoft Graph APIs, SDKs, documentation, and other resources."
author: "lauragra"
ms.localizationpriority: high
ms.date: 11/17/2026
ms.topic: whats-new
---

# What's new in Microsoft Graph

Microsoft Graph provides a unified programmability model that you can use to access data in Microsoft 365, Windows, and Enterprise Mobility + Security. This article provides information about what's new in Microsoft Graph APIs, documentation, SDKs, and more.

For more detailed API-level updates, see the [Microsoft Graph API changelog](https://developer.microsoft.com/graph/changelog/).

For details about previous updates to Microsoft Graph, see [Microsoft Graph what's new history](whats-new-earlier.md).

> [!IMPORTANT]
> Features in _preview_ status are subject to change without notice, and might not be promoted to generally available (GA) status. Don't use preview features in production apps.

## November 2026: New and generally available

### Backup and recovery | Microsoft 365 backup and storage

- Added support for in-place granular restore when you create [SharePoint](/graph/api/backuprestoreroot-post-sharepointrestoresessions) and [OneDrive for Business](/graph/api/backuprestoreroot-post-onedriveforbusinessrestoresessions) restore sessions. Use the **@microsoft.graph.conflictBehavior** instance annotation to fail, replace, or rename restored items when items with the same name exist.
- Added request guidance and examples for using **retentionSettings** when you create or update [Exchange](/graph/api/resources/exchangeprotectionpolicy), [OneDrive for Business](/graph/api/resources/onedriveforbusinessprotectionpolicy), and [SharePoint](/graph/api/resources/sharepointprotectionpolicy) protection policies to configure how long backups are retained.
- Added the **error** property to the [granularRestoreArtifactBase](/graph/api/resources/granularrestoreartifactbase) resource and its derived types. Use this property to get error details when a granular restore operation for an individual artifact fails or completes with an error.
- Added audit metadata to the [browseQueryResponseItem](/graph/api/resources/browsequeryresponseitem) resource. Use this metadata to identify when a file or folder was created or last modified and who made the change when you select items for granular restore.
- Added support for tracking backup retention periods and pending retention changes on [protectionUnitBase](/graph/api/resources/protectionunitbase). Use the **backupRetentionPeriodInDays** and **pendingRetentionPeriodChange** properties to monitor protection units as they move between policies with different retention periods.

### Device and app management | Cloud printing

- Added the [pullPrintPrinter](/graph/api/resources/pullprintprinter) resource type and related methods to create and manage virtual printers. Users can submit print jobs to a pull print printer and release them at a member printer.
- Added support for secure release of print jobs. Set **holdJobsForSecureRelease** on a [printerShare](/graph/api/resources/printershare) to hold submitted jobs, then use [release](/graph/api/printjob-release) to release a job at a printer.

### Identity and access | Directory management

- Added the **isPrivileged** property to the [unifiedRoleDefinition](/graph/api/resources/unifiedroledefinition) resource type. Use it to identify roles that contain sensitive Microsoft Entra resource actions.
- Promoted the **lifecycle** relationship on [user](/graph/api/resources/user) to v1.0 to read guest lifecycle and compliance information.
- Promoted the **lifecycle** relationship on [servicePrincipal](/graph/api/resources/serviceprincipal) from beta to v1.0 to read agent identity lifecycle and compliance information. [agentIdentity](/graph/api/resources/agentidentity) inherits this relationship.
- Promoted the [user: attest](/graph/api/user-attest), [servicePrincipal: attest](/graph/api/serviceprincipal-attest), and [agentIdentity: attest](/graph/api/agentidentity-attest) methods from beta to v1.0 to attest to an identity's continued need.
- Promoted the [addSelfAsSponsor](/graph/api/user-addselfassponsor) and [removeSelfAsSponsor](/graph/api/user-removeselfassponsor) methods on [user](/graph/api/resources/user) from beta to v1.0 for self-service guest sponsorship.

### Identity and access | Governance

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

### Identity and access | Directory management

- Added the **clientIdMetadataDocumentUrl** and read-only **hasClientIdMetadataDocument** properties to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) resource type. Use them to create agent identities backed by a client ID metadata document (CIMD), read their immutable document URLs, and find CIMD-backed identities with `$filter`.
- Added the **lifecyclePolicyComplianceState**, **lifecyclePolicyComplianceStateLastModifiedDateTime**, **lifecyclePolicyComplianceStateReason**, and **lifecyclePolicyNonComplianceDisablementDateTime** properties to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) and [agentIdentityBlueprintPrincipal](/graph/api/resources/agentidentityblueprintprincipal?view=graph-rest-beta&preserve-view=true) resources to report lifecycle policy compliance status, context, and enforcement timestamps.
- Added the **lifecyclePolicyComplianceState** enumeration type to represent lifecycle policy compliance states.
- Added the **isSingleInstance** property to the [application](/graph/api/resources/application?view=graph-rest-beta&preserve-view=true) resource, inherited by [agentIdentityBlueprint](/graph/api/resources/agentidentityblueprint?view=graph-rest-beta&preserve-view=true). Set it when creating a blueprint to support at most one active agent identity per tenant without an agent identity blueprint principal.
- Added the **instanceMode** property to the [agentIdentity](/graph/api/resources/agentidentity?view=graph-rest-beta&preserve-view=true) resource and the **instanceMode** enumeration to identify the single-instance or multi-instance topology.
- Devices now support soft-deletion and restoration. When a device is deleted, it's moved to the [deleted items container](/graph/api/resources/directory?view=graph-rest-beta&preserve-view=true) and can be restored within 30 days. After 30 days, it's permanently deleted.

### Identity and access | Governance

- Added the **resourceRoleRiskAnalysisResults** property to the [accessPackageAssignmentRequest](/graph/api/resources/accesspackageassignmentrequest?view=graph-rest-beta&preserve-view=true) resource to read separation of duties (SoD) findings for requested resource roles. Use eligible [caller-specific request views](/graph/api/accesspackageassignmentrequest-filterbycurrentuser?view=graph-rest-beta&preserve-view=true) to retrieve findings, subject to caller authorization and feature availability.
- Added three predefined tasks to the [Lifecycle Workflows task catalog](/graph/api/resources/identitygovernance-lifecycleworkflows-overview?view=graph-rest-beta&preserve-view=true) to send identity-verification links, request Verified ID presentation, and email verification status to a manager.
- Added the **Pre-hire identity verification initiation (Preview)** and **New Hire employee onboarding with identity verification (Preview)** Joiner templates to the [Lifecycle Workflows template catalog](/graph/api/resources/identitygovernance-workflowtemplate?view=graph-rest-beta&preserve-view=true).

### Identity and access | Identity and sign-in

- Added the [authenticationFeatureTogglePolicy](/graph/api/resources/authenticationfeaturetogglepolicy?view=graph-rest-beta&preserve-view=true) resource type and related methods for reading and updating tenant-wide Kerberos channel-binding enforcement for Desktop SSO.
- Added the `aiElevatedAccountRisk` member to the [riskDetail](/graph/api/resources/riskdetail?view=graph-rest-beta&preserve-view=true) enumeration to indicate that the user completed Microsoft-managed remediation to address their risk.
- Added the `userPassedVerifiedIdDrivenByRiskBasedPolicy` member to the [riskDetail](/graph/api/resources/riskdetail?view=graph-rest-beta&preserve-view=true) enumeration to indicate that the user remediated their risk by completing Verified ID verification under a risk-based Conditional Access policy.
- Added the `verifiedID` member to the **conditionalAccessGrantControl** enumeration type to require identity verification through Microsoft Entra Verified ID. Use this control in the **builtInControls** property of [conditionalAccessGrantControls](/graph/api/resources/conditionalaccessgrantcontrols?view=graph-rest-beta&preserve-view=true).

### Identity and access | Network access

- Added the `entra` member to the **trafficForwardingType** enumeration used by [forwardingProfile](/graph/api/resources/networkaccess-forwardingprofile?view=graph-rest-beta&preserve-view=true) and [forwardingPolicy](/graph/api/resources/networkaccess-forwardingpolicy?view=graph-rest-beta&preserve-view=true).
- Added the [webFilteringPolicy](/graph/api/resources/networkaccess-webfilteringpolicy?view=graph-rest-beta&preserve-view=true) resource type and related methods for configuring how Global Secure Access allows or blocks web traffic based on source sessions, URLs, web categories, and HTTP request methods.

### Mail

- [Use the mailbox import and export APIs with archive mailboxes](/graph/work-with-archive-mailboxes). Learn how to discover an archive mailbox, manage its folders, and export and import archive mailbox items by using Microsoft Graph.
- [Use mail APIs with Exchange archive mailboxes](/graph/archive-mailbox-mail-api). Learn how to access Exchange archive folders and messages, follow redirects, create folders, and synchronize changes with Microsoft Graph beta mail APIs.

### Security

- Added the **lookback** property to the [ruleSchedule](/graph/api/resources/security-ruleschedule?view=graph-rest-beta&preserve-view=true) resource to control the time window evaluated by each scheduled custom detection rule run.
- Added the **eventGroupingKind** property to the [alertTemplate](/graph/api/resources/security-alerttemplate?view=graph-rest-beta&preserve-view=true) resource and the **eventGroupingKind** enumeration type. Use `singleAlert` to group matching events from one scheduled execution into a single alert, or `alertPerEvent` to create a separate alert for each matching event.
- Added the [resourceQuota](/graph/api/resources/resourcequota?view=graph-rest-beta&preserve-view=true) resource type and the **resourceQuotas** property on the [organization](/graph/api/resources/organization?view=graph-rest-beta&preserve-view=true) resource to let administrators monitor and configure quota allocations for resource types in their Microsoft Entra organization.

### Security | Case management

- Added the **description** property to the [incidentCase](/graph/api/resources/security-casemanagement-incidentcase?view=graph-rest-beta&preserve-view=true) resource. Use it to read and update incident case descriptions.
- Removed support for the `$skip` query parameter in the [case management APIs](/graph/api/resources/security-casemanagementroot?view=graph-rest-beta&preserve-view=true). Update affected requests to omit `$skip`.

### Security | Content management

- Added support for browsing the security content catalog and managing installed content packages in a tenant by using the [contentPackage](/graph/api/resources/security-contentmanagement-contentpackage?view=graph-rest-beta&preserve-view=true) resource.
- Added support for connecting and managing source-control repositories that deploy security content as code by using the [contentManagementRepository](/graph/api/resources/security-contentmanagement-contentmanagementrepository?view=graph-rest-beta&preserve-view=true) resource.

### Security | Data security and compliance

Added the [classificationGradingJobResponse](/graph/api/resources/classificationgradingjobresponse?view=graph-rest-beta&preserve-view=true) resource type and [classificationGradingContentLocation](/graph/api/resources/classificationgradingcontentlocation?view=graph-rest-beta&preserve-view=true) complex type to return matched text and surrounding context through the optional **contextText** property in classification grading results.

### Reports | Identity and access reports

- Added the [resourcePolicyEvaluationEvent](/graph/api/resources/resourcepolicyevaluationevent?view=graph-rest-beta&preserve-view=true) resource type and related read-only methods to audit Entra Resource Policy evaluations for Microsoft Graph requests. Use it to inspect net policy decisions and opt in to per-policy evaluation results for troubleshooting.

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
- Added the [channelJoinRequest](/graph/api/resources/channeljoinrequest?view=graph-rest-beta&preserve-view=true) resource type and related methods for channel owners to manage pending requests to join a private or shared channel.
- Added the [teamJoinRequest](/graph/api/resources/teamjoinrequest?view=graph-rest-beta&preserve-view=true) resource type and related methods for team owners to manage pending requests to join a team.

### Tenants | Configuration management

- Added the [configurationTemplate](/graph/api/resources/configurationtemplate?view=graph-rest-beta&preserve-view=true) resource type and related methods to manage reusable, versioned baselines and reference them from monitors.
- Added the `applyOnce` mode to [configurationMonitor](/graph/api/resources/configurationmonitor?view=graph-rest-beta&preserve-view=true). Use it to apply a desired-state baseline once on behalf of the signed-in administrator.
- Added the [remediate](/graph/api/configurationdrift-remediate?view=graph-rest-beta&preserve-view=true) action to restore drifted resource properties to their baseline values and inspect the success or failure result.

### Tenants | Tenant governance

- Added the [resource policy](/graph/api/resources/entra-resource-policy-overview) APIs to define and assign Rego policies that govern Microsoft Graph resource changes. Manage customer-authored and read-only built-in definitions, definition versions, assignments, deleted items, and tenant-wide privileged-read configuration. Evaluate assigned or inline policies with simulated fetch responses and detailed diagnostics before enabling enforcement.

## October 2026: New and generally available

### Applications

- Added the **kerberosTicket** property to the [optionalClaims](/graph/api/resources/optionalclaims) resource type to select group SID categories for Kerberos tickets. Use the configuring application's **groupMembershipClaims** setting to scope eligible memberships within those categories.

### Backup and recovery | Microsoft 365 backup and storage

- Use the **policyId** property on the [restoreSessionBase](/graph/api/resources/restoresessionbase) resource to scope restore sessions to a protection policy.
- Use the optional **policyId** parameter on the [restorePoint: search](/graph/api/restorepoint-search) method to validate protection-unit membership and improve policy-scoped routing. You can also filter the restore points collection by **protectionUnit/policyId**.
- Added the [getStatisticsByPolicy](/graph/api/backupreport-getstatisticsbypolicy) method to the [backupReport](/graph/api/resources/backupreport) resource type in v1.0. Use it to retrieve policy-level protection statistics for Microsoft 365 Backup Storage.

### Calendars

- Promoted the **isSharedWithMe** property of [calendar](/graph/api/resources/calendar) resource from beta to v1.0. The property is used to identify the shared calendars.
- Added the [delta](/graph/api/calendar-delta) method to the [calendar](/graph/api/resources/calendar) resource type. Use it to track calendars added, deleted, or updated in a user's mailbox.

### Calendars | Places

- Use the **lastUpdatedTime** and **customProperties** properties on the [place](/graph/api/resources/place) resource to read when a place was last updated and manage custom string key-value metadata.
- The [Place update](/graph/api/place-update) API doesn't honor administrative roles assigned to groups in Microsoft Entra ID. Instead, assign the required role directly to the user in Microsoft Entra ID, or assign it to a user or group through the Microsoft 365 admin center.

### Identity and access | Directory management

- Added the **deletedDateTime** property to the [unifiedRoleDefinition](/graph/api/resources/unifiedroledefinition) resource. Use it to read when a custom role definition was soft-deleted.

Promoted the **managerApplications** property on the [agentUser](/graph/api/resources/agentuser) resource type from beta to v1.0. Use it to read the application IDs authorized to manage the agent user's backing agent blueprint. The property is read-only and is returned only when explicitly selected with the `microsoft.graph.agentUser` type cast.

### Identity and access | Governance

- Added the [timeBasedAttributeTriggerV2](/graph/api/resources/identitygovernance-timebasedattributetriggerv2) resource type for configurable time-based lifecycle workflow triggers. Select a date-type user attribute and configure an operator to run workflows on an exact date, within a rolling window, or between two offsets before or after that date.
- Added the **isEnabled** property to the [roleManagementCustomCalloutExtension](/graph/api/resources/rolemanagementcustomcalloutextension) resource type in v1.0. Use it to enable or disable a PIM custom extension without deleting it.
- Added the `applicationAuthorization` and `appRoles` members to the **customExtensionResourceType** enumeration in v1.0, extending the supported values of **resourceType** on [roleManagementCustomCalloutExtension](/graph/api/resources/rolemanagementcustomcalloutextension). Use the `Prefer: include-unknown-enum-members` request header to retrieve these values.
- Added the [groupResource](/graph/api/resources/groupresource) resource type and the **resources** relationship to the [privilegedAccessGroup](/graph/api/resources/privilegedaccessgroup) resource. Use them to list and get groups managed through Privileged Identity Management (PIM) for groups.

### Identity and access | Identity and sign-in

- Added the [federatedTokenValidationPolicy](/graph/api/resources/federatedtokenvalidationpolicy) resource to control which federated domains Microsoft Entra ID accepts tokens from on a per-tenant basis, as a defense-in-depth measure against token-replay and rogue-IdP scenarios.
- Added support for routing SMS and voice authentication traffic through a telecom provider integration. Configure the provider endpoint, application identifier, evaluation mode, and migration percentage through the **telecomProviderSettings** property on the [smsAuthenticationMethodConfiguration](/graph/api/resources/smsauthenticationmethodconfiguration) and [voiceAuthenticationMethodConfiguration](/graph/api/resources/voiceauthenticationmethodconfiguration) resources.

### Mail | Message trace

Added support to identify recalled messages in message trace. Use `recalled` as a supported value of the **status** property of the [exchangeMessageTrace](/graph/api/resources/exchangemessagetrace) resource.

### Reports | Partner billing reports

Added the [billedAggregatedUsage](/graph/api/resources/partners-billing-billedaggregatedusage) resource and related [export](/graph/api/partners-billing-billedaggregatedusage-export) method to the v1.0 endpoint. Cloud Solution Provider partners can use the **export** method to generate billed aggregated Azure usage reports for a specific invoice.

### Security | Audit log query

Added 35 members, from `PlannerCustomFieldDefinition` through `MESRawEmailContentMetadata`, to the [auditLogRecordType](/graph/api/resources/security-auditlogrecordtype) enumeration and added the matching [auditData derived types](/graph/api/resources/security-auditdata-derived-types) to represent workload-specific audit event payloads.

### Security | Custom detection rules

Added support for managing Microsoft Defender XDR custom detection rules in v1.0 through the [detectionRule](/graph/api/resources/security-detectionrule) resource.

### Tasks and plans

Added support for single-value extended properties on [todoTask](/graph/api/resources/todotask) and [todoTaskList](/graph/api/resources/todotasklist) resources, enabling apps to store and retrieve custom data for Microsoft To Do tasks and task lists.

### Teamwork and communications | Calls and online meetings

Added the **engagements** property to the [attendanceRecord](/graph/api/resources/attendancerecord) resource. Use it to get real-time participant interaction behaviors that are captured as part of the attendance report, including reactions, hand raises, camera toggles, and microphone mute and unmute events.

### Tenants | Cross-tenant migration

Added the [cross-tenant migration API](/graph/api/resources/crosstenant-migration-api-overview) and related methods to the v1.0 endpoint. Use the API to create migration jobs, validate their configuration, migrate user data between Microsoft 365 tenants, monitor migration status, and cancel migration jobs or individual user tasks.

### Tenants | Tenant governance

Added the [refreshStatus](/graph/api/tenantgovernanceservices-relatedtenant-refreshstatus) method to get the status of the most recent related tenants refresh operation.

## October 2026: New in preview only

### Applications

Added the `audit` member to the **appManagementRestrictionState** enumeration type used by the [appManagementPolicy](/graph/api/resources/appmanagementpolicy?view=graph-rest-beta&preserve-view=true) resource. Use this value to evaluate application management policy restrictions without enforcing them.

### Backup and recovery | Microsoft 365 backup and storage

- Track admin activities on backup and restore resources, including policy changes, dynamic rule executions, offboarding, and restore task completions, by using the [activityLogBase](/graph/api/resources/activitylogbase?view=graph-rest-beta&preserve-view=true) resource and its derived types.
- Removed the **tags** property on the [restoreTaskActivityLog](/graph/api/resources/restoretaskactivitylog?view=graph-rest-beta&preserve-view=true) in favor of the **restoreJobType** property. Use the **restoreJobType** property with values from the [restoreJobType](/graph/api/resources/enums?view=graph-rest-beta&preserve-view=true#restorejobtype-values) enumeration type.
- Added the **backupPolicyDeleted** member as a new supported value for the **activityType** property on the [activityLogBase](/graph/api/resources/activitylogbase?view=graph-rest-beta&preserve-view=true) resource and its derived types.

### Calendars | Places

The [Place update](/graph/api/place-update?view=graph-rest-beta&preserve-view=true) API doesn't honor administrative roles assigned to groups in Microsoft Entra ID. Instead, assign the required role directly to the user in Microsoft Entra ID, or assign it to a user or group through the Microsoft 365 admin center.

### Device and app management | Cloud PC

- Updated the date when deprecated image properties on [cloudPcDeviceImage](/graph/api/resources/cloudpcdeviceimage?view=graph-rest-beta&preserve-view=true), [cloudPcSourceDeviceImage](/graph/api/resources/cloudpcsourcedeviceimage?view=graph-rest-beta&preserve-view=true), and [cloudPcGalleryImage](/graph/api/resources/cloudpcgalleryimage?view=graph-rest-beta&preserve-view=true) will stop returning data from January 31, 2024 to December 7, 2026. No replacement is planned for **recommendedSku**. Review the replacement property guidance in these resource topics and update affected integrations before the deadline.
- Added support for extending Windows 365 Reserve access for multiple users through the [submitManagedLicenseOperation](/graph/api/cloudpcmanagedlicense-submitmanagedlicenseoperation?view=graph-rest-beta&preserve-view=true) action on the [cloudPcManagedLicense](/graph/api/resources/cloudpcmanagedlicense?view=graph-rest-beta&preserve-view=true) collection. Poll the submitted operation to check completion and inspect per-user results.
- Use the [retrieveManagedLicenseOperation](/graph/api/cloudpcmanagedlicense-retrievemanagedlicenseoperation?view=graph-rest-beta&preserve-view=true) operation to retrieve the status and per-user results of a submitted operation.
- Added the [setDeviceName](/graph/api/cloudpc-setdevicename?view=graph-rest-beta&preserve-view=true) action to set a Cloud PC's operating system device name without changing its display name.
- Added the [cloudPcBulkSetDeviceName](/graph/api/resources/cloudpcbulksetdevicename?view=graph-rest-beta&preserve-view=true) resource type to set device names for multiple Cloud PCs by using a naming template.

### Device and app management | Device configuration

- Added the `windowsServer` member to the [deviceManagementConfigurationWindowsSkus](/graph/api/resources/intune-deviceconfigv2-devicemanagementconfigurationwindowsskus?view=graph-rest-beta&preserve-view=true) enumeration type to identify settings that apply to the Windows Server SKU family. Use the `Prefer: include-unknown-enum-members` request header to retrieve this value.

### Device and app management | Device updates

- Added the [driverUpdatePolicy](/graph/api/resources/windowsupdates-driverupdatepolicy?view=graph-rest-beta&preserve-view=true), [driverUpdateRing](/graph/api/resources/windowsupdates-driverupdatering?view=graph-rest-beta&preserve-view=true), and [driverUpdateApprovalRule](/graph/api/resources/windowsupdates-driverupdateapprovalrule?view=graph-rest-beta&preserve-view=true) resource types to manage driver and firmware update approvals and deployments with Windows Autopatch.
- Added the [featureUpdatePolicy](/graph/api/resources/windowsupdates-featureupdatepolicy?view=graph-rest-beta&preserve-view=true) and [featureUpdateRing](/graph/api/resources/windowsupdates-featureupdatering?view=graph-rest-beta&preserve-view=true) resource types to manage feature update deployments and gradual rollout settings with Windows Autopatch.
- Added the [tenantSetting](/graph/api/resources/windowsupdates-tenantsetting?view=graph-rest-beta&preserve-view=true) and [mdmAppSetting](/graph/api/resources/windowsupdates-mdmappsetting?view=graph-rest-beta&preserve-view=true) resource types to manage tenant-level and MDM application settings for Windows Autopatch.
- Added the [applicableCatalog](/graph/api/resources/windowsupdates-applicablecatalog?view=graph-rest-beta&preserve-view=true) and [applicableDevice](/graph/api/resources/windowsupdates-applicabledevice?view=graph-rest-beta&preserve-view=true) resource types to identify updates that apply to devices targeted by a Windows Autopatch policy.
- Added the [updateData](/graph/api/resources/windowsupdates-updatedata?view=graph-rest-beta&preserve-view=true) resource type and related device profile, policy assignment, catalog applicability, and driver reporting resources to retrieve Windows Autopatch deployment data.

### Files

Updated the [getSharePointApiUsage](/graph/api/reportroot-getsharepointapiusage?view=graph-rest-beta&preserve-view=true) method to support SharePoint service prioritization reports. Use this report to retrieve total, standard, heavy, billed standard, and billed heavy API request counts by application and date.

### Identity and access | Directory management

- Added the [objectConnection](/graph/api/resources/synchronization-objectconnection?view=graph-rest-beta&preserve-view=true) resource type and related methods to inspect or clear cached connector data store linkage records.
- Added the **objectConnections** relationship to the [synchronizationJob](/graph/api/resources/synchronization-synchronizationjob?view=graph-rest-beta&preserve-view=true) resource to access linkage records for known object identifiers.

### Identity and access | Governance

- Added the [accessDriftSummary](/graph/api/resources/accessdriftsummary?view=graph-rest-beta&preserve-view=true) resource type and related methods for identifying governed resources whose actual access differs from access-package intent. Use it to list and inspect drift summaries, retrieve drift details, and download bulk reconciliation reports. Access drift details identify whether each affected identity is a user or group through the **identityType** property of [entraDriftIdentityInfo](/graph/api/resources/entradriftidentityinfo?view=graph-rest-beta&preserve-view=true).
- Added methods to read and configure a user's [approverDelegate](/graph/api/resources/approverdelegate?view=graph-rest-beta&preserve-view=true). Use them to delegate approval of Microsoft Entra entitlement management access package assignment requests and access reviews to another user or group for a specified period of time. Users can manage their own delegate, and Identity Governance Administrators can manage the delegate of any user.
- Added the **gracePeriodInDays** property to the [lifecyclePolicyRule](/graph/api/resources/identitygovernance-lifecyclepolicyrule?view=graph-rest-beta&preserve-view=true) resource. Use it to configure an optional grace period for each lifecycle policy rule before the policy action sequence starts.
- Added the [roleManagementCustomCalloutExtension](/graph/api/resources/rolemanagementcustomcalloutextension?view=graph-rest-beta&preserve-view=true) resource type and related methods for integrating external approval, ticketing, compliance, and audit workflows into Privileged Identity Management role assignment lifecycle events. Use these capabilities to associate custom extensions with role management policies, submit approval or denial results for Microsoft Entra role and group assignment requests, and optionally update assignment schedules.

### Identity and access | Identity and sign-in

- Added public preview support for OnPasswordUpdate custom authentication extensions. Use the [onPasswordUpdateCustomExtension](/graph/api/resources/onpasswordupdatecustomextension?view=graph-rest-beta&preserve-view=true) resource to notify external systems after a self-service password reset and the [onPasswordUpdateListener](/graph/api/resources/onpasswordupdatelistener?view=graph-rest-beta&preserve-view=true) resource to configure when the notification occurs.
- Added the [identityVerificationStatus](/graph/api/resources/identityverificationstatus?view=graph-rest-beta&preserve-view=true) resource type and related methods to read a user's verification status, record verification events, apply administrative override reasons, and remove event records.
- Added the **provenance** property to the [authenticationMethod](/graph/api/resources/authenticationmethod?view=graph-rest-beta&preserve-view=true) resource to inspect the trust classification, supporting assertions, and chain status of FIDO2 authentication methods. Added the [attestProvenance](/graph/api/authenticationmethod-attestprovenance?view=graph-rest-beta&preserve-view=true) action to apply an administrative attestation to credential provenance.
- Added support for routing SMS and voice authentication traffic through a telecom provider integration. Configure the provider endpoint, application identifier, evaluation mode, and migration percentage through the **telecomProviderSettings** property on the [smsAuthenticationMethodConfiguration](/graph/api/resources/smsauthenticationmethodconfiguration?view=graph-rest-beta&preserve-view=true) and [voiceAuthenticationMethodConfiguration](/graph/api/resources/voiceauthenticationmethodconfiguration?view=graph-rest-beta&preserve-view=true) resources.
- Added the **identityVerificationEventsConfiguration** property to the [verifiableCredentialsAuthenticationMethodConfiguration](/graph/api/resources/verifiablecredentialsauthenticationmethodconfiguration?view=graph-rest-beta&preserve-view=true) resource. Use it to control tenant-wide collection and exposure of identity verification events and credential provenance information for Verified ID verification.
- Added the [conditionalAccessPolicyPlan](/graph/api/resources/conditionalaccesspolicyplan?view=graph-rest-beta&preserve-view=true) resource type and related methods for grouping shared Conditional Access conditions with scenario-specific rules. Use policy plans to consolidate common targeting conditions and manage rule-specific enforcement controls.
- Added the **settings** relationship to the [conditionalAccessRoot](/graph/api/resources/conditionalaccessroot?view=graph-rest-beta&preserve-view=true) resource and related methods to read, update, and reset tenant-wide user-action exclusions for Conditional Access policies that target all resources.

### Groups

Added the **mailboxId** property to the [group](/graph/api/resources/group?view=graph-rest-beta&preserve-view=true) resource type to identify the Exchange mailbox associated with a Microsoft 365 group. The property is returned only when specified in `$select`.

### Identity and access | Directory management

Added the **isHardDeleteProtectionEnabled** property to the [user](/graph/api/resources/user?view=graph-rest-beta&preserve-view=true) (excluding on-premises synchronized users), [group](/graph/api/resources/group?view=graph-rest-beta&preserve-view=true), [application](/graph/api/resources/application?view=graph-rest-beta&preserve-view=true), and [servicePrincipal](/graph/api/resources/serviceprincipal?view=graph-rest-beta&preserve-view=true) resources. Enable hard deletion protection on existing objects to block permanent deletion for seven days after soft deletion. Once enabled, protection can't be disabled.

### Mail

Added the [importMime](/graph/api/mailfolder-importmime?view=graph-rest-beta&preserve-view=true) method to the [mailFolder](/graph/api/resources/mailfolder?view=graph-rest-beta&preserve-view=true) resource to create a non-draft message in a mail folder directly from MIME content. Unlike [creating a message](/graph/api/mailfolder-post-messages?view=graph-rest-beta&preserve-view=true), which always creates a draft, this method creates the message in a final, non-draft state. The message appears in the destination folder as if it was delivered; however, it doesn't go through transport, isn't stamped as sent, and never appears in the *Sent Items* folder. The action preserves the full MIME content, including internet message headers, body parts, and attachments. Use the **importMime** API to import existing mail into a mailbox, such as to migrate messages from another system.

### Identity and access | Monitoring & health

- Added Agent ID autonomous and interactive sign-in failure monitoring to the [health monitoring alert](/graph/api/resources/healthmonitoring-alert?view=graph-rest-beta&preserve-view=true) resource. Use the `agentId` scenario with the `agentIdAutonomousSignInFailure` and `agentIdInteractiveSignInFailure` alert types to monitor Agent ID sign-in health.

### Mail | Message trace

Added support to identify recalled messages in message trace. Use `recalled` as a supported value of the **status** property of the [exchangeMessageTrace](/graph/api/resources/exchangemessagetrace?view=graph-rest-beta&preserve-view=true) resource.

### Mailbox import and export

- Added the **isHidden** property to the [mailboxFolder](/graph/api/resources/mailboxfolder?view=graph-rest-beta&preserve-view=true) resource to identify hidden mailbox folders.
- Use the existing **includeHiddenFolders** query parameter for [listing folders](/graph/api/mailbox-list-folders?view=graph-rest-beta&preserve-view=true) and [listing child folders](/graph/api/mailboxfolder-list-childfolders?view=graph-rest-beta&preserve-view=true). Set it to `true` to include both hidden and nonhidden folders.

### Reports | Identity and access reports

- Added the [appManagementAudit](/graph/api/resources/appmanagementaudit?view=graph-rest-beta&preserve-view=true) resource type and related methods to retrieve Microsoft Entra application management audit logs. Use these APIs to understand how app management policy restrictions affected application and service principal changes.
- Added the `passwordUpdate` member to the **eventType** property of the [appliedAuthenticationEventListener](/graph/api/resources/appliedauthenticationeventlistener?view=graph-rest-beta&preserve-view=true) resource to identify OnPasswordUpdate custom extension listeners triggered during sign-ins.
- Added methods to the [serviceActivity](/graph/api/resources/serviceactivity?view=graph-rest-beta&preserve-view=true) resource to retrieve counts of successful and failed Agent ID autonomous and interactive sign-ins during a specified time period.
- Added the `notAppliedAllAppsExclusion` and `reportOnlyNotAppliedAllAppsExclusion` members to the **appliedConditionalAccessPolicyResult** enumeration used by the **result** property of [appliedConditionalAccessPolicy](/graph/api/resources/appliedconditionalaccesspolicy?view=graph-rest-beta&preserve-view=true). Use these values to distinguish enabled and report-only policies skipped by an enabled all-apps exclusion from policies that don't apply for other reasons.
- Added the `notEnoughInformation` member to the **appliedConditionalAccessPolicyResult** enumeration used by the **result** property of [appliedConditionalAccessPolicy](/graph/api/resources/appliedconditionalaccesspolicy?view=graph-rest-beta&preserve-view=true). This value indicates that evaluation of an enabled policy lacks enough information to determine whether the policy applies; it isn't a final sign-in outcome and doesn't change policy enforcement.

### Security

Added the **incidentConfiguration** property to the [detectionAction](/graph/api/resources/security-detectionaction?view=graph-rest-beta&preserve-view=true) resource and the [incidentConfiguration](/graph/api/resources/security-incidentconfiguration?view=graph-rest-beta&preserve-view=true) complex type. Use this setting to exclude alerts generated by a custom detection rule from automatic incident correlation and create standalone, single-alert incidents.

### Security | Agentic security

- Added the [agenticSecurityRoot](/graph/api/resources/agenticsecurityroot?view=graph-rest-beta&preserve-view=true) resource and related methods to discover security playbooks, create and monitor investigation sessions, inspect agent progress, and download investigation reports.

### Security | Audit log query

Added 35 members, from `PlannerCustomFieldDefinition` through `MESRawEmailContentMetadata`, to the [auditLogRecordType](/graph/api/resources/security-auditlogrecordtype?view=graph-rest-beta&preserve-view=true) enumeration and added the matching [auditData derived types](/graph/api/resources/security-auditdata-derived-types?view=graph-rest-beta&preserve-view=true) to represent workload-specific audit event payloads.

### Security | Case management

Clarified the existing maximum length of the **message** property on the [comment](/graph/api/resources/security-casemanagement-comment?view=graph-rest-beta&preserve-view=true) resource: 1,000 characters for incident cases and 5,000 characters for generic cases. These limits apply when you [create a comment activity](/graph/api/security-casemanagement-case-post-activities?view=graph-rest-beta&preserve-view=true). The 5,000-character limit also applies when you [update a comment activity](/graph/api/security-casemanagement-activity-update?view=graph-rest-beta&preserve-view=true) in a generic case; the update of comment activities in incident cases remains unsupported.

### Security | Data security and compliance

- Applications can now supply one or more sensitivity labels with file content submitted to the [processContent](/graph/api/userdatasecurityandgovernance-processcontent?view=graph-rest-beta&preserve-view=true) API by using the **sensitivityLabels** property of [processContentMetadataBase](/graph/api/resources/processcontentmetadatabase?view=graph-rest-beta&preserve-view=true).
- Added the `unknownFutureValue` member to the [applicationMode](/graph/api/resources/enums?view=graph-rest-beta&preserve-view=true#applicationmode-values) enumeration as a sentinel for future application modes.
- Updated the **evaluationErrorType** enumeration to use customer-facing reasons for incomplete policy evaluations, and removed the **errorMessage** property from the [evaluationErrorDetail](/graph/api/resources/evaluationerrordetail?view=graph-rest-beta&preserve-view=true) complex type. Use **errorType** to identify why an evaluation couldn't be completed.

### Security | Workbooks

Added the [workbook](/graph/api/resources/security-workbook?view=graph-rest-beta&preserve-view=true) resource type and related methods to manage tenant-scoped Microsoft Security workbook documents. Use stable IDs for repeatable deployments and replace a workbook's JSON content as a complete document.

### Teamwork and communications | Messaging

- Added methods to [get a custom emoji or its raw image content](/graph/api/teamworkcustomemoji-get?view=graph-rest-beta&preserve-view=true) and [delete a custom emoji](/graph/api/teamworkcustomemoji-delete?view=graph-rest-beta&preserve-view=true) by display name.
- Updated the [teamworkCustomEmoji](/graph/api/resources/teamworkcustomemoji?view=graph-rest-beta&preserve-view=true) resource to inherit its identifier, binary content, content type, and media-stream behavior from [teamworkHostedContent](/graph/api/resources/teamworkhostedcontent?view=graph-rest-beta&preserve-view=true).
- Added support for setting and unsetting custom emoji reactions on chat messages by specifying a display name (**displayName**), service-issued identifier (**reactionId**), or both. For more information, see [chatMessageReaction](/graph/api/resources/chatmessagereaction?view=graph-rest-beta&preserve-view=true).

## Contribute to Microsoft Graph

Are there scenarios you'd like Microsoft Graph to support?

- Suggest and vote for new features by using the [Microsoft Graph Feedback Portal](https://aka.ms/graphfeedback). Some new features originate as popular requests from the developer community. The Microsoft Graph team regularly evaluates customer needs and releases new features to the beta (`https://graph.microsoft.com/beta`) and v1.0 (`https://graph.microsoft.com/v1.0`) endpoints.

- [Join](https://aka.ms/m365-dev-call) the weekly Microsoft 365 platform community call and become an active member of the Microsoft Graph community. To discover the full calendar of developer calls, visit the [Microsoft 365 and Power Platform community page](https://aka.ms/community/calls).

- [Join](https://ux.microsoft.com/Panel/M365Devs?utm_source=graphDocs) our research panel to provide your input on our developer experiences.

## Related content
- [Microsoft Graph developer blog](https://devblogs.microsoft.com/microsoft365dev/category/microsoft-graph/).
- [Microsoft Graph API changelog](https://developer.microsoft.com/graph/changelog/).
- [Microsoft Graph what's new history](whats-new-earlier.md).
