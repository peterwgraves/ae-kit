# Verified Claude and connector capabilities (ticket 01)

Read on 2026-12-18. Sources are Anthropic's help center (support.claude.com), Anthropic's connector docs and directory (claude.com/docs, claude.com/marketplace) and the Claude Code docs (code.claude.com). Directory pages for third-party connectors are written by the vendor and hosted by Anthropic.

## Answer

A write-capable connector path is documented on every plan, but it looks different for each store. The Microsoft 365 connector can create, replace the content of, rename, move, copy and delete files in SharePoint and OneDrive wherever the user has edit access. On Team and Enterprise that needs a Claude owner to enable the connector, a Microsoft Entra Global Administrator to grant consent, and write tools left on. The Google Drive connector can search and read files and create new ones. Google only lets it rename, share, move or trash files Claude created, and the docs never say whether it can rewrite the content of an existing Markdown file. On Team and Enterprise, a directory connector works only after an owner adds it, though many new organizations start with Drive, Gmail, Calendar and Slack already on. Each person then signs in themselves, and owners can block or require approval for each write tool. Custom remote MCP connectors work on every plan. On Team only Owners can add them, and the server must be reachable from Anthropic's cloud on port 443, or through an MCP tunnel on Enterprise. In a classic Project, Claude cannot write to project knowledge. In the new "Project coordinator" Projects, files Claude produces land in the project's Context, and Claude writes project memory itself. No page says in so many words that connectors work in classic Project chats on Team or Enterprise, though the docs say a connector can be turned on in "any" conversation. Project memory cannot be switched off for a whole Project. You can stop it pulling in account memory, or turn memory off one chat at a time.

## 1. Connectors in Project chats, and owner enablement

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Web connectors are available to all users. Connected services are turned on per conversation from the "+" menu. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Once connected, Google Drive "can turn it on in any Claude conversation and pick Drive files to add to a chat or to a project's knowledge." | DOCUMENTED | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| Team and Enterprise: if an org turns off "Share chats that use connectors", users can't share any chat in a project that has synced content. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Connectors can be used in classic Project chats on Team and Enterprise. Based on "any Claude conversation" and the per-chat toggle. No page states it outright for Team or Enterprise Project chats. | INFERRED | Same two pages above | 2026-12-18 |
| New-version Projects: cloud threads get the connectors on the user's claude.ai account, within what the environment's network access allows. | DOCUMENTED | https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |
| Team and Enterprise: an Owner or Primary Owner must enable a directory connector before members can use it. Each member then authenticates individually. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Many new Team and Enterprise orgs start with Slack, Gmail, Google Calendar and Google Drive enabled. HIPAA-ready and K-12 orgs do not. In November 2026 Anthropic added connectors to some existing Team orgs. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Members can request a connector. Requests are on by default on Team and off by default on Enterprise. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Team and Enterprise owners can set each connector tool to Always allow, Always ask or Blocked, org-wide. For example, read Drive but block create and edit. On Enterprise, a member's custom role can be stricter still. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Team and Enterprise: file transfers with connectors (beta) are off until an Owner turns them on. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |
| Google Workspace: the Google Workspace admin may need to mark the "Claude" OAuth app as Trusted before Drive, Gmail or Calendar will connect. | DOCUMENTED | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-18 |
| Microsoft 365, Team and Enterprise: the Claude Owner or Primary Owner enables the connector, and a Microsoft Entra Global Administrator grants a one-time tenant consent. Write tools need updated consent too. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| Pro, Max and Ultra (the personal plan): no owner step. The user connects from the connectors page. | DOCUMENTED | https://support.claude.com/en/articles/12542951-set-up-the-microsoft-365-connector and 11176164 | 2026-12-18 |
| Enterprise only: owners can stop services on their verified domains being connected to Claude accounts outside the organization. | DOCUMENTED | https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities | 2026-12-18 |

