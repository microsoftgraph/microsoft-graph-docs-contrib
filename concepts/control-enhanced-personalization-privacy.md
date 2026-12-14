---
title: "Microsoft Copilot enhanced personalization control | Microsoft Learn."
description: "Looking to learn about Microsoft Copilot enhanced personalization? Learn what it is, and how to control it respecting your privacy through Microsoft Learn."
author: "torbjorn33"
ms.author: "torbh"
ms.subservice: "microsoft-365-copilot"
ms.topic: overview
ms.date: 01/12/2026

#customer intent: As an M365 User, I want to understand the Enhanced Personalization control so that I can make an informed choice on the impact of keeping it enabled, or disabling it to my Microsoft Copilot experience.

---

# Enhanced personalization control

Work IQ is the intelligence layer that powers Microsoft 365 Copilot and AI agents. One of its foundational capabilities is **memory**. This memory is built up over time to give Copilot and agents an understanding of individual users, their preferences, and how they work.

The enhanced personalization control governs the organization's consent to the data processing required to generate memory. When disabled, memory generation stops and dependent features, including Memory in Work IQ and recommendations in Copilot, are disabled. Access to memory for agents through Work IQ MCP can be governed by additional organizational policies.

## Data processing scenario

When the enhanced personalization control is enabled, Microsoft processes user data connected to Microsoft 365 to generate memory that helps Copilot and agents understand individual users, their preferences, and how they work. This enables them to deliver more personalized assistance without requiring users to repeatedly provide the same preferences and background information.

Processed data may include:

- Microsoft Teams chats
- Outlook emails
- Microsoft meeting transcripts
- User profile information, such as job title
- Data from connectors
- Chats with AI assistants, such as Copilot Chat

Only data accessible to the user is processed. Generated memory remains confidential and is not shared with other users, ensuring user privacy. The data is used solely to make the individual user's tools more efficient and personalized to them.

The enhanced personalization control governs consent to this data processing. It does not, by itself, determine which agents can access memory through Work IQ MCP. Such access can be subject to additional organizational policies.

Tenant administrators, such as the Global Administrator role, can disable enhanced personalization for their organization or specific groups of users.

## Dependent features

The following features are dependent on the data processing scenario, and will be disabled for use if the control is disabled:

**[Memory in Work IQ](/microsoft-365/copilot/copilot-personalization-memory)** makes Copilot and agents personalized to you and your work.

**Personalized recommendations.** Users with Memory in Work IQ enabled can discover capabilities through recommendations tailored to their role, experience level, and previous interactions. Examples:

- Recommending relevant capabilities based on the user's role
- Adjusting recommendations to the user's experience level
- Using previous interactions to reduce generic or repetitive recommendations

## Relationship to other controls

Organizations can govern memory through two complementary mechanisms:

| | Enhanced personalization control | Work IQ MCP policies |
|---|---|---|
| **Purpose** | Govern consent to generate memory | Govern agent access to memory and other resources |
| **Controls** | Data processing required for memory generation | Access through Work IQ MCP |
| **When disabled or restricted** | Memory is not generated; dependent features are disabled | Agent access is restricted according to policy |
| **Scope** | Memory in Work IQ and other dependent features | Agents accessing memory through Work IQ MCP |

## Related content

- [Enhanced personalization](/graph/api/resources/enhancedpersonalizationsetting)
