---
title: "updateAlertActionPayload resource type"
description: "Defines the alert fields to update for a security automation rule action."
author: "idansabov"
ms.date: 11/01/2026
ms.localizationpriority: medium
ms.subservice: security
doc_type: resourcePageType
---

# updateAlertActionPayload resource type

Namespace: microsoft.graph.security.automation

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Use this payload to change the status of the matching alert. This action updates the alert itself rather than starting a playbook.

Set the [rule action's](../resources/security-automation-ruleaction.md) **actionType** to `updateAlert` and use this type in **actionRequestPayload**. Supply the status, classification, and a determination compatible with that classification. Don't treat alert severity alone as evidence that an alert is benign.

Inherits from [microsoft.graph.security.automation.actionRequestPayload](../resources/security-automation-actionrequestpayload.md).


## Methods
None.

## Properties
|Property|Type|Description|
|:---|:---|:---|
|assignedTo|String|The user to assign the alert to. The maximum length is 100 characters.|
|classification|microsoft.graph.security.automation.updateAlertClassification|The required classification to set on the alert. The possible values are: `falsePositive`, `truePositive`, `informationalExpectedActivity`, `unknownFutureValue` (don't send this value in requests).|
|determination|microsoft.graph.security.automation.updateAlertDetermination|The required determination to set on the alert. The possible values are: `malware`, `securityTesting`, `unwantedSoftware`, `other`, `multiStagedAttack`, `compromisedAccount`, `phishing`, `maliciousUserActivity`, `notMalicious`, `notEnoughDataToValidate`, `confirmedActivity`, `lineOfBusinessApplication`, `unknownFutureValue` (don't send this value in requests).|
|status|microsoft.graph.security.automation.updateAlertStatus|The required status to set on the alert. The possible values are: `new`, `inProgress`, `resolved`, `unknownFutureValue` (don't send this value in requests).|

## Relationships
None.

## JSON representation
The following JSON representation shows the resource type.
<!-- {
  "blockType": "resource",
  "@odata.type": "microsoft.graph.security.automation.updateAlertActionPayload"
}
-->
``` json
{
  "@odata.type": "#microsoft.graph.security.automation.updateAlertActionPayload",
  "status": "String",
  "classification": "String",
  "determination": "String",
  "assignedTo": "String"
}
```
