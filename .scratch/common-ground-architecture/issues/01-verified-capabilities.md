# Verified Claude and connector capabilities for the employer's possible plans

Type: research
Status: resolved
Blocked by: none
Bears on day one: F, S

## Question

Which capabilities that the architecture depends on are documented, which are only observed, and which are unresolved, for Claude Team and Enterprise as well as Peter's personal plan? Verify against primary Anthropic and vendor documentation, and keep documented separate from observed.

Cover at least:

- whether connectors work in Project chats on Team and Enterprise, and what owner enablement each directory connector needs;
- what the Google Drive and Microsoft 365 / SharePoint connectors can read, create, update and move;
- which CRM, transcript-tool and email connectors exist, and what each can read;
- what custom connectors (remote MCP) require: plan, who adds them, public reachability;
- whether Claude can write project knowledge;
- whether project memory can be switched off per Project, and how "Project coordinator" Projects handle memory;
- the handoff's already-verified memory facts, rechecked for currency.

## Answer

Resolved 2026-12-18. Findings, with source URLs and labels: [research/01-verified-capabilities.md](../research/01-verified-capabilities.md).

- Microsoft 365 (SharePoint/OneDrive): documented create, replace-content, rename, move and delete for any file the user can edit. On Team or Enterprise it needs a Claude owner to enable the connector, Entra admin consent including write scopes, and write tools not blocked.
- Google Drive: documented read and create; rename, move, share and trash only for files Claude created. Content updates to files Claude didn't create are unresolved.
- Team and Enterprise owners add each connector and can block write tools or require approval per use. Custom MCP connectors need an Owner on Team and a publicly reachable server.
- Classic Projects: no documented way for Claude to write project knowledge. Coordinator Projects store Claude-produced files in Context and write their own memory.
- Memory: project memory can't be switched off per Project, only per chat; the handoff's other memory facts are still current.
- Unresolved: connectors in classic Team or Enterprise Project chats; Drive content updates to non-Claude files; SharePoint or OneDrive sync into project knowledge; whether a tenant search index finds .md files; whether coordinator project memory survives an org-level memory off.