## 2. Google Drive and Microsoft 365 file capabilities

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Google Drive connector is on every plan: Free, Pro, Max, Ultra, Team, Enterprise. Google builds and runs it. Each person signs in with their own Google account. | DOCUMENTED | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| Drive: Claude can search, list recent files, read metadata and permissions, and read Docs, Sheets, Slides, PDF, Office, OpenDocument, PNG and JPEG. | DOCUMENTED | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| Drive: Claude can upload any file type, create folders, and save Claude-generated files to Drive. Saving generated files needs code execution and file creation on. | DOCUMENTED | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-18 |
| Drive: "Claude can change only files it created." Sharing, moving or trashing any other file fails, even the user's own. | DOCUMENTED | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-18 |
| Drive tool list: copy_file, create_file, download_file_content, get_file_metadata, get_file_permissions, list_recent_files, read_file_content, search_files, share_file, trash_file, update_file. | DOCUMENTED | https://claude.com/marketplace/connectors/google-drive | 2026-12-18 |
| The Drive connector in this session, on the personal account, exposes the same tools. Its server instructions say Drive "may refuse any change to a file that wasn't made through this connector", and that `canEdit` decides whether update_file can change a file. | OBSERVED (this session's tool list and the Drive MCP server's instructions) | n/a | 2026-12-18 |
| Whether update_file can replace the content of an existing .md file that Claude did not create. | UNRESOLVED (docs cover renaming, sharing, moving and trashing, not content updates) | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| Rewriting a .md file Claude created through the connector is likely to work. Based on "can change only files it created" and the update_file tool. | INFERRED | 10166901 and the marketplace page above | 2026-12-18 |
| Separate Google Docs, Sheets and Slides connectors edit Google-format files live, including files the user can access but did not make through Claude. | DOCUMENTED | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-18 |
| Microsoft 365 connector is on every plan. Work or school accounts are needed for SharePoint and Teams. Personal Microsoft accounts are allowed only on Free, Pro, Max and Ultra. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| M365 reads Word, Excel, PowerPoint, PDF and plain text (.txt, .md, .csv, .json and others) from SharePoint and OneDrive. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| M365 write tools: sharepoint_upload_file (create), sharepoint_update_file (replace content), sharepoint_create_folder, sharepoint_rename_item, sharepoint_move_item, sharepoint_copy_item, sharepoint_delete_item (to recycle bin). All need Files.ReadWrite.All and also work in OneDrive wherever the user has edit access. | DOCUMENTED | https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide | 2026-12-18 |
| M365 write tools are on by default for orgs that first added the connector after 9 November 2026. In older orgs they may be on or blocked. Admins can block them. File writes are not tagged as agent-initiated. | DOCUMENTED | https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide | 2026-12-18 |
| M365 personal account: write tools are on once connected, with no admin setting. Claude can create, update, rename, move and delete OneDrive files. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| M365 cannot be scoped to particular SharePoint sites, because Sites.Selected is not supported. It searches everything the user can see. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| M365 search adds `isDocument=true`, so it finds only files the tenant's search index marks as documents. Unmarked files are missed silently. | DOCUMENTED | https://support.claude.com/en/articles/12542951-set-up-the-microsoft-365-connector | 2026-12-18 |
| Whether a tenant's index marks .md files as documents, so that search finds them. | UNRESOLVED (tenant-specific; read_resource by URI would not depend on search) | 12542951 | 2026-12-18 |
| Enterprise sensitivity-label blocking does not check text files such as .md, or content Claude creates. | DOCUMENTED | https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide | 2026-12-18 |

## 3. Adding store files to project knowledge

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Drive files can be added to project knowledge only in private projects. In other projects the option is dimmed. | DOCUMENTED | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| The picker lists Google Docs, Sheets and Slides. Docs arrive as Markdown, Sheets as CSV, Slides as plain text. Content refreshes from Drive periodically when you open the project, and in large projects changes can take hours. | DOCUMENTED | https://claude.com/docs/connectors/google/drive and 10166901 | 2026-12-18 |
| Plain .md files stored in Drive can't be synced into classic project knowledge through the picker; only Google-format files can. Based on "The picker lists your Google Docs, Sheets, and Slides." | INFERRED | https://claude.com/docs/connectors/google/drive | 2026-12-18 |
| No documented way to sync SharePoint or OneDrive files into classic project knowledge. | UNRESOLVED (no page found; only Drive sync is described) | n/a | 2026-12-18 |
| New-version Projects accept Google Drive folders in Context, up to 10 folders and Drive folders combined. Cloud threads read them under /mnt/project-files. | DOCUMENTED | https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |

## 4. CRM, transcript and email connectors

All directory entries below were listed on 2026-12-18 from https://claude.com/marketplace/connectors-plugins. Tool lists come from each entry's page.

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Salesforce (by Salesforce) is in the directory. Tools: describe, discover, dispatch, dispatch_readonly, display_widget. The page says it reads Customer 360 data such as accounts, opportunities and cases, and can create campaigns and draft updates. A "Salesforce - Beta" entry also exists. | DOCUMENTED (vendor text on Anthropic's directory) | https://claude.com/marketplace/connectors/salesforce-connector | 2026-12-18 |
| HubSpot (by HubSpot): search and update contacts, companies, deals and tickets, and search communications and conversations. Tools include get_crm_objects, manage_crm_objects and search_communications. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/hubspot | 2026-12-18 |
| Other CRM connectors listed: Pipedrive, Zoho CRM, Attio, Close, monday.com, Clarify, Nutshell, Salesflare, Day AI and others. | DOCUMENTED (directory listing) | https://claude.com/marketplace/connectors-plugins | 2026-12-18 |
| No Microsoft Dynamics 365 connector is listed. A Microsoft Dataverse connector (by Microsoft) can query, create, update and delete Dataverse records. | DOCUMENTED (directory search for "dynamics" returned 0) | https://claude.com/marketplace/connectors/dataverse-connector | 2026-12-18 |
| Dynamics 365 Sales data could be reached through the Dataverse connector, because Dynamics stores its data in Dataverse. | INFERRED (from Microsoft's general product design, not from an Anthropic page) | n/a | 2026-12-18 |
| Gong (by Gong): tools ask_account, ask_deal, generate_brief. No raw transcript tool is listed. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/gong | 2026-12-18 |
| Zoom for Claude reads meeting assets including transcripts, summaries and next steps. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/zoom-for-claude | 2026-12-18 |
| Fireflies reads full transcripts with speakers and timestamps, summaries and action items. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/fireflies | 2026-12-18 |
| Otter.ai: search and fetch transcripts, summaries and action items. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/otter-ai | 2026-12-18 |
| Granola reads notes, summaries and transcripts. Transcripts need a Granola Business or Enterprise plan. | DOCUMENTED (vendor text) | https://claude.com/marketplace/connectors/granola | 2026-12-18 |
| Also listed: Fathom, Read AI, tl;dv, Tactiq, Krisp, Grain, Fellow, Circleback, and Webex. | DOCUMENTED (directory listing) | https://claude.com/marketplace/connectors-plugins | 2026-12-18 |
| Microsoft Teams meeting transcripts can be read through the M365 connector's read_resource (OnlineMeetingTranscript.Read.All), on work or school accounts only. | DOCUMENTED | https://support.claude.com/en/articles/12684923-microsoft-365-connector-security-guide | 2026-12-18 |
| Gmail: search and read email and attachment metadata, open attachments up to about 12 MB, draft, and send, reply and forward. Sending asks for approval by default outside Auto mode, and Team and Enterprise owners decide whether members can skip that. | DOCUMENTED | https://support.claude.com/en/articles/10166901-use-google-workspace-connectors | 2026-12-18 |
| Outlook via M365: search email including shared mailboxes. With write tools on it can draft and send, but not with attachments. Sent mail carries an agent-initiated header. | DOCUMENTED | https://support.claude.com/en/articles/15183774-connect-to-microsoft-365 | 2026-12-18 |
| This session's Gmail connector exposes create_draft, send_message, reply and forward. | OBSERVED (this session's tool list) | n/a | 2026-12-18 |

## 5. Custom connectors (remote MCP)

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Available on Free, Pro, Max, Ultra, Team and Enterprise. Free is limited to one custom connector. | DOCUMENTED | https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp | 2026-12-18 |
| Team: only Owners and Primary Owners can add one. Enterprise: Owners, Primary Owners, and custom roles with "Manage access to Libraries". Members then connect individually. | DOCUMENTED | Same | 2026-12-18 |
| Pro and Max: the user adds it themselves from the connectors page. | DOCUMENTED | Same | 2026-12-18 |
| Claude connects from Anthropic's cloud, not the user's device. The server must be reachable over the public internet from Anthropic's IP ranges on port 443. A URL with another port fails. | DOCUMENTED | Same | 2026-12-18 |
| Private servers can allowlist Anthropic's IP ranges. MCP tunnels are Enterprise only, not available to HIPAA-ready orgs, and need the Anthropic account team. | DOCUMENTED | Same | 2026-12-18 |
| Sign-in can be OAuth, API key or none. A shared API key gives every member that credential's access. | DOCUMENTED | Same | 2026-12-18 |
| Custom connectors can't use file transfers (beta). | DOCUMENTED | Same | 2026-12-18 |

## 6. Writing project knowledge

| Claim | Label | Source URL | Date read |
|---|---|---|---|
| Classic projects: users add knowledge by uploading or with the Drive picker. Members with "Can edit" can change knowledge. No page describes Claude adding to or editing project knowledge itself. | DOCUMENTED (the user paths); the absence is UNRESOLVED | https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects | 2026-12-18 |
| Claude cannot write classic project knowledge. Based on there being no tool or doc for it. | INFERRED (absence of evidence, not a documented "no") | 9519177 and 9517075 | 2026-12-18 |
| New-version Projects: "Context collects the files you add and the files Claude produces." Threads deliver write-ups as files in the Context tab. | DOCUMENTED | https://support.claude.com/en/articles/9517075-what-are-projects and https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |
| New-version Projects: Claude writes project memory files itself when asked to remember, and also saves preferences on its own. | DOCUMENTED | https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |
| New-version Projects can't be shared with other members, and data exports don't include them yet. | DOCUMENTED | 9517075 and https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization | 2026-12-18 |

## 7. Memory, including the handoff's facts rechecked

| Claim (handoff fact first where one exists) | Label | Source URL | Date read |
|---|---|---|---|
| Each Project has its own memory. Still current. | DOCUMENTED | https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context | 2026-12-18 |
| "Use account memory" can be turned off per Project. Still current. It keeps the project's memory separate from account memory. It does not switch project memory off. | DOCUMENTED | 11817273 and 9519177 | 2026-12-18 |
| Project memory itself can't be switched off for a whole classic Project. Only per chat, account or org switches are documented. | INFERRED (no per-project off switch appears in either page) | 11817273 and 9519177 | 2026-12-18 |
| Memory can be turned off per chat before the first message, and that works in projects. A project chat started that way doesn't use or add to project memory. Still current. | DOCUMENTED | 11817273 | 2026-12-18 |
| Incognito isn't available in Projects. Still current: the ghost icon appears only "outside of a project". Incognito exists on all plans. | DOCUMENTED | 11817273 | 2026-12-18 |
| "Pause memory" and "Search and reference chats" are separate switches. Still current. | DOCUMENTED | 11817273 | 2026-12-18 |
| Team and Enterprise owners can turn memory off for the organization. Still current. The page adds that "Some projects also keep using their own project memory" when it's off. | DOCUMENTED | 11817273 | 2026-12-18 |
| Memory defaults: on by default on Free, Pro, Max and Ultra. Team and Enterprise orgs created on or after 31 October 2026 start memory on for each member. Older orgs start it off. HIPAA, government and Teachers orgs don't start it on. Enterprise custom-role members also need memory in a role. | DOCUMENTED | 11817273 | 2026-12-18 |
| "Project coordinator" Projects are in beta and include memory in every thread. Needs a correction: cloud threads start with project memory. Threads run on the user's own computer start with instructions but not memory files. | DOCUMENTED | https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |
| Coordinator Projects: no per-project memory off switch is documented. Users can read memory files and delete any except MEMORY.md. If memory is off in the user's claude.ai settings, Claude can't read or save project memory. | DOCUMENTED (the controls); the absence of a switch is INFERRED | https://code.claude.com/docs/en/claude-projects.md | 2026-12-18 |
| Whether coordinator project memory keeps running when an owner turns memory off for the org. The help center says "some projects" keep their own memory. The Claude Code docs say account memory off stops project memory. | UNRESOLVED (the two pages point different ways) | 11817273 and claude-projects.md | 2026-12-18 |
| Coordinator Projects on Team start turning on by default from 17 December 2026 unless an owner kept them off. On Enterprise they stay off until an owner turns them on. They need "Chat and Cowork unified" and Claude Code cloud sessions. They are unavailable with HIPAA, ZDR, CMEK, some custom retention settings, or third-party providers such as Bedrock. | DOCUMENTED | https://support.claude.com/en/articles/18672918-turn-on-the-new-version-of-projects-for-your-team-or-enterprise-organization | 2026-12-18 |
| Coordinator Projects on Pro, Max and Ultra are rolling out in beta. Some existing projects are being moved over automatically. | DOCUMENTED | https://support.claude.com/en/articles/9517075-what-are-projects | 2026-12-18 |

## Decides between

These findings bear on choosing a write-capable connector path over manual fallbacks such as uploading or downloading .md files by hand:

- **SharePoint or OneDrive store.** M365 write tools cover create, replace-content and move for any file the user can edit (section 2). The path is viable if the employer's Claude owner enables the connector, an Entra Global Admin consents including write scopes, and file write tools aren't Blocked. If any of these is missing, the connector is read-only and write-back falls back to manual. Ask also whether the tenant index finds .md files.
- **Google Drive store.** Writes are reliable only for files Claude created through the connector. Updating content of other .md files is UNRESOLVED, and moving or renaming them is documented to fail. A design where Claude creates and owns its record files fits. One that has Claude edit human-made .md files needs the manual fallback or a Google Doc format. Classic project knowledge syncs only Google-format files, and only in private projects.
- **Org connector policy.** On Team and Enterprise, owners can set write tools to Blocked or Always ask (section 1). Whether the employer allows Drive or M365 write tools is a question for the employer.
- **Custom MCP fallback.** A custom connector to a self-hosted store needs an Owner to add it on Team, and a server reachable from the public internet, or an Enterprise MCP tunnel (section 5). That is likely heavy given the minimal-admin constraint.
- **Project knowledge as the record store.** Claude can't write classic project knowledge (INFERRED), so write-back can't target it. Coordinator Projects can hold Claude-produced files and self-written memory, but they can't be shared and aren't in exports, and their memory can't be switched off per project.
- **Still unresolved:** connectors in classic Team or Enterprise Project chats (stated only as "any conversation"); Drive content updates to non-Claude files; SharePoint or OneDrive sync into project knowledge; and whether coordinator project memory survives an org-level memory off.
