---
sidebar_position: 30
title: Connect an LLM client
---

Connect an LLM client
=====================

Any client compatible with the Model Context Protocol can use the [MCP server](./mcp-server.md) of your instance.

Prerequisites:

- the AI features are [activated](./overview.md#activation);
- the client can reach your instance: a client hosted by its provider cannot use an instance running on your computer.

The URL to give to the client is `YOUR_URL/api/mcp`.

Authentication
--------------

Two authentication modes are available to connect a client to the MCP endpoint:

- **OAuth2 (recommended)** — the LLM client authenticates as a Simplicité user through a standard OAuth2 authorization flow.
  There is no token to generate, copy, or renew manually, and the client can be revoked at any time from the back-office.
- **Bearer token** — a Simplicité API user token is passed directly (via the `Authorization` header, or through the STDIO bridge
  for clients that don't support HTTP transport, as described in the sections below). Quicker to set up for a one-off test,
  but the token has to be generated and rotated by hand.

Prefer OAuth2 whenever the client supports it.

### Registering an OAuth2 client (external application)

As dynamic client registration is not supported yet, each OAuth2 client must be pre-registered in the instance as a dedicated external application:

1. Go to _Users and rights > External applications_ and create a new record.
2. Fill in:
   - **Name**: a name identifying the client (e.g. `MISTRAL_OAUTH`, `VSCODE_OAUTH`)
   - **Redirect URI**: the callback URL provided by the client
   - **Scopes**: check at least `OpenID`
3. Save. The **Client ID** and **Client secret** are generated, the secret is only ever shown once — copy it and store it securely.
   You can however regenerate it if needed.

![OAuth2 external application configuration](./img/external_app.png)

The generated **Client ID**/**Client secret** pair can then be used to configure OAuth2 in the LLM client.

Configuration of the clients
----------------------------

### Visual Studio Code Copilot

![MCP Config Visual Studio Code](./img/mcp_vsc_config.gif)

`Extensions --> MCP Servers --> Show Configuration (JSON)`

Enter `YOUR_URL/api/mcp` (e.g. `https://your_instance.simplicite.io/api/mcp`)

VSC should then open `something_something/AppData/Roaming/Code/User/mcp.json`

The JSON needs to be updated to handle authorization.

If using a Bearer token instead of OAuth2 (see [Authentication](#authentication)), HTTP transport needs to be bridged to STDIO using `@nimbletools/mcp-http-bridge`.

```json
{
 "servers": {
     "SimpliciteServer": {
    			"description": "Access to a Simplicité instance with user rights",
    			"command": "npx",
				"args": [
				"-y",
				"@nimbletools/mcp-http-bridge",
				"--endpoint",
				"YOUR_ENDPOINT/api/mcp",
				"--token",
				"YOUR_TOKEN"
				]
  		}
 },
	"inputs": []
}
```

### Cursor

![MCP Config in Cursor](./img/mcp_cursor_config.gif)

### Claude Desktop/Claude Code

#### With OAuth

![Option -> Connectors -> Add](./img/claude_oauth.png)

#### With Bearer Token

`Claude Desktop --> Settings --> Developer --> Edit Config --> claude_desktop_config.json`

```json
{
  "mcpServers": {
    "simplicite": {
      "description": "Access to a Simplicité instance with user rights",
        "command": "npx",
        "args": [
          "-y",
          "@nimbletools/mcp-http-bridge",
          "--endpoint",
          "YOUR_ENDPOINT/api/mcp",
          "--token",
          "YOUR_TOKEN"
          ]
      }
  }
}
```

:::tip[]

When using Claude, be careful to allow the tools initialization instead of the tools discovery:
this gives the LLM a better context.

:::

### Gemini CLI

Gemini CLI supports HTTP transport natively. The server can be added using the following command:

```bash
gemini mcp add "Simplicité Java MCP Server" http://YOUR_URL/api/mcp --transport http --header "Authorization: Bearer YOUR_TOKEN"
```

Or by manually editing `.gemini/settings.json`:

```json
{
  "mcpServers": {
    "Simplicité Java MCP Server": {
      "url": "http://YOUR_URL/api/mcp",
      "type": "http",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

:::warning

A Pro plan is required to add a custom remote connector.

:::

### Mistral Vibe

:::warning

Only a remote instance can be added to Mistral.

:::

:::warning

Organization admin rights are required to add a custom connector.

:::

:::warning

The connector is shared through the organization with the given configuration. If EVERYONE in the Organization should not have access to the tools in
the given instance with the given rights, **DO NOT ADD IT**.

:::

`Intelligence --> Connector --> Add Connector`

![Mistral configuration](./img/mistral_connectors.png)

Testing
-------

Testing the tools relies on [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector).

In a terminal:
`npx @modelcontextprotocol/inspector`

Select `Streamable HTTP` as Transport Type

Select `YOUR_URL/api/mcp` as URL

In `Authentication`, select `Custom headers` and enter:

```json
{
  "Authorization": "Bearer YOUR_USER_TOKEN"
}
```
