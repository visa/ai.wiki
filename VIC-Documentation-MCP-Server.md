The **Visa Intelligent Commerce Documentation MCP Server** provides AI‑agents with integration guides, examples, and tool definitions to help automate MCP development, including both MCP‑based and direct Visa API integrations.

📍 Endpoint:
https://sandbox.mcp.visa.com/mcp/doc

## Available Tool

🛠️ **get-docs**

Returns structured documentation for Visa Intelligent Commerce and Visa Developer Center integrations, including:
* Authentication patterns (MCP tokens, X‑Pay, MLE)
* Workflow & code examples for MCP and direct API flows
* Tool definitions for VIC MCP server
* Payload schemas for VIC APIs and related services
* Best practices for AI‑driven implementations across MCP and REST APIs


Use this tool to give your agent the full knowledge base required to generate correct integration code.

## 🎥 Demo Video

A short 3‑minute walkthrough showing:

* Connecting an AI agent to the Documentation MCP Server
* Generating an MCP client
* Authenticating and retrieving tools
* Example tool usage (enroll-card)

https://github.com/user-attachments/assets/53445486-8e61-457c-80f1-3e218e6e948f

## 🔧 Using with Gemini CLI Extension

The Documentation MCP Server is also available through the 🧩 Gemini CLI Extension, allowing you to access Visa Intelligent Commerce documentation directly inside the Gemini terminal workflow.

**1. Install the extension**

```bash
gemini extensions install https://github.com/visa/mcp
```

**2. Activate**

Restart the **Gemini CLI** - the extension will auto‑load and expose the documentation tool.

You can then query Visa MCP documentation directly from Gemini using natural language.

## 🧩 How It Fits Into Development

1. Add the Documentation MCP Server (or Gemini extension) to your AI workflow
2. Agent uses get-docs to fetch integration guidance
3. Agent generates MCP client code + authentication + tool calls
4. Developer validates the resulting integration

Fast, consistent, and aligned with Visa’s recommended patterns.