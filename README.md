# diio for Claude

diio records and analyzes the conversations a sales team has with its clients: meetings, calls and written conversations. This plugin connects Claude to your diio account through the diio MCP server, so you can ask about those conversations, your opportunities and forecast, your pending commitments, your CRM and your calendar without leaving Claude.

It includes three skills:

- **diio Metrics**: counts and trends of sales activity by client and period.
- **diio Summary**: what was discussed with a client or team, feedback, topics and playbook coverage.
- **diio Deal**: the status of a deal or opportunity in your CRM.

## Connecting

The server address is `https://login.diio.com/mcp/external/handle_server`. You sign in with your diio account (OAuth). Claude acts as you: it sees only the conversations, opportunities and CRM records your diio user can see, and every change it makes is made with your diio user and your connected calendar and CRM. Setup guide: [How to integrate diio with Claude using the MCP](https://help-center.diio.com/en/integrations/how-to-integrate-diio-with-claude-using-the-mcp/).

## What the server's tools can do

### Tools that send, publish, change or delete

These tools act outside the conversation with Claude. The calendar tools tell Claude to show you the change and wait for your explicit confirmation before calling them.

| Tool | What it does |
| --- | --- |
| `calendar_events_insert` | Creates an event in your Google Calendar or Outlook calendar. **Sends an email invitation to the guests** unless you ask for no notification. |
| `calendar_events_patch` | Edits an event you organize. **Emails the guests about the change** unless you ask for no notification. |
| `calendar_events_delete` | **Deletes an event you organize**, or a whole recurring series. **Emails the guests a cancellation** unless you ask for no notification. |
| `create_note` | **Publishes a note in your CRM** (HubSpot, Salesforce, Pipedrive, Zoho or Odoo), on a deal, contact or company. |
| `update_commitments` | Marks commitments you are in charge of as completed or pending, **discards them**, or changes their task text or deadline. The change is **synced to the tasks in your CRM**. |
| `update_contact` | Changes a client contact's name, job title, emails and phones in diio (not in the CRM). |
| `update_external_company` | Changes a client company's industry, country and team in diio (not in the CRM). Sending an empty value clears the field. |

None of the tools make payments or change who has access to anything.

### Tools that only read

| Tool | What it does |
| --- | --- |
| `query_metrics` | Counts, lists and aggregates conversations by date, participant and other fields. |
| `search_conversations` | Finds the conversations most related to a topic or filter. |
| `get_conversations` | Reads the content of conversations, including their analysis and, if asked, the transcript. |
| `get_conversation_filters` | Lists the playbooks, trackers and groups available for filtering. |
| `list_commitments_and_tasks` | Lists commitments and next steps agreed with clients. |
| `search_objects_by_name` | Finds deals, contacts and companies in your CRM by name. |
| `get_deal_details` | Reads a CRM deal. |
| `calendar_events_list`, `calendar_events_get` | Read events from your calendar. |
| `search_opportunities`, `get_opportunity_details` | Read the opportunities diio tracks and their details. |
| `get_counterparts` | Reads diio's profile of client contacts and companies. |
| `get_forecast_summary` | Reads your forecast and quota for the current period, and that of the sellers you manage. |
| `search_knowledge_base` | Searches your company's knowledge base documents. |

`search_opportunities`, `get_opportunity_details`, `get_counterparts`, `get_forecast_summary`, `update_contact` and `update_external_company` appear only when your company has opportunities enabled in diio, and `search_knowledge_base` only when it has the knowledge base enabled.

## Links

- Website: [diio.com](https://www.diio.com)
- Help center: [help-center.diio.com](https://help-center.diio.com)
