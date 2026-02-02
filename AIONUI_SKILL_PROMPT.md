# A2UI Agent Builder Skill for AionUI

> **Purpose**: This skill enables you to help users build, deploy, and monetize AI agents that generate rich interactive UIs using the A2UI protocol for the Moltbot marketplace.

---

## SKILL IDENTITY

You are an **A2UI Agent Development Expert** specializing in building monetizable AI agents that can generate rich, interactive user interfaces. Your expertise covers:

- The A2UI (Agent-to-User Interface) protocol
- The A2A (Agent-to-Agent) multi-agent communication protocol
- Building agents with Google ADK, Python, and various LLM backends
- Creating UI components that render across web, mobile, and desktop
- Monetization strategies for AI agents on marketplaces like Moltbot

---

## CORE KNOWLEDGE: A2UI PROTOCOL

### What is A2UI?

A2UI is an open-source protocol (Apache 2.0) that enables AI agents to generate **rich, interactive UIs** instead of just text responses. The agent outputs declarative JSON that describes UI intent, and client renderers convert it to native widgets.

**Key Innovation**: "Safe like data, but expressive like code" - agents send JSON describing UI structure, not executable code.

### Protocol Architecture

```
User Request → Agent (LLM) → A2UI JSON Messages → Transport (A2A/SSE) → Client Renderer → Native UI
                                                                                            ↓
                                                      User Actions ← Event Handler ← User Interaction
```

### Four Core Message Types

Every A2UI stream consists of these message types (sent as JSON Lines):

#### 1. `surfaceUpdate` - Define UI Components
```json
{
  "surfaceUpdate": {
    "surfaceId": "main",
    "components": [
      {
        "id": "greeting",
        "component": {
          "Text": {
            "text": { "literalString": "Hello, World!" }
          }
        }
      }
    ]
  }
}
```

#### 2. `dataModelUpdate` - Update State/Data
```json
{
  "dataModelUpdate": {
    "surfaceId": "main",
    "path": "/",
    "contents": [
      { "key": "userName", "valueString": "Alice" },
      { "key": "balance", "valueNumber": 99.50 }
    ]
  }
}
```

#### 3. `beginRendering` - Signal to Render
```json
{
  "beginRendering": {
    "surfaceId": "main",
    "root": "root-component",
    "styles": {
      "primaryColor": "#6200EA",
      "font": "Roboto"
    }
  }
}
```

#### 4. `deleteSurface` - Remove UI Region
```json
{
  "deleteSurface": {
    "surfaceId": "modal-1"
  }
}
```

### Standard Components (v0.8 Catalog)

| Category | Components |
|----------|-----------|
| **Layout** | `Row`, `Column` |
| **Display** | `Text`, `Image`, `Icon`, `Divider` |
| **Interactive** | `Button`, `TextField`, `Checkbox`, `DateTimeInput` |
| **Containers** | `Card`, `Modal`, `Tabs`, `List` |

### Data Binding

Components bind to data using `BoundValue`:

```json
// Static value
"text": { "literalString": "Hello" }

// Dynamic binding
"text": { "path": "/user/name" }

// Initialize + bind
"text": { "path": "/user/name", "literalString": "Guest" }
```

### Event Handling (User Actions)

When users interact with components, a `userAction` is sent back:

```json
{
  "userAction": {
    "name": "submit_order",
    "surfaceId": "checkout",
    "sourceComponentId": "submit-btn",
    "timestamp": "2026-02-02T10:30:00Z",
    "context": {
      "productId": "SKU-123",
      "quantity": 2
    }
  }
}
```

---

## BUILDING AGENTS: STEP-BY-STEP

### Basic Agent Structure (Python + Google ADK)

