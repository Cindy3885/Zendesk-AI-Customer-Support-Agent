# Project 5: Zendesk AI Customer Support Agent – Zara

## Project Overview

Zara is an AI-powered customer support agent built using Zendesk's native AI Agent Builder and Action Flows.

The project demonstrates how businesses can use AI to handle routine customer support enquiries, retrieve relevant knowledge-base information, generate customer-facing responses, and automatically publish those responses to support tickets.

The goal was to create a practical AI-assisted customer support workflow that reduces manual handling of routine enquiries while providing customers with clear and helpful answers.

**Zara – Customer Support Assistant** is configured to assist customers with:

- Account access problems
- Login difficulties
- Forgotten passwords
- OTP and verification issues
- Basic troubleshooting guidance

## Key Features

### 1. Custom AI Customer Support Agent

Created and configured a custom Zendesk AI agent named Zara.

The agent includes:

- Custom identity and role instructions
- Defined customer support responsibilities
- Response guidelines and security instructions
- Configured input and output variables
- Knowledge-base access

### 2. Knowledge Base Integration

Created and published a knowledge-base article:

**How to Troubleshoot Login and OTP Verification Problems**

The article covers:

- Login and account access difficulties
- Forgotten passwords
- OTP verification problems
- Missing verification codes
- Basic security precautions
- Situations requiring further assistance

The article is connected to Zara as a knowledge source, allowing her to retrieve relevant information when responding to customer enquiries.

### 3. Automated Zendesk Action Flow

Configured a Zendesk Action Flow to connect incoming support tickets with Zara.

The workflow includes:

1. **Ticket Created** – Detects a newly submitted support ticket.
2. **Lookup Ticket** – Retrieves the ticket information.
3. **Condition Check** – Checks the ticket description for relevant login and password-related keywords.
4. **Custom Agent Execution** – Passes the ticket information to Zara for processing.
5. **Public Reply** – Uses Zara's generated `support_response` output to publish an actual customer-facing response to the Zendesk ticket.

The generated response is mapped directly from the custom agent's output using Zendesk's variable picker.

This ensures that customers receive Zara's actual generated response rather than a static message or an unresolved variable reference.

### 4. AI Agent Outputs

Zara is configured with two outputs:

| Output | Purpose |
|---|---|
| `support_response` | Generates the customer-facing support response. |
| `support_outcome` | Classifies the enquiry as `BASIC_TROUBLESHOOTING` or `HUMAN_SUPPORT_REQUIRED`. |

These outputs allow the workflow to use Zara's generated response and classification when processing customer enquiries.

### 5. Customer Email Notifications

The completed workflow uses Zendesk's ticket notification system to deliver customer-facing responses.

Responses are recorded against the original support tickets, with customers receiving email notifications containing Zara's replies.

## Demonstration Results

### Successful Test Results

Zara successfully processed and responded to **four customer support tickets**.

The demonstration confirmed that:

- Incoming tickets triggered the configured workflow.
- Zara retrieved information from her connected knowledge source.
- The AI agent generated customer support responses.
- Generated responses were correctly mapped to the public-reply action.
- Zendesk successfully published the responses to the customer tickets.
- Customers received the resulting email notifications.

The project demonstrates a working AI-assisted customer support workflow rather than simply an AI chatbot preview.

## Screenshots and Documentation

### 1. Zendesk Action Flow

![Zendesk Action Flow](zendesk_action_flow.png)

The automated workflow connecting incoming tickets, ticket lookup, conditional checks, Zara's execution and the public-reply action.

### 2. AI Agent Configuration

![Zara Agent Configuration](zendesk_agent_configuration.png)

![Zara Agent Configuration – Additional Settings](zendesk_agent_configuration_2.png)

![Zara Agent Configuration – Instructions and Outputs](zendesk_agent_configuration_3.png)

Configuration of Zara's role, instructions, capabilities and response outputs.

### 3. Customer Support Responses

![Zara Agent Responses Overview](zendesk_agent_responses.png)

![Zara Agent Responses – Additional Overview](zendesk_agent_responses%20_2.png)

Overview of the Zendesk environment showing four customer tickets successfully responded to by Zara.

### 4. Customer Email Notifications

![Zendesk Ticket Notification Email](zendesk_ticket_notification_email.png)

Example of a Zendesk ticket notification email.

![Zara Customer Support Response Email](zendesk_ticket_agent_ticket_response_email.png)

Example showing Zara's generated customer-facing response delivered through Zendesk's email notification system.

## Tools and Technologies

- Zendesk
- Zendesk AI Agent Builder
- Zendesk Action Flows
- Zendesk Knowledge Base
- Custom AI Agent Configuration
- Automated Ticket Processing
- Conditional Workflow Logic
- Variable Mapping and Output Handling
- Email Notifications

## Skills Demonstrated

- AI customer support agent configuration
- Customer support workflow automation
- Knowledge-base integration
- AI-generated response handling
- Zendesk ticket management
- Workflow design and conditional logic
- Input and output variable configuration
- Automated customer communication
- Testing and troubleshooting AI workflows
- Connecting AI-generated outputs to business processes

## Project Outcome

Successfully built and tested a working AI-powered customer support assistant using Zendesk's native AI capabilities.

Zara processed four customer support tickets and delivered generated responses through Zendesk's public-reply functionality and email notifications.

The project demonstrates practical experience in configuring AI agents, connecting knowledge sources, designing automated workflows and implementing AI-assisted customer service processes.

**Project Status: Completed – Working Demonstration**

---

**Created by Cindy Swigelaar**


