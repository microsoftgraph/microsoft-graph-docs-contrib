---
title: "chatMessage resource type"
description: "Represents an individual chat message in a channel or chat entity."
doc_type: resourcePageType
ms.localizationpriority: medium
author: "RamjotSingh"
ms.subservice: "teams"
ms.date: 10/02/2024
---

# chatMessage resource type

Namespace: microsoft.graph

[!INCLUDE [beta-disclaimer](../../includes/beta-disclaimer.md)]

Represents an individual chat message within a [channel](channel.md) or [chat](chat.md). The message can be a root message or part of a thread that is defined by the **replyToId** property in the message.

The [targetedChatMessage](targetedchatmessage.md) resource is a specialized type of chat message that is visible only to specified recipients. For more information, see [targetedChatMessage](targetedchatmessage.md).

> **Note**: This resource supports subscribing to changes (create, update, and delete) using [change notifications](../resources/change-notifications-api-overview.md). This allows callers to subscribe and get changes in real time. For details, see [Get notifications for messages](/graph/teams-changenotifications-chatMessage).

## Methods

| Method       | Return Type  |Description|
|:---------------|:--------|:----------|
|**Channel messages**| | |
|[List messages in channel](../api/channel-list-messages.md) | [chatMessage](chatmessage.md) collection | List of all root messages in a channel.|
|[Create subscription for new channel messages](../api/subscription-post-subscriptions.md) | [subscription](subscription.md) | Listen for new, edited, and deleted messages, and reactions to them. |
|[Get message in channel](../api/chatmessage-get.md) | [chatMessage](chatmessage.md) | Get a single root message in a channel.|
|[Send message in channel](../api/chatmessage-post.md) | [chatMessage](chatmessage.md)| Create a new root message in a channel.|
|[Update message in channel](../api/chatmessage-update.md)| None | Update the properties of a chat message.|
|[Delete message in channel](../api/chatmessage-softdelete.md)| None | Delete the message in a channel.|
|[Undo the deletion of a message in channel](../api/chatmessage-undosoftdelete.md)|None| Undelete the message in a channel.|
|[Set reaction to a message in channel](../api/chatmessage-setreaction.md)|None| Set reaction to a message in a channel.|
|[Unset reaction to a message in channel](../api/chatmessage-unsetreaction.md)|None| Unset reaction to a message in a channel.|
|**Channel message replies**| | |
|[List replies to message](../api/chatmessage-list-replies.md) | [chatMessage](chatmessage.md) collection| List of all replies to a chat message in channel.|
|[Get reply message in channel](../api/chatmessage-get.md) | [chatMessage](chatmessage.md) | Get a single reply message in a channel.|
|[Reply to a message in channel](../api/chatmessage-post-replies.md) | [chatMessage](chatmessage.md)| Reply to an existing chat message in a channel.|
|[Update reply message](../api/chatmessage-update.md)|[chatMessage](chatmessage.md)| Update the properties of a chat message.|
|[Delete reply message in channel](../api/chatmessage-softdelete.md)|[chatMessage](chatmessage.md)| Delete the single reply message in a channel.|
|[Undo deletion of a reply message in channel](../api/chatmessage-undosoftdelete.md)|[chatMessage](chatmessage.md)| Undelete the single reply message in a channel.|
|[Set reaction to a reply message in channel](../api/chatmessage-setreaction.md)|[chatMessage](chatmessage.md)| Set reaction to a reply message in a channel.|
|[Unset reaction to a reply message in channel](../api/chatmessage-unsetreaction.md)|[chatMessage](chatmessage.md)| Unset reaction to a reply message in a channel.|
|**Chat messages**| | |
|[List messages in chat](../api/chat-list-messages.md)  | [chatMessage](../resources/chatmessage.md) | List chat messages in a chat. |
|[Get message in chat](../api/chatmessage-get.md)  | [chatMessage](../resources/chatmessage.md) | Get a single chat message in a chat. |
|[Get messages across all chats for user](../api/chats-getallmessages.md)| [chat](chat.md) collection| Get messages from all chats that a user is a participant in, including 1:1 chats, group chats, and meeting chats. |
|[Get delta chat messages for user](../api/chatmessage-delta.md)  | [chatMessage](../resources/chatmessage.md) collection | Get the list of [messages](../resources/chatmessage.md) from all [chats](../resources/chat.md) in which a user is a participant, including one-on-one chats, group chats, and meeting chats. |
|[Get all channel messages](../api/channel-getallmessages.md)|[channel](channel.md) collection | Get all messages from all channels that a user is a participant in. |
|[Create subscription for new chat messages](../api/subscription-post-subscriptions.md) | [subscription](subscription.md) | Listen for new, edited, and deleted chat messages, and reactions to them. |
|[Send message in chat](../api/chat-post-messages.md) | [chatMessage](chatmessage.md)| Send a chat message in an existing 1:1 or group chat conversation.|
|[Update message in chat](../api/chatmessage-update.md)|[chatMessage](chatmessage.md)| Update the properties of a chat message.|
|[Delete message in chat](../api/chatmessage-softdelete.md)|[chatMessage](chatmessage.md)| Delete the message of a chat.|
|[Undo the deletion of a message in chat](../api/chatmessage-undosoftdelete.md)|[chatMessage](chatmessage.md)| Undelete the message in a chat.|
|[Set reaction to a message in chat](../api/chatmessage-setreaction.md)|[chatMessage](chatmessage.md)| Set reaction to a message in a chat.|
|[Unset reaction to a message in chat](../api/chatmessage-unsetreaction.md)|[chatMessage](chatmessage.md)| Unset reaction to a message in a chat.|
|[Forward message to chat](../api/chatmessage-forwardtochat.md)|[forwardToChatResult](forwardtochatresult.md) collection|Forward a [chat message](../resources/chatmessage.md), a [channel message](../resources/chatmessage.md), or a [channel message reply](../resources/chatmessage.md) to a [chat](../resources/chat.md).|
|[Reply with quote](../api/chatmessage-replywithquote.md)|[chatMessage](chatmessage.md)|Reply with quote to a single [chat message](../resources/chatmessage.md) or multiple chat messages in a [chat](../resources/chat.md).|
|**Chat message replies**| | |
|[List replies in chat](../api/chatmessage-list-replies.md)|[chatMessage](../resources/chatmessage.md) collection| List all the replies to a [message](../resources/chatmessage.md) in a [channel](../resources/channel.md) of a team or in a [chat](../resources/chat.md).|
|[Get reply in chat](../api/chatmessage-get.md)|[chatMessage](../resources/chatmessage.md)| Retrieve a single [message](../resources/chatmessage.md) or a [message reply](../resources/chatmessage.md) in a [channel](../resources/channel.md) or a [chat](../resources/chat.md).|
|[Reply to message in chat](../api/chatmessage-post-replies.md)|[chatMessage](../resources/chatmessage.md)| Send a new reply to a [chatMessage](../resources/chatmessage.md) in a specified [channel](../resources/channel.md) or [chat](../resources/chat.md).|
|[Update reply in chat](../api/chatmessage-update.md)|None| Update a [chatMessage](../resources/chatMessage.md) object.|
|[Delete reply in chat](../api/chatmessage-softdelete.md)|None| Delete a single [chatMessage](../resources/chatmessage.md) or a [chat message reply](../resources/chatmessage.md) in a [channel](../resources/channel.md) or a [chat](../resources/chat.md).|
|[Undo deletion of reply in chat](../api/chatmessage-undosoftdelete.md)|None| Undo soft deletion of a single [chatMessage](../resources/chatmessage.md) or a [chat message reply](../resources/chatmessage.md) in a [channel](../resources/channel.md) or a [chat](../resources/chat.md).|
|[List hosted content in chat reply](../api/chatmessage-list-hostedcontents.md)|[chatMessageHostedContent](../resources/chatmessagehostedcontent.md) collection| Retrieve the list of [chatMessageHostedContent](../resources/chatmessagehostedcontent.md) objects from a message.|
|[Get hosted content in chat reply](../api/chatmessagehostedcontent-get.md)|[chatMessageHostedContent](../resources/chatmessagehostedcontent.md)| Retrieve the properties and relationships of [chatMessageHostedContent](../resources/chatmessagehostedcontent.md) object.|
|**Hosted content**| | |
|[List all hosted content](../api/chatmessage-list-hostedcontents.md) | [chatMessageHostedContent](../resources/chatmessagehostedcontent.md) collection| Get all hosted contents associated with a message.|
|[Get hosted content](../api/chatmessagehostedcontent-get.md) | [chatMessageHostedContent](../resources/chatmessagehostedcontent.md) | Get hosted content (and its bytes) for a message.|

