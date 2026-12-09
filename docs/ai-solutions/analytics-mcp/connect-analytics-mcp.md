---
description: >-
  Connect Claude Code, Cursor, VS Code, Codex, or another AI client to your
  Reports and Dashboards data with a Console API key, and ask a first question.
tags:
  - guide
  - beta
---

# Connect Analytics MCP

At the end of this guide, your AI client reads your Reports and Dashboards data and answers a first question. The guide is for anyone who uses an AI client such as Claude Code or Cursor, and the connection takes a few minutes.

Your AI client needs two things: an API key and your region's server address. With the key and the address, most clients can set up the connection themselves when you ask them.

Before you start, make sure that you have the following:

* An AI client that can send a request header to a remote MCP server. See [Supported AI clients](README.md#supported-ai-clients).
* Access to [Navixy Console](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/), the Navixy administration tool, where you create the API key. Anyone with access to Console can create a key.
* A workspace that includes Reports, Dashboards, or both.

## Connect your AI client

To connect your AI client to Analytics MCP, follow these steps:

{% stepper %}
{% step %}

### Choose a role for the key

The key's role decides which workspaces, products, and data the AI client can read. Use a role of your organization or create a role for AI clients. A system role, such as Owner, can't be given to an API key. Check that the role includes these products:

* **Reports**, with the **Standard reporting** feature and the report templates of the data that the client may read. Each report template needs both **View** and **execute**. Besides the report types, the **Fuel** template gives access to fuel data, and the **Locations and visits** template gives access to visits to geo objects. These 2 templates have no report page.
* **Dashboards**, with the **Standard dashboards** feature and the dashboards that the client may read.
* **Business Data Repository**, with the **View** action for assets and devices. To read visits to geo objects in Reports, the role also needs the **View** action for geo objects. To read fuel data, the **View** action must cover all devices.

Without Business Data Repository, Reports and Dashboards return data with no assets. Without the **View** action for geo objects, Reports returns no visits, and no driving violations that name a geo object, such as zone exits. Dashboards doesn't need access to geo objects. A role without Reports or without Dashboards works too: the client reads only the product that the role includes.

Analytics MCP only reads data, so the role needs only the **View** action in Business Data Repository. A role with more actions also works, but the same key could then change data through other Navixy APIs.

To create a role, see [Create a role](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles/manage-roles#create-a-role) in the Console documentation.
{% endstep %}

{% step %}

### Create an API key

The API key is how your AI client signs in to Navixy.

In Console, in the top navigation bar, select a workspace that the role covers. Then go to **API keys** and create a key with the role. Name the key after the AI client, such as Claude Code. Copy the key and keep it in a safe place: Console shows it only once.

The key works in every workspace that its role covers, not only in the workspace that you selected. See [Create an API key](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/api-keys/manage-api-keys#create-an-api-key) in the Console documentation.
{% endstep %}

{% step %}

### Find your server address

Analytics MCP has one address for each region:

| Region | Console address | Analytics MCP address |
| ------ | --------------- | --------------------- |
| Europe | `https://console.eu.navixy.com/` | `https://analytics-mcp.eu.navixy.com/` |
| United States | `https://console.us.navixy.com/` | `https://analytics-mcp.us.navixy.com/` |

Use the address of the region where you created the key. Your Console address shows the region. The same address serves every workspace in your organization in that region, so the address has no workspace ID.
{% endstep %}

{% step %}

### Ask your AI client to connect

The fastest way to connect is to ask the AI client itself, because AI clients change their settings often. Send this prompt. Replace `<REGION>` with `eu` or `us`:

```text
Add a remote MCP server named "navixy-analytics" at this address:
https://analytics-mcp.<REGION>.navixy.com/

The server needs my API key after "Authorization: Bearer" with every request. Don't ask me for the key in this chat. Set up everything else,
then tell me where to put the key.
```

The AI client adds the server or tells you which setting or file to change. Enter the key as the client says, then restart the client.

{% hint style="warning" %}
Don't paste the API key into the conversation. The AI client sends everything that you write to its language model, so the client's vendor may get access to the key.
{% endhint %}

To set up the AI client yourself, use the example for your client. Replace `<REGION>` with `eu` or `us`, and replace `<YOUR_API_KEY>` with your key.

{% tabs %}
{% tab title="Claude Code" %}
Run this command in a terminal, in one line:

```bash
claude mcp add --transport http --scope user navixy-analytics https://analytics-mcp.<REGION>.navixy.com/ --header "Authorization: Bearer <YOUR_API_KEY>"
```

`--scope user` adds the server for all your projects, including Claude Code sessions in the Claude desktop app. Without it, Claude Code adds the server only for the folder where you run the command. Run `claude mcp list` to check the server: it shows as connected. Then start a new session.
{% endtab %}

{% tab title="Cursor" %}
Add the server to the `mcp.json` file, which opens from the MCP section of **Cursor Settings**:

```json
{
  "mcpServers": {
    "navixy-analytics": {
      "url": "https://analytics-mcp.<REGION>.navixy.com/",
      "headers": {
        "Authorization": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

Cursor shows the server's errors in the **Output** panel, under **MCP Logs**.
{% endtab %}

{% tab title="VS Code" %}
Add the server to the `.vscode/mcp.json` file in your project. VS Code asks for the key when it starts the server and stores the key securely:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "navixy-api-key",
      "description": "Navixy API key",
      "password": true
    }
  ],
  "servers": {
    "navixy-analytics": {
      "type": "http",
      "url": "https://analytics-mcp.<REGION>.navixy.com/",
      "headers": {
        "Authorization": "Bearer ${input:navixy-api-key}"
      }
    }
  }
}
```
{% endtab %}

{% tab title="ChatGPT (Codex)" %}
Add the server to the `~/.codex/config.toml` file. Codex reads the key from the `NAVIXY_API_KEY` environment variable:

```toml
[mcp_servers.navixy-analytics]
url = "https://analytics-mcp.<REGION>.navixy.com/"
bearer_token_env_var = "NAVIXY_API_KEY"
```
{% endtab %}

{% tab title="Claude Desktop" %}
Claude Desktop connects through `mcp-remote`, a small program that needs [Node.js](https://nodejs.org). Go to **Settings**, select **Developer**, click **Edit Config**, and add the server to the file that opens:

```json
{
  "mcpServers": {
    "navixy-analytics": {
      "command": "npx",
      "args": [
        "mcp-remote",
        "https://analytics-mcp.<REGION>.navixy.com/",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer <YOUR_API_KEY>"
      }
    }
  }
}
```

Quit Claude Desktop completely and open it again.
{% endtab %}
{% endtabs %}

Any other AI client that can send a header to a remote MCP server connects in the same way. It sends the `Authorization` header with the word `Bearer`, a space, and the key.

Don't put the key in a file that you commit to a project repository, such as `.mcp.json` or `.cursor/mcp.json`. Write `Bearer ${NAVIXY_API_KEY}` for Claude Code or `Bearer ${env:NAVIXY_API_KEY}` for Cursor in place of the key. Then set the `NAVIXY_API_KEY` environment variable on the computer where the client runs.
{% endstep %}

{% step %}

### Ask your first question

Start a new conversation. Every Analytics MCP tool needs your time zone, even the tool that lists your workspaces. Tell the AI client your time zone, such as `Europe/Madrid`, in your first message or in the client's instructions. If the client doesn't know your time zone, the client asks you for it.

Then ask this question:

```text
Which Navixy workspaces can you read through navixy-analytics?
```

The AI client lists the workspaces that the key's role covers. If the role covers one workspace, the client says that it works in that workspace. Then ask what you can read there, for example, `Which reports and dashboards can you read in this workspace?`

Reports counts days and periods in your time zone, and Dashboards writes times in it.

{% hint style="warning" %}
If the AI client shows no Analytics MCP tools or opens a sign-in page in your browser, restart the client. If the problem remains, the address or the key is wrong. See [Troubleshooting Analytics MCP](troubleshooting.md).
{% endhint %}
{% endstep %}
{% endstepper %}

{% hint style="success" %}
Your AI client is connected to Analytics MCP. It reads the Reports and Dashboards data that the key's role allows.
{% endhint %}

## Next steps

* [Analytics MCP tools](tools.md): Learn how the client finds your workspaces, which limits apply, and which errors the tools return.
* [Troubleshooting Analytics MCP](troubleshooting.md): Fix an AI client that can't connect or gets no data.
* [Use Navixy documentation with AI](../use-navixy-documentation-with-ai.md): Connect your AI client to the Navixy documentation too, so it can look up how a report works.
