# Connectors

The skills work with diio alone. Each connector below is optional and adds something diio does not do. You connect them in Claude with your own account, and Claude can only do there what your account allows.

## Included in the plugin

| Connector | What it adds | Skills that use it most |
| --- | --- | --- |
| diio | Conversations, commitments, opportunities, forecast, contacts, calendar, CRM reading and CRM notes | All |
| HubSpot | Edit deals, contacts and companies | `diio-crm-update`, `diio-pipeline-review` |
| Salesforce | Edit opportunities, contacts and accounts | `diio-crm-update`, `diio-pipeline-review` |
| Apollo | Find companies and people, reveal contact data, sequences | `diio-prospecting`, `diio-outreach`, `diio-stakeholder-map` |
| Clay | Company and people data | `diio-account-research`, `diio-prospecting` |
| Lusha | Professional contact data | `diio-stakeholder-map`, `diio-prospecting` |
| Gmail | Read client threads and leave drafts | `diio-follow-up`, `diio-daily-brief`, `diio-outreach` |
| Microsoft 365 | The same with Outlook, plus Teams and SharePoint | `diio-follow-up`, `diio-daily-brief`, `diio-handoff` |
| Google Drive | Contracts, proposals and templates | `diio-business-case`, `diio-handoff` |
| Slack | Internal context, and drafts of reports | `diio-weekly-report`, `diio-daily-brief` |

Gmail and Google Drive have no address in `.mcp.json`: connect them in Claude's connector settings. Salesforce and Microsoft 365 need an administrator of your organization to enable them first.

## Also useful, connected by you

| Tool | How |
| --- | --- |
| Pipedrive | Add a custom connector with the address `https://mcp.pipedrive.ai/mcp` |
| Zoho CRM | Zoho gives each account its own address. Create it in Zoho and add it as a custom connector |
| Odoo | diio already reads deals and creates notes. There is no official connector to edit fields that we know of |
| ZoomInfo, Outreach, Close, Notion, Intercom, Zendesk | The skills use them if they are connected: they refer to the kind of tool, not to the brand |

## When diio and your CRM connector are both connected

- diio is the source for what was said, promised and agreed.
- The CRM connector is the source for the current value of a field, and the only way to change it.
- `create_note` in diio is enough for notes. The skills do not write the same note twice.

## Actions that cost money or reach clients

The skills ask before each of these, one at a time:

- Revealing emails or phones in Apollo, Clay or Lusha, which usually uses credits.
- Adding someone to a sequence, which sends messages automatically.
- Creating, changing or cancelling a calendar event, which emails the guests.
- Editing CRM records.
