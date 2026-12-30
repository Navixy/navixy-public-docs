---
description: >-
  Ask Claude Code, Cursor, or another AI client about your trips, driving,
  fuel, and dashboards, and get answers from your Reports and Dashboards data.
tags:
  - overview
  - beta
---

# Analytics MCP

To find out how your fleet drove last week, you usually open Reports, choose a report, and set the period and the assets. With Analytics MCP, you ask the AI client that you already use, such as Claude Code or Cursor. The client reads the data from Navixy Reports and Dashboards and answers you.

[MCP (Model Context Protocol)](https://modelcontextprotocol.io/) is an open standard that lets an AI client use the tools of other services. Claude Code, Cursor, and many other AI clients support it. Analytics MCP is an MCP server: it gives your AI client tools that read data from Navixy. It only reads data, and it can't create, change, or delete anything in Navixy.

You can ask questions like these:

* "How many kilometers did my vehicles drive last week?"
* "Which vehicle drove the farthest last week, and what was its top speed?"
* "Which vehicles had the most harsh braking per 100 km last month?"
* "What stands out on the Trips dashboard in the last 7 days, compared with the 7 days before?"
* "Prepare a Trips and stops report for Volvo FH 4521 for yesterday and give me the link."

## What you can do

After you connect your AI client, it can do these things:

* Read Reports figures, such as distance, driving violations, fuel use, visits to geo objects, and sensor readings, for the period and the assets that you name.
* Read single trips, violations, fuel events, and visits, the track of a trip, and sensor readings over time.
* Read most of a dashboard's panels as the dashboard page shows them, and compare a period with the period before it. The map, the **Geo objects** panel, the **SOS events** and **Seatbelt violations** panels, and the trip details table aren't included.
* Prepare a report and give you a link that opens it in Reports, with the report type, the period, and the assets already set.
* Read every workspace that the API key's role covers, through one connection. When the key covers several workspaces, the client asks you which workspace to read.

## Who it is for

Analytics MCP is for anyone who works with Reports and Dashboards and wants answers without building each report by hand. For example, a fleet manager asks for last week's mileage in a chat, or an analyst asks the AI client to compare the trips of two vehicles.

It also helps a developer whose coding agent needs real report data while it builds an app. The app itself doesn't use Analytics MCP. It calls the Navixy APIs with an API key of its own.

## How the connection works

An AI client can't see your Navixy data on its own. Analytics MCP connects the client to Reports and Dashboards. When you ask a question, the client chooses one of the server's tools, reads the data, and answers you. The server describes its tools to the client, so you never need to call a tool by name.

The AI client signs in with an API key that a member of your organization creates in [Navixy Console](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/), the Navixy administration tool. Each key has one role. A role is a set of access rights that an administrator gives to users and API keys in Console. The key's role decides what the client can read:

* The workspaces: The client reads every workspace that the role covers.
* The products: The client reads Reports data only when the role includes Reports, and Dashboards data only when the role includes Dashboards.
* The data inside each product: The client reads only the report templates and dashboards that the role allows. It also reads only the assets, devices, and geo objects that the role allows in Business Data Repository, the product where Navixy stores them.

### Which data the key gives access to

The key gives the AI client access to the same data that a person with the key's role sees in Reports and Dashboards. This includes location data: the last known positions of assets on a dashboard, where each trip started and ended, where each stop and each violation took place, and the track of each trip.

No other setting in Navixy allows or blocks AI clients. The API key is the only permission that the client needs. To stop the client's access, delete the key in Console. The client loses access within 5 minutes.

Create a separate key for each AI client, with a role that covers only what the client needs. The client sends the data that it reads to its language model, so the client's vendor receives that data.

## Supported AI clients

Analytics MCP works with AI clients that connect to a remote MCP server and send an API key with every request. These clients connect in this way:

* Claude Code
* Cursor
* VS Code with GitHub Copilot
* Codex
* Claude Desktop, through the `mcp-remote` program
* Gemini CLI and opencode

An AI client that runs in a web page can't connect. Analytics MCP refuses requests from web pages, to protect against attacks from websites.

## Where to start

* [Connect Analytics MCP](connect-analytics-mcp.md): Create an API key, add the server to your AI client, and ask your first question.
* [Reports in Analytics MCP](reports.md): Find the report questions that work, and the data that the client reads from each report type.
* [Dashboards in Analytics MCP](dashboards.md): Find the dashboard questions that work, and the data that the client reads from each dashboard.
* [Analytics MCP tools](tools.md): Look up the `context` tool, the parameters that every tool has, the limits, and the errors.
* [Troubleshooting Analytics MCP](troubleshooting.md): Fix an AI client that can't connect or gets no data.

## See also

* [AI solutions](../README.md): Compare Analytics MCP with the other Navixy AI tools, and choose the tool that fits your task.
* [API keys](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/api-keys) in the Console documentation: Learn how API keys work and when a key stops working.