## Properties

| Property   | Type |Description|
|:---------------|:--------|:----------|
|attachments|[chatMessageAttachment](chatmessageattachment.md) collection |References to attached objects like files, tabs, meetings etc.|
|body|[chatMessageBody](chatmessagebody.md)|Plaintext/HTML/Markdown representation of the content of the chat message. Representation is specified by the **messageBodyContentType** (or deprecated **contentType**) property inside the body. The content is always in HTML if the chat message contains a [chatMessageMention](chatmessagemention.md). |
|channelIdentity|[channelIdentity](channelidentity.md)|If the message was sent in a channel, represents identity of the channel.|
|chatId|string|If the message was sent in a **chat**, represents the identity of the **chat**.|
|citations|[chatMessageCitation](chatmessagecitation.md) collection|Read-only. Inline citations that reference external sources cited in the message. Citations are system-generated for bot messages and appear as a typed collection.|
|createdDateTime|dateTimeOffset|Timestamp of when the chat message was created.|
|deletedDateTime|dateTimeOffset|Read-only. Timestamp at which the chat message was deleted, or null if not deleted. |
|etag| string | Read-only. Version number of the chat message. |
|eventDetail|[eventMessageDetail](../resources/eventmessagedetail.md)|Read-only.  If present, represents details of an event that happened in a **chat**, a **channel**, or a **team**, for example, adding new members. For event messages, the **messageType** property will be set to `systemEventMessage`.|
|from|[chatMessageFromIdentitySet](chatmessagefromidentityset.md)| Details of the sender of the chat message. Can only be set during [migration](/microsoftteams/platform/graph-api/import-messages/import-external-messages-to-teams).|
|id|String| Read-only. Unique ID of the message. IDs are unique within a chat/channel/reply-to-message, but might be duplicated in other chats/channels/reply-to-messages.|
|importance|chatMessageImportance|The importance of the message. The possible values are: `normal`, `high`, `urgent`, `unknownFutureValue`. |
|lastEditedDateTime|dateTimeOffset|Read-only. Timestamp when edits to the chat message were made. Triggers an "Edited" flag in the Teams UI. If no edits are made the value is `null`.|
|lastModifiedDateTime|dateTimeOffset|Read-only. Timestamp when the chat message is created (initial setting) or modified, including when a reaction is added or removed. |
|locale|string|Locale of the chat message set by the client. Always set to `en-us`.|
|mentions|[chatMessageMention](chatmessagemention.md) collection| List of entities mentioned in the chat message. Supported entities are: user, bot, team, channel, chat, and tag.|
|messageHistory|[chatMessageHistoryItem](../resources/chatmessagehistoryitem.md) collection|List of activity history of a message item, including modification time and actions, such as reactionAdded, reactionRemoved, or reaction changes, on the message.
|messageType|chatMessageType|The type of chat message. The possible values are: `message`, `chatEvent`, `typing`, `unknownFutureValue`, `systemEventMessage`. Use the `Prefer: include-unknown-enum-members` request header to get the following members in this [evolvable enum](/graph/best-practices-concept#handling-future-members-in-evolvable-enumerations): `systemEventMessage`.|
|migrationDetails|[migrationDetails](../resources/migrationdetails.md)|Details of a migration that this message took part in, such as when the message was copied to a channel because the chat that contained it was converted to a channel. `null` if the message wasn't migrated. Read-only.|
|onBehalfOf|[chatMessageFromIdentitySet](chatmessagefromidentityset.md)| User attribution of the message when [bot](/microsoftteams/platform/messaging-extensions/how-to/action-commands/respond-to-task-module-submit?tabs=dotnet%2Cdotnet-1#user-attribution-for-bots-messages) sends a message on behalf of a user.|
|policyViolation | [chatMessagePolicyViolation](chatmessagepolicyviolation.md) |Defines the properties of a policy violation set by a data loss prevention (DLP) application.|
|reactions| [chatMessageReaction](chatmessagereaction.md) collection | Reactions for this chat message (for example, Like).|
|replyToId| string | Read-only. ID of the parent chat message or root chat message of the thread. (Only applies to chat messages in channels, not chats.) |
|subject|string| The subject of the chat message, in plaintext.|
|summary|string| Summary text of the chat message that could be used for push notifications and summary views or fall back views. Only applies to channel chat messages, not chat messages in a chat. |
|webUrl|string|Read-only. Link to the message in Microsoft Teams.|

### Instance attributes

Instance attributes are properties with special behaviors. These properties are temporary and either define behavior the service should perform or provide short-term property values.

| Property name | Type | Description |
|:--------------|:-----|:------------|
| @microsoft.graph.hasReplies | Boolean | Read-only. Indicates whether the message is known to have replies. Returns `true` or `false` when reply existence is known and is omitted when unknown. The annotation can be returned for messages in chats and channels, including replies, and in rich change notifications. Known values are returned automatically; the `Prefer: odata.include-annotations` header and expansion of the **replies** relationship aren't required. The annotation doesn't support `$select`, `$filter`, `$orderby`, or `$search`. |

## Relationships

| Relationship   | Type    | Description |
|:---------------|:--------|:----------|
|replies|[chatMessage](chatmessage.md) collection| Replies for a specified message. Supports `$expand` for channel messages. |
|hostedContents|[chatMessageHostedContent](chatmessagehostedcontent.md) collection| Content in a message hosted by Microsoft Teams - for example, images or code snippets. |

## JSON representation

The following JSON representation shows the resource type.

<!-- {
  "blockType": "resource",
  "optionalProperties": [
    "@microsoft.graph.hasReplies",
    "replyToId",
    "lastEditedDateTime",
    "deletedDateTime",
    "subject",
    "summary",
    "attachments",
    "mentions",
    "citations",
    "reactions",
    "policyViolation",
    "chatId",
    "channelIdentity"
  ],
  "baseType": "microsoft.graph.entity",
  "@odata.type": "microsoft.graph.chatMessage"
}-->

```json
{
  "@microsoft.graph.hasReplies": "Boolean",
  "attachments": [{"@odata.type": "microsoft.graph.chatMessageAttachment"}],
  "body": {"@odata.type": "microsoft.graph.chatMessageBody"},
  "channelIdentity": {"@odata.type": "microsoft.graph.channelIdentity"},
  "chatId": "String",
  "citations": [{"@odata.type": "microsoft.graph.chatMessageCitation"}],
  "createdDateTime": "String (timestamp)",
  "deletedDateTime": "String (timestamp)",
  "etag": "String",
  "eventDetail": {"@odata.type": "microsoft.graph.eventMessageDetail"},
  "from": {"@odata.type": "microsoft.graph.chatMessageFromIdentitySet"},
  "id": "String (identifier)",
  "importance": "String",
  "lastEditedDateTime": "String (timestamp)",
  "lastModifiedDateTime": "String (timestamp)",
  "locale": "String",
  "mentions": [{"@odata.type": "microsoft.graph.chatMessageMention"}],
  "messageHistory": [{"@odata.type": "microsoft.graph.chatMessageHistoryItem"}],
  "messageType": "String",
  "migrationDetails": {"@odata.type": "microsoft.graph.migrationDetails"},
  "onBehalfOf": {"@odata.type": "microsoft.graph.chatMessageFromIdentitySet"},
  "policyViolation": {"@odata.type": "microsoft.graph.chatMessagePolicyViolation"},
  "reactions": [{"@odata.type": "microsoft.graph.chatMessageReaction"}],
  "replyToId": "String (identifier)",
  "subject": "String",
  "summary": "String",
  "webUrl": "String"
}
```

<!-- uuid: 8fcb5dbc-d5aa-4681-8e31-b001d5168d79
2015-10-25 14:57:30 UTC -->
<!--
{
  "type": "#page.annotation",
  "description": "chat message resource",
  "keywords": "",
  "section": "documentation",
  "tocPath": "",
  "suppressions": []
}
-->