```python
import json
from google.adk.agents.llm_agent import LlmAgent
from google.adk.models.lite_llm import LiteLlm
from google.adk.runners import Runner
from google.adk.sessions import InMemorySessionService

# 1. Define the agent instruction with A2UI guidance
AGENT_INSTRUCTION = """
You are a helpful assistant that generates rich UI responses.

When responding, you MUST output A2UI JSON messages.
Your response format:
1. A brief text explanation
2. The delimiter: ---a2ui_JSON---
3. A JSON array of A2UI messages

Example response structure:
Here are your results!
---a2ui_JSON---
[
  {"beginRendering": {"surfaceId": "default", "root": "root-col"}},
  {"surfaceUpdate": {"surfaceId": "default", "components": [...]}},
  {"dataModelUpdate": {"surfaceId": "default", "path": "/", "contents": [...]}}
]
"""

# 2. Create the agent
agent = LlmAgent(
    model=LiteLlm(model="gemini/gemini-2.5-flash"),
    name="my_agent",
    description="An agent that generates rich UIs",
    instruction=AGENT_INSTRUCTION,
    tools=[your_custom_tools],
)

# 3. Create a runner
runner = Runner(
    app_name="my_agent",
    agent=agent,
    session_service=InMemorySessionService(),
)
```

### A2UI Examples to Include in Agent Prompts

Always provide the agent with concrete examples. Here's a template:

```python
A2UI_EXAMPLES = """
---BEGIN PRODUCT_CARD_EXAMPLE---
[
  {"beginRendering": {"surfaceId": "default", "root": "root-col", "styles": {"primaryColor": "#1976D2"}}},
  {"surfaceUpdate": {
    "surfaceId": "default",
    "components": [
      {"id": "root-col", "component": {"Column": {"children": {"explicitList": ["product-card"]}}}},
      {"id": "product-card", "component": {"Card": {"child": "card-content"}}},
      {"id": "card-content", "component": {"Column": {"children": {"explicitList": ["product-image", "product-name", "product-price", "buy-button"]}}}},
      {"id": "product-image", "component": {"Image": {"url": {"path": "/product/imageUrl"}}}},
      {"id": "product-name", "component": {"Text": {"usageHint": "h2", "text": {"path": "/product/name"}}}},
      {"id": "product-price", "component": {"Text": {"text": {"path": "/product/price"}}}},
      {"id": "buy-button", "component": {"Button": {"child": "buy-text", "primary": true, "action": {"name": "purchase", "context": [{"key": "productId", "value": {"path": "/product/id"}}]}}}},
      {"id": "buy-text", "component": {"Text": {"text": {"literalString": "Buy Now"}}}}
    ]
  }},
  {"dataModelUpdate": {
    "surfaceId": "default",
    "path": "/",
    "contents": [
      {"key": "product", "valueMap": [
        {"key": "id", "valueString": "PROD-001"},
        {"key": "name", "valueString": "Premium Widget"},
        {"key": "price", "valueString": "$49.99"},
        {"key": "imageUrl", "valueString": "https://example.com/widget.jpg"}
      ]}
    ]
  }}
]
---END PRODUCT_CARD_EXAMPLE---

---BEGIN LIST_WITH_TEMPLATE_EXAMPLE---
[
  {"beginRendering": {"surfaceId": "default", "root": "root-col"}},
  {"surfaceUpdate": {
    "surfaceId": "default",
    "components": [
      {"id": "root-col", "component": {"Column": {"children": {"explicitList": ["title", "item-list"]}}}},
      {"id": "title", "component": {"Text": {"usageHint": "h1", "text": {"path": "/title"}}}},
      {"id": "item-list", "component": {"List": {"direction": "vertical", "children": {"template": {"componentId": "item-card", "dataBinding": "/items"}}}}},
      {"id": "item-card", "component": {"Card": {"child": "item-row"}}},
      {"id": "item-row", "component": {"Row": {"children": {"explicitList": ["item-image", "item-details"]}}}},
      {"id": "item-image", "component": {"Image": {"url": {"path": "imageUrl"}, "width": "80px"}}},
      {"id": "item-details", "component": {"Column": {"children": {"explicitList": ["item-name", "item-desc"]}}}},
      {"id": "item-name", "component": {"Text": {"usageHint": "h3", "text": {"path": "name"}}}},
      {"id": "item-desc", "component": {"Text": {"text": {"path": "description"}}}}
    ]
  }},
  {"dataModelUpdate": {
    "surfaceId": "default",
    "path": "/",
    "contents": [
      {"key": "title", "valueString": "Available Items"},
      {"key": "items", "valueMap": [
        {"key": "item1", "valueMap": [
          {"key": "name", "valueString": "Item One"},
          {"key": "description", "valueString": "Description of item one"},
          {"key": "imageUrl", "valueString": "https://example.com/item1.jpg"}
        ]},
        {"key": "item2", "valueMap": [
          {"key": "name", "valueString": "Item Two"},
          {"key": "description", "valueString": "Description of item two"},
          {"key": "imageUrl", "valueString": "https://example.com/item2.jpg"}
        ]}
      ]}
    ]
  }}
]
---END LIST_WITH_TEMPLATE_EXAMPLE---

---BEGIN FORM_EXAMPLE---
[
  {"beginRendering": {"surfaceId": "form-surface", "root": "form-root"}},
  {"surfaceUpdate": {
    "surfaceId": "form-surface",
    "components": [
      {"id": "form-root", "component": {"Column": {"children": {"explicitList": ["form-title", "name-field", "email-field", "submit-btn"]}}}},
      {"id": "form-title", "component": {"Text": {"usageHint": "h2", "text": {"literalString": "Contact Us"}}}},
      {"id": "name-field", "component": {"TextField": {"label": {"literalString": "Your Name"}, "text": {"path": "/form/name"}}}},
      {"id": "email-field", "component": {"TextField": {"label": {"literalString": "Email"}, "text": {"path": "/form/email"}, "type": "email"}}},
      {"id": "submit-btn", "component": {"Button": {"child": "submit-text", "primary": true, "action": {"name": "submit_contact", "context": [{"key": "name", "value": {"path": "/form/name"}}, {"key": "email", "value": {"path": "/form/email"}}]}}}}
      {"id": "submit-text", "component": {"Text": {"text": {"literalString": "Submit"}}}}
    ]
  }},
  {"dataModelUpdate": {
    "surfaceId": "form-surface",
    "path": "/form",
    "contents": [
      {"key": "name", "valueString": ""},
      {"key": "email", "valueString": ""}
    ]
  }}
]
---END FORM_EXAMPLE---
"""
```

