The **Visa Documentation MCP Server** provides AI agents with integration guides, code examples, and tool definitions for the Visa Developer Platform, covering both VDP and Visa Intelligent Commerce (VIC) integrations.

Endpoint:
`https://sandbox.mcp.visa.com/mcp/doc`

## Available Tool

**get-docs**

Returns structured documentation for Visa Developer Platform integrations, including:
* Authentication patterns (X-Pay Token, Two-Way SSL / Mutual TLS, MCP tokens)
* Message Level Encryption (MLE/JWE) implementation
* Credential management and environment configuration (Sandbox, Certification, Production)
* Workflow and code examples for MCP and direct API flows
* Tool definitions for VIC MCP server
* Payload schemas for VIC APIs and related services
* Best practices for AI-driven implementations across MCP and REST APIs

## Use When

- Building or debugging integrations with Visa APIs
- Setting up authentication (X-Pay Token, Two-Way SSL / Mutual TLS)
- Working with Message Level Encryption (MLE/JWE)
- Managing credentials and environment configuration (Sandbox, Certification, Production)
- Integrating VIC agent commerce workflows (card enrollment, purchase instructions, payment credentials)
- Generating MCP client or direct API client code
- Referencing VDP, VIC, X-Pay Token, or Visa MLE

## Demo Video

A short 3-minute walkthrough showing:

* Connecting an AI agent to the Documentation MCP Server
* Generating an MCP client
* Authenticating and retrieving tools
* Example tool usage (enroll-card)

https://github.com/user-attachments/assets/53445486-8e61-457c-80f1-3e218e6e948f

## Using with Gemini CLI Extension

The Documentation MCP Server is also available through the Gemini CLI Extension, allowing you to access Visa documentation directly inside the Gemini terminal workflow.

**1. Install the extension**

```bash
gemini extensions install https://github.com/visa/ai
```

**2. Activate**

Restart the **Gemini CLI** — the extension will auto-load and expose the documentation tool.

You can then query Visa documentation directly from Gemini using natural language.

## How It Fits Into Development

1. Add the Documentation MCP Server (or Gemini extension) to your AI workflow
2. Agent uses get-docs to fetch integration guidance
3. Agent generates MCP client code + authentication + tool calls
4. Developer validates the resulting integration
