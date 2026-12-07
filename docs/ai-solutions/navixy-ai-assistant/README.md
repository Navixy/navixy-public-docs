---
description: >-
  Ask Navixy AI Assistant about your fleet in the Navixy product where you
  work. It answers from your live data, and no setup is needed.
tags:
  - overview
  - beta
---

# Navixy AI Assistant

Navixy AI Assistant is built into Navixy products. In each product, it's specialized in the work that you do there and answers from your live data. It needs no setup, no API key, and no AI client of your own.

<figure><img src="../.gitbook/assets/navixy-ai-assistant-products.png" alt="A figure on a dark navy background with the Navixy logo, the headline AI Assistant, and the line Built into Navixy products, specialized in each one. Below it, three product pages overlap, each with its assistant panel open, and each page is larger than the one in front of it. In front, the Console hub in Navixy Console lists the products of the workspace, and the AI Assistant panel next to it shows the assistant's first message, which asks for today's task. Behind it, the Trips and stops report in Reports has the Ask panel open with four example questions: Trips of all my assets yesterday, Sensor readings for last week, Driving violations for last week, and Which reports can I run. At the back, the Live status dashboard in Dashboards has the Ask panel open with two example questions: Which assets are offline, and What stands out on this dashboard."><figcaption><p>Navixy AI Assistant in Navixy products</p></figcaption></figure>

Open the assistant in the product where you work, then ask your question in plain language.

## What you can ask

The assistant answers different questions in each product:

| Where | Specialized in | Example |
| --- | --- | --- |
| [Console](console.md) | Your organization and workspace: assets, users and access, billing, and how to use Navixy features. It also prepares changes that you approve, such as a new asset. | "Where are my assets right now?" |
| [Reports](reports.md) | Building a report from a request in plain language and your report totals | "Trips of all my assets yesterday" |
| [Dashboards](dashboards.md) | The figures on your dashboards and how they changed since the previous period | "Which assets are offline?" |
| [Tracking and Business Data Repository](tracking-and-bdr.md) | Your assets: where they are, their trips, sensor readings, and safety events. It also prepares new assets, asset types, and geo object types for you to create in one click. | "Which assets are moving?" |

## What the assistant can see

These points apply to the assistant in every product:

* It works in your own account and sees only what your roles allow. To learn more about roles and access rights, see [Users and roles](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) in the Console documentation.
* It runs on a language model, and a language model can make mistakes. Check important answers in Navixy before you act on them.

Each product has its own rules for questions and conversations. They decide how many questions you can ask, whether you can go back to an earlier conversation, and how long the assistant keeps a conversation. To learn the rules for a product, open its page from the table in [What you can ask](#what-you-can-ask).

## AI Assistant in Navixy 3

[Navixy 3](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/), the previous generation of the Navixy platform, and its [Admin Panel](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/) have an AI Assistant of their own. It answers questions about Navixy features, GPS devices, and the Navixy APIs from the Navixy documentation. It also answers from the live data of your account: your trackers and their routes in the platform, and your users, trackers, tariff plans, and billing in its Admin Panel.

To open it in the platform, click the assistant in the lower-right corner of the screen. In its Admin Panel, select it on the sidebar. To learn how to use it, see [Navixy AI Assistant](https://app.gitbook.com/s/gh5cGQ23uFYTcp7Fj7Yd/navixy-ai-assistant) in the Navixy 3 documentation.

## Ask a question from your own AI client

To ask about your reports and dashboards from Claude Code, Cursor, or another AI client that you already use, connect the client to [Analytics MCP](../analytics-mcp/README.md). To ask about the rest of your fleet data from your AI client, connect it to Navixy MCP Server. Navixy MCP Server is coming soon.

## See also

* [AI Assistant in Console](console.md): Learn what the assistant answers in Console and which changes it prepares for you.
* [Ask AI in Reports](reports.md): Learn how to ask for a report in plain language.
* [Ask AI in Dashboards](dashboards.md): Learn which questions the assistant answers about your dashboards.
* [AI Assistant in Tracking and Business Data Repository](tracking-and-bdr.md): Learn what the assistant answers about your assets and which drafts it prepares.
* [Use Navixy documentation with AI](../use-navixy-documentation-with-ai.md): Give your AI client access to the Navixy documentation.