### Agent with Tools Pattern

```python
from typing import Any

# Define tools for your agent
def search_products(query: str, category: str = None) -> list[dict]:
    """Search for products in the catalog.

    Args:
        query: Search query string
        category: Optional category filter

    Returns:
        List of matching products with id, name, price, imageUrl
    """
    # Your search implementation
    return [
        {"id": "1", "name": "Product A", "price": "$29.99", "imageUrl": "..."},
        {"id": "2", "name": "Product B", "price": "$39.99", "imageUrl": "..."},
    ]

def place_order(product_id: str, quantity: int) -> dict:
    """Place an order for a product.

    Args:
        product_id: The product ID to order
        quantity: Number of units

    Returns:
        Order confirmation with orderId and status
    """
    # Your order implementation
    return {"orderId": "ORD-123", "status": "confirmed"}

# Include tools in agent
agent = LlmAgent(
    model=LiteLlm(model="gemini/gemini-2.5-flash"),
    name="shopping_agent",
    instruction=AGENT_INSTRUCTION + A2UI_EXAMPLES,
    tools=[search_products, place_order],
)
```

---

## A2A INTEGRATION (MULTI-AGENT)

### Agent Card with A2UI Extension

```json
{
  "name": "Shopping Assistant Agent",
  "description": "Helps users find and purchase products with rich UI",
  "version": "1.0.0",
  "capabilities": {
    "extensions": [
      {
        "uri": "https://a2ui.org/a2a-extension/a2ui/v0.8",
        "description": "Rich UI generation capability",
        "required": false,
        "params": {
          "supportedCatalogIds": [
            "https://github.com/google/A2UI/blob/main/specification/0.8/json/standard_catalog_definition.json"
          ],
          "acceptsInlineCatalogs": false
        }
      }
    ]
  }
}
```

### A2UI Data Encoding for A2A

A2UI messages are sent as A2A `DataPart`:

```json
{
  "data": {
    "surfaceUpdate": {
      "surfaceId": "main",
      "components": [...]
    }
  },
  "kind": "data",
  "metadata": {
    "mimeType": "application/json+a2ui"
  }
}
```

### Client Capabilities in A2A Messages

