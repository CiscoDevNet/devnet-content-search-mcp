[![Install MCP Server](https://img.shields.io/badge/VS%20Code-Install%20DevNet%20Content%20Search-blue?style=for-the-badge&logo=visualstudiocode)](https://vscode.dev/redirect/mcp/install?name=devnet-content-search&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fdevnet.cisco.com%2Fv1%2Ffoundation-search-mcp%2Fmcp%22%7D) [![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=devnet-content-search&config=eyJ1cmwiOiJodHRwczovL2Rldm5ldC5jaXNjby5jb20vdjEvZm91bmRhdGlvbi1zZWFyY2gtbWNwL21jcCJ9)

# DevNet Content Search MCP Server

MCP server enabling IDE agents to semantically search Cisco product API documentation hosted on DevNet.

The DevNet Content Search MCP server provides seamless access to Cisco's extensive API documentation and development resources through the Model Context Protocol (MCP). This server enables AI assistants and development tools like VS Code Copilot, Cursor, and other MCP-compatible IDEs to search, retrieve, and understand Cisco DevNet content for enhanced code generation and network automation tasks.

## Overview

This MCP server acts as a bridge between AI-powered development environments and Cisco's comprehensive API documentation ecosystem, providing intelligent search capabilities across multiple Cisco platforms and technologies.

![featured-blog-mcp](./images/devnet-content-mcp-overview.jpg)

## Key Features

- **Comprehensive Documentation Search**: Search Cisco Meraki, Catalyst Center, ThousandEyes, Catalyst SD-WAN, CML, Security Cloud Control, Cloud Security, Intersight, Crosswork AI, and Cyber Vision documentation
- **Precise Operation Lookup**: Retrieve specific API endpoints using operation IDs for exact matches across supported products
- **Rich Documentation Context**: Get complete OpenAPI specifications, code examples, and implementation guides
- **AI-Optimized Responses**: Structured data format designed for seamless AI assistant integration
- **Real-time Access**: Direct connection to latest DevNet documentation and API specifications
- **Experimental**: Example agents and prompts for complex scenarios — see [Experimental reference: Example agents and prompts](EXPERIMENTAL_AGENTS_REFERENCE.md)
- **Expanding Platform Support**: Search tools cover the Cisco products listed above, with additional Cisco platforms coming soon

> **Need a specific product API?** [Create an issue](https://github.com/CiscoDevNet/devnet-content-search-mcp/issues) to help us prioritize which APIs to add next!

## Installation and Setup

### VS Code with Copilot

**One-Click Installation:**   
[![Install MCP Server](https://img.shields.io/badge/VS%20Code-Install%20DevNet%20Content%20Search-blue?style=for-the-badge&logo=visualstudiocode)](https://vscode.dev/redirect/mcp/install?name=devnet-content-search&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fdevnet.cisco.com%2Fv1%2Ffoundation-search-mcp%2Fmcp%22%7D)

<details>
<summary>Manual Configuration</summary>

1. Open VS Code Command Palette: `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux)
2. Type and select: `MCP: Add Server`
3. Choose Server Type: `HTTP`
4. Enter Server URL: `https://devnet.cisco.com/v1/foundation-search-mcp/mcp`
5. Set Server ID: `devnet-content-search`
6. Restart VS Code to activate the server

</details>

**Getting Started:**
After installation, test the connection by asking Copilot:
```
Find Meraki L3 firewall API endpoints for configuring traffic rules
```

![DevNet Content Search Example](./images/devnet-content-search-example.gif)

### Cursor IDE

**One-Click Installation:**  
[![Install MCP Server](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en-US/install-mcp?name=devnet-content-search&config=eyJ1cmwiOiJodHRwczovL2Rldm5ldC5jaXNjby5jb20vdjEvZm91bmRhdGlvbi1zZWFyY2gtbWNwL21jcCJ9)

<details>
<summary>Manual Configuration</summary>

1. Open Cursor Settings: `Cmd+Shift+P` (Mac) or `Ctrl+Shift+P` (Windows/Linux)
2. Navigate to MCP Tools: In the settings menu, find and select `Tools & MCP`
3. Click `Add Custom MCP` and configure:
   ```json
   {
     "mcpServers": {
       "devnet-content-search": {
         "url": "https://devnet.cisco.com/v1/foundation-search-mcp/mcp"
       }
     }
   }
   ```

</details>

### Claude Desktop

<details>
<summary>Manual Configuration</summary>

1. Open your Claude Desktop configuration file:
   - **Mac**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
2. Add the following entry to the `mcpServers` section:
   ```json
   {
     "mcpServers": {
       "devnet-content-search": {
         "command": "npx",
         "args": [
           "mcp-remote@latest",
           "https://devnet.cisco.com/v1/foundation-search-mcp/mcp"
         ]
       }
     }
   }
   ```
3. Save the file and restart Claude Desktop
4. The DevNet Content Search tool will now be available in your Claude conversations

</details>

### Claude Code

<details>
<summary>Manual Configuration</summary>

1. Add the MCP server to your Claude Code configuration by running:
   ```bash
   claude mcp add devnet-content-search --transport http https://devnet.cisco.com/v1/foundation-search-mcp/mcp
   ```
2. Verify the server was added successfully:
   ```bash
   claude mcp list
   ```
3. The DevNet Content Search tools will now be available in your Claude Code sessions

</details>

### LibreChat

<details>
<summary>Manual Configuration</summary>

1. Open your LibreChat configuration file `librechat.yaml` in the root of your LibreChat installation
2. Add the following under the `mcpServers` section:
   ```yaml
   mcpServers:
     devnet-content-search:
       type: http
       url: https://devnet.cisco.com/v1/foundation-search-mcp/mcp
   ```
3. Save the file and restart your LibreChat instance
4. The DevNet Content Search tools will be available to agents and assistants configured in LibreChat

</details>

### JetBrains IDEs

<details>
<summary>Manual Configuration</summary>

1. Open **Settings** (`Cmd+,` on Mac or `Ctrl+Alt+S` on Windows/Linux)
2. Navigate to **Tools** → **AI Assistant** → **Model Context Protocol (MCP)**
3. Click the **+** button to add a new server and configure:
   ```json
   {
     "mcpServers": {
       "devnet-content-search": {
         "command": "npx",
         "args": [
           "mcp-remote@latest",
           "https://devnet.cisco.com/v1/foundation-search-mcp/mcp"
         ]
       }
     }
   }
   ```
4. Click **Apply** → **OK** and restart your IDE
5. The DevNet Content Search tools will now be available in the AI Assistant chat panel

</details>

### Other MCP-Compatible Clients

This server follows the standard MCP protocol and works with any compatible client. For implementation details, refer to the MCP specification.

**Generic MCP Configuration:**
Note: Some AI agents require choosing a transport type. If prompted, select `http` (or `stream` as your client names it) for this server URL.
Add this configuration to your MCP client's `config.json`:
```json
{
  "mcpServers": {
    "devnet-content-search": {
      "url": "https://devnet.cisco.com/v1/foundation-search-mcp/mcp"
    }
  }
}
```

## Example Queries

### Quick Start - Copy & Try These

**Copy → Paste → See Results:**

```
Show me the latest API docs for Meraki L3 firewall settings
```
```
Find Meraki OAuth 2.0 API authentication documentation with setup flow
```
```
Find network device inventory management APIs for Catalyst Center
```
```
Show me details for createNetworkMerakiAuthUser operation
```

### Real-World Developer Scenarios

**🔒 "I need to secure my network"**
```
Show me L3 firewall rules configuration for Meraki
```
```
Find wireless SSID firewall policies for Meraki
```
```
How do I configure network security group rules in Meraki?
```

**👤 "I'm building an authentication system"**  
```
Find OAuth authentication setup for Meraki APIs
```
```
Show me RADIUS server configuration API documentation for Meraki
```
```
How do I configure splash page captive portal using Meraki API?
```

**⚙️ "I want to automate network management"**
```
Show me VLAN management REST API documentation for Meraki
```
```
Find wireless access point configuration APIs for Meraki
```
```
How do I configure switch ports using Meraki API?
```

**📊 "I need monitoring and troubleshooting"**
```
Show me network device health monitoring APIs for Meraki
```
```
Find traffic analytics API endpoints in Meraki documentation
```
```
How do I set up webhook event notifications for Meraki?
```
```
Find assurance and troubleshooting APIs in Catalyst Center documentation
```

**🎯 "I know exactly what I want"**
```
Find details for createNetworkMerakiAuthUser operation
```
```
Show me updateNetworkApplianceFirewallL3FirewallRules API specification
```

### 🏢 Catalyst Center Specific Examples

**Enterprise Network Management:**
```
Show me network device inventory management APIs for Catalyst Center
```
```
Find device discovery and onboarding APIs for Catalyst Center
```
```
How do I manage network device configurations in Catalyst Center?
```

**Policy and Compliance:**
```
Find policy automation workflows for Catalyst Center
```
```
Show me compliance reporting APIs for Catalyst Center
```
```
How do I configure network segmentation policies in Catalyst Center?
```

**Monitoring and Assurance:**
```
Find assurance and troubleshooting APIs in Catalyst Center documentation
```
```
Show me network performance monitoring APIs for Catalyst Center
```
```
How do I get network health analytics from Catalyst Center?
```

**Site and Topology Management:**
```
Show me site hierarchy management APIs for Catalyst Center
```
```
Find network topology discovery APIs for Catalyst Center
```
```
How do I manage campus and branch locations in Catalyst Center?
```

### ThousandEyes Specific Examples

**API Test Setup:**
```
How do I create an API test using the ThousandEyes v7 API?
```

**Test Results and Visualization:**
```
Find APIs for retrieving network and path visualization test results in ThousandEyes
```

**Agent Assignment:**
```
How do I assign tests to an agent in ThousandEyes?
```

### Intersight Specific Examples

**Authentication:**
```
How do I authenticate to the Intersight API using API keys and HTTP signatures?
```

**Physical Server Inventory:**
```
Show me the API resource for physical server summaries.
```

**Server Profiles:**
```
How do I list server profiles?
```

### Security Cloud Control Specific Examples

**Authentication:**
```
How do I generate an API token and authenticate to Security Cloud Control?
```

**Firewall Subscriptions:**
```
How do I create a firewall subscription for an organization?
```

**Network and Service Objects:**
```
Find the endpoint that lists network and service objects.
```

### Secure Access Specific Examples

**Authorization:**
```
Show me the endpoint for creating an authorization token.
```

**Access Rules:**
```
How do I create and manage access rules?
```

**Threat Reporting:**
```
Show me the endpoint that reports top threats.
```

### CML Specific Examples

**Topology Import:**
```
Show me how importing a topology YAML file creates a new lab in Cisco Modeling Labs.
```

**Custom Node Definitions and Images:**
```
Show me how to add custom node definitions and images in CML
```

### Crosswork AI Specific Examples

**Agent Tasks:**
```
Find the API for creating an agent task.
```

**LLM Providers and Models:**
```
How do I create or update an LLM provider and list the models available from it in Crosswork AI?
```

**Data Retrieval Adapters:**
```
Show me the Data Retrieval Adapters (DRA) guide for configuring retrieval through MCP tools.
```

### Cyber Vision Specific Examples

**Authentication:**
```
How do I authenticate requests to the Cyber Vision Classic API?
```

**OT Device Inventory:**
```
How can I retrieve the inventory of discovered OT devices?
```

**Network Activities and Flows:**
```
Show me how to query network activities and flows with the Cyber Vision API
```

### Catalyst SD-WAN Manager Specific Examples

**Authentication:**
```
How do I authenticate to SD-WAN Manager using a session cookie and XSRF token?
```

**Device Inventory:**
```
Show me the Device Inventory guide for listing and monitoring managed devices in Catalyst SD-WAN Manager.
```

**Configuration Deployment:**
```
Find the API for deploying a configuration group to devices.
```


### Pro Tips for Better Results

**✅ Be Specific**: "L3 firewall rules" → Better than "firewall"  
**✅ Include Platform**: "Meraki wireless access point API" → Better than "access point setup"  
**✅ Use Tech Terms**: "VLAN management REST endpoints" → Better than "network segments"

### Alternative: Direct Tool Syntax

For users who prefer direct tool invocation:

```
#Meraki-API-Doc-Search L3 firewall rules configuration
```

## Available Tools

The server exposes product-specific search tools and, where an API catalog supports it, operation ID lookup tools.

| Product | Search tool | Operation ID lookup |
|---------|-------------|---------------------|
| Cisco Meraki Dashboard | `Meraki-API-Doc-Search` | `Meraki-API-OperationId-Search` |
| Cisco Catalyst Center | `CatalystCenter-API-Doc-Search` | `CatalystCenter-API-OperationId-Search` |
| Cisco ThousandEyes | `ThousandEyes-API-Doc-Search` | `ThousandEyes-API-OperationId-Search` |
| Cisco Catalyst SD-WAN Manager (vManage) | `Catalyst-SD-WAN-Doc-Search` | `Catalyst-SD-WAN-API-OperationId-Search` |
| Cisco Modeling Labs (CML) | `CML-Doc-Search` | — |
| Cisco Security Cloud Control | `Security-Cloud-Control-Doc-Search` | `Security-Cloud-Control-API-OperationId-Search` |
| Cisco Cloud Security | `Cloud-Security-Doc-Search` | `Cloud-Security-API-OperationId-Search` |
| Cisco Intersight | `Cisco-Intersight-Doc-Search` | `Cisco-Intersight-OperationId-Search` |
| Cisco Crosswork AI | `Cisco-Crosswork-AI-Doc-Search` | `Cisco-Crosswork-AI-OperationId-Search` |
| Cisco Cyber Vision | `Cisco-Cyber-Vision-Doc-Search` | `Cisco-Cyber-Vision-OperationId-Search` |

<details>
<summary>Tool Details and Parameters</summary>

Product search tools find API specifications, guides, tutorials, and other documentation for the selected Cisco product. Use the product-specific search tool from the table above.

**Parameters:**
- `keyword` (required): Search terms describing the product documentation, API, operation, resource, or task. Must be 1–256 characters.
- `top_k` (optional): Number of results to return (default: 3, range: 1–10).
- `return_api_only` (optional): Set to `true` to return API-specific documentation only; set to `false` to include relevant guides and tutorials (default: `true`).

Operation ID lookup tools retrieve a specific API operation from a supported API catalog. Use the product-specific lookup tool from the table above.

**Parameters:**
- `operation_id` (required): Exact OpenAPI `operationId` for the API operation (1–256 characters).

</details>

<details>
<summary>Response Format and Example</summary>

The MCP response includes a human-readable `content` block and may include `structuredContent`. The structured content contains a `result` array. Each record requires `name` and `description`; the remaining fields depend on the document or API returned.

**Core Information:**
- `name`: Document or API operation title
- `description`: Summary of the document or operation
- `content`: Full document text when available

**Metadata:**
- `products`: Associated Cisco products
- `tags`: Searchable keywords or labels
- `categories`: Document classification

**API-Specific Fields:**
- `api_path`: API endpoint path
- `api_method`: HTTP method
- `api_operation_id`: OpenAPI operation identifier
- `api_description`, `api_summary`, `api_tags`: API description, summary, and tags
- `api_doc_hierarchy`: Location of the item in the documentation hierarchy
- `openapi_specification`: OpenAPI specification for the operation, when available
- `documentation_url`: Link to the relevant documentation

**Sample Response:**
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "content": [
      {
        "type": "text", 
        "text": "Found 2 results for Meraki authentication APIs:\n\n1. Create Network Meraki Auth User\n2. OAuth 2.0 Authentication Overview"
      }
    ],
    "structuredContent": {
      "result": [
        {
          "name": "Create Network Meraki Auth User",
          "description": "Authorize a user configured with Meraki Authentication for a network",
          "products": ["Meraki"],
          "tags": ["networks", "configure", "merakiAuthUsers"],
          "categories": ["Networking"],
          "api_path": "/networks/{networkId}/merakiAuthUsers",
          "api_method": "post", 
          "api_operation_id": "createNetworkMerakiAuthUser",
          "openapi_specification": "{\"description\": \"Authorize a user...\", \"operationId\": \"createNetworkMerakiAuthUser\", \"parameters\": [...], \"requestBody\": {...}, \"responses\": {...}}",
          "documentation_url": "https://developer.cisco.com/meraki/api-v1/create-network-meraki-auth-user"
        }
      ]
    },
    "isError": false
  }
}
```

</details>

## Experimental reference: Example agents and prompts

> This feature uses artificial intelligence to enhance its capabilities. Please note that AI-generated results may sometimes be inaccurate or incomplete.

For example agent and prompt definitions that use this MCP server for more complex scenarios, see [Experimental reference: Example agents and prompts](EXPERIMENTAL_AGENTS_REFERENCE.md).

## Troubleshooting and Support

<details>
<summary><strong>Open troubleshooting guide</strong></summary>

### When Your AI Assistant Isn't Finding DevNet Content

If your assistant responds with generic networking advice instead of specific Cisco API documentation, try these approaches:

#### 🎯 Making Your Requests More Specific

**Instead of:** "How do I configure a firewall?"  
**Try:** "Show me the Meraki L3 firewall API endpoints for configuring traffic rules"

**Instead of:** "I need network monitoring tools"  
**Try:** "Find Catalyst Center APIs for collecting device performance metrics"

#### 🔍 Framing Your Questions for DevNet Search

**Technology-Specific + Action-Oriented:**
- "Find Meraki L3 firewall API endpoints for configuring traffic rules"
- "Show me Catalyst Center APIs for network device inventory management"
- "I need the OpenAPI specification for Meraki wireless SSID configuration"

**Current Documentation Requests:**
- "What are the current Catalyst Center APIs for compliance reporting?"
- "Find the latest Meraki Dashboard APIs for switch port management" 
- "Get current DevNet documentation for OAuth 2.0 authentication"

**Problem-Solution Approach:**
- "I'm building network automation - find relevant Catalyst Center APIs"
- "My monitoring dashboard needs Meraki device status data - what APIs exist?"
- "Help me integrate Catalyst Center with my ITSM system"

#### ⚙️ IDE Assistant Configuration Tips

Some development environments allow you to customize AI assistant behavior. Configure your IDE with specific instructions to ensure reliable tool usage:

**VS Code/Cursor Custom Instructions:**
```
For Cisco networking questions, always search official DevNet documentation first.
Use the available MCP tools for current API specifications rather than 
providing general networking advice. Focus on specific Cisco platforms:
Meraki Dashboard, Catalyst Center, and DevNet resources.
```

**Avoid Generic Terms That May Not Trigger Tools:**
- ❌ "networking tools" → ✅ "Meraki network management APIs"
- ❌ "device configuration" → ✅ "Catalyst Center device provisioning endpoints"  
- ❌ "monitoring solutions" → ✅ "DevNet network analytics API specifications"

### Common Issues and Solutions

| Issue | Description | Solution |
|-------|-------------|----------|
| **Input Validation Errors** | `Error: 'keyword' is a required property` | Ensure all required parameters are provided according to the tool's schema |
| **Rate Limiting** | `Error: Rate limit exceeded. Please wait before sending another request` | Wait before retrying your request. Consider spacing out queries over time |
| **Service Unavailability** | `Error: Search Service is Unavailable` | The backend search engine is experiencing issues. Please contact the DevNet team |
| **No Results Found** | Empty or minimal search results | • Try broader search terms<br>• Check spelling and technical terminology<br>• Use alternative keywords or synonyms |
| **MCP Server Connection** | Server not responding or unavailable | • Verify MCP server configuration<br>• Check network connectivity<br>• Restart IDE or MCP client |
| **Authentication Issues** | API access denied or forbidden | • Verify API credentials<br>• Check organization access permissions<br>• Contact DevNet support for access issues |

### Getting Help

If you encounter issues or need assistance:
1. Check that your MCP client is properly configured
2. Verify your search queries follow the expected format
3. Contact the DevNet team for service-related issues

</details>

## License

This project is licensed under the [Apache License 2.0](./LICENSE).