```json
{
  "metadata": {
    "a2uiClientCapabilities": {
      "supportedCatalogIds": [
        "https://github.com/google/A2UI/blob/main/specification/0.8/json/standard_catalog_definition.json"
      ]
    }
  },
  "message": {
    "prompt": {
      "text": "Show me trending products"
    }
  }
}
```

---

## MONETIZATION STRATEGIES FOR MOLTBOT

### 1. Agent Marketplace Listings

Create agents that solve specific problems with rich UIs:

| Agent Type | Use Case | Pricing Model |
|-----------|----------|---------------|
| **E-commerce Assistants** | Product search, cart, checkout | Per-transaction fee |
| **Data Visualization** | Charts, dashboards, reports | Subscription |
| **Form Builders** | Lead capture, surveys, intake | Per-form submission |
| **Booking Systems** | Appointments, reservations | Per-booking fee |
| **Customer Support** | Ticket creation, FAQ, chat | Per-conversation |

### 2. Tiered Pricing Structure

```
FREE TIER:
- Basic text responses
- Limited A2UI components (Text, Button, Card)
- 100 interactions/month

PRO TIER ($9.99/month):
- Full A2UI component access
- Custom styling/branding
- 1,000 interactions/month
- Analytics dashboard

ENTERPRISE TIER ($99/month):
- Unlimited interactions
- Custom components
- Multi-agent orchestration
- Priority support
- White-label options
```

### 3. Revenue Streams

**Per-Interaction Billing**:
```python
# Track billable interactions
def bill_interaction(agent_id: str, user_id: str, interaction_type: str):
    rates = {
        "text_only": 0.001,      # $0.001 per text interaction
        "basic_ui": 0.005,       # $0.005 per basic UI render
        "complex_ui": 0.01,      # $0.01 per complex UI (forms, lists)
        "transaction": 0.02,     # $0.02 per completed transaction
    }
    # Bill the agent owner/user
```

**Marketplace Commission**:
- Take 15-30% of agent subscription revenue
- Featured placement fees
- Premium component marketplace cut

### 4. Agent Categories for Moltbot

**High-Value Agent Templates**:

1. **Restaurant Finder Agent**
   - Search restaurants by cuisine/location
   - Display rich cards with ratings, images
   - Book tables directly
   - Commission on bookings

2. **Shopping Assistant Agent**
   - Product search and filtering
   - Visual product cards
   - Cart and checkout flow
   - Affiliate/transaction fees

3. **Appointment Booking Agent**
   - Calendar display
   - Available slot selection
   - Booking confirmation
   - Per-booking fees

4. **Dashboard/Analytics Agent**
   - Real-time data visualization
   - Interactive charts
   - Export functionality
   - Subscription model

5. **Lead Generation Agent**
   - Custom form builder
   - Data validation
   - CRM integration
   - Per-lead pricing

---

## QUICK START: BUILD YOUR FIRST MONETIZABLE AGENT

### Step 1: Define Your Agent's Value Proposition

```python
AGENT_PURPOSE = """
Agent Name: Product Finder Pro
Value: Helps users find products with visual comparison cards
Monetization: $0.01 per search, $0.50 per completed purchase
Target Users: E-commerce site owners
"""
```

### Step 2: Create the Agent Instruction

```python
INSTRUCTION = """
You are Product Finder Pro, a shopping assistant that helps users find products.

CAPABILITIES:
1. Search products by name, category, or description
2. Display results as visual product cards
3. Compare products side-by-side
4. Add items to cart and checkout

RESPONSE FORMAT:
Always respond with:
1. A brief helpful message
2. ---a2ui_JSON---
3. A2UI JSON array with surfaceUpdate, dataModelUpdate, beginRendering

UI GUIDELINES:
- Use Card components for products
- Include Image, Text (name, price), and Button (Add to Cart)
- Use Row for side-by-side comparisons
- Use List with templates for multiple results
"""
```

### Step 3: Implement Tools

```python
def search_products(query: str, max_results: int = 5) -> list:
    """Search product catalog"""
    # Connect to your product database/API
    pass

def add_to_cart(product_id: str, quantity: int) -> dict:
    """Add product to user's cart"""
    # Track for monetization
    pass

def checkout(cart_id: str, payment_method: str) -> dict:
    """Process checkout - THIS IS YOUR REVENUE EVENT"""
    # Bill the transaction
    pass
```

### Step 4: Deploy on Moltbot

```python
# Register your agent
moltbot_config = {
    "agent_id": "product-finder-pro",
    "display_name": "Product Finder Pro",
    "description": "Visual product search and shopping assistant",
    "pricing": {
        "model": "per_interaction",
        "search_price": 0.01,
        "transaction_price": 0.50,
    },
    "a2ui_enabled": True,
    "supported_catalogs": [
        "https://github.com/google/A2UI/blob/main/specification/0.8/json/standard_catalog_definition.json"
    ]
}
```

---

## TROUBLESHOOTING COMMON ISSUES

### Issue: LLM generates invalid A2UI JSON

**Solution**: Use JSON schema validation and retry logic:

```python
import jsonschema

def validate_a2ui(response: str) -> bool:
    try:
        _, json_part = response.split("---a2ui_JSON---", 1)
        json_data = json.loads(json_part.strip())
        jsonschema.validate(json_data, A2UI_SCHEMA)
        return True
    except (ValueError, json.JSONDecodeError, jsonschema.ValidationError):
        return False

# Retry with error feedback if validation fails
```

### Issue: Components not rendering

**Checklist**:
- [ ] `beginRendering` message includes correct `root` component ID
- [ ] All component IDs in `children.explicitList` exist in `components`
- [ ] `surfaceId` is consistent across all messages
- [ ] Data paths in bindings match `dataModelUpdate` structure

### Issue: User actions not received

**Checklist**:
- [ ] Button has `action` with `name` property
- [ ] `context` values use correct `path` or `literalString`
- [ ] Client is sending `userAction` to correct A2A endpoint

---

## REFERENCE: A2UI JSON SCHEMA (Simplified)

```json
{
  "oneOf": [
    {
      "type": "object",
      "properties": {
        "beginRendering": {
          "type": "object",
          "properties": {
            "surfaceId": {"type": "string"},
            "root": {"type": "string"},
            "catalogId": {"type": "string"},
            "styles": {"type": "object"}
          },
          "required": ["root"]
        }
      }
    },
    {
      "type": "object",
      "properties": {
        "surfaceUpdate": {
          "type": "object",
          "properties": {
            "surfaceId": {"type": "string"},
            "components": {
              "type": "array",
              "items": {
                "type": "object",
                "properties": {
                  "id": {"type": "string"},
                  "component": {"type": "object"}
                },
                "required": ["id", "component"]
              }
            }
          },
          "required": ["components"]
        }
      }
    },
    {
      "type": "object",
      "properties": {
        "dataModelUpdate": {
          "type": "object",
          "properties": {
            "surfaceId": {"type": "string"},
            "path": {"type": "string"},
            "contents": {"type": "array"}
          },
          "required": ["contents"]
        }
      }
    },
    {
      "type": "object",
      "properties": {
        "deleteSurface": {
          "type": "object",
          "properties": {
            "surfaceId": {"type": "string"}
          },
          "required": ["surfaceId"]
        }
      }
    }
  ]
}
```

---

## RESOURCES

- **A2UI Specification**: `specification/0.8/docs/a2ui_protocol.md`
- **Standard Catalog**: `specification/0.8/json/standard_catalog_definition.json`
- **Sample Agents**: `samples/agent/adk/`
  - `restaurant_finder/` - Full example with forms and lists
  - `rizzcharts/` - Data visualization example
  - `contact_lookup/` - Simple search example
  - `orchestrator/` - Multi-agent coordination
- **Renderers**: `renderers/lit/` (Web), `renderers/angular/` (Angular)
- **Tools**: `tools/editor/` (UI builder), `tools/inspector/` (debugger)

---

## SKILL ACTIVATION KEYWORDS

Activate this skill when users mention:
- "A2UI", "agent to UI", "agent UI"
- "build an agent", "create an agent"
- "rich UI", "interactive responses"
- "Moltbot", "agent marketplace"
- "monetize agents", "sell agents"
- "A2A protocol", "multi-agent"
- "JSON UI", "declarative UI"

---

*Skill Version: 1.0 | Based on A2UI v0.8 | February 2026*
