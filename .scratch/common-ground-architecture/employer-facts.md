# Questions for the employer

Day-one item F. Each answer picks a design or a fallback for a parked ticket. Ask the "first" group before or in week one; the rest can wait until the Working Project is running.

**Where answers go:** not in this repo. Answers about the employer's environment and policies are employer information (decision 3), so record them in the employer's own environment. What comes back to ae-kit is only the design choice they trigger, worded without employer detail.

## Ask first

| # | Question | Who answers | Decides |
|---|----------|-------------|---------|
| F1 | May I use my own working templates and method (the Kit) for my account work, inside the employer's Claude workspace? It lives in my public GitHub repo, so may I bring a copy onto my employer machine, pull-only? | Manager, and IT for the copy | Whether the Kit is used as is, adapted, or replaced, and how it gets onto the employer machine (S; decision 6) |
| F2 | Which Claude plan does the employer use (Team, Enterprise, other), and will I have a seat with Projects on my start date? | Claude owner or IT | Where the Working Project lives (S) |
| F3 | May I copy customer information (email threads, meeting transcripts, CRM fields) into a private working folder in the employer's environment? Are any customers, programs or contract vehicles excluded? | Manager or compliance | Replicate by default or Pointers only (03, 09) |
| F4 | Which AI models and tools am I authorized to use with customer information? | Manager or compliance | Model portability scope; harness model (11) |
| F5 | Is the employer on Google Workspace or Microsoft 365, and where can I keep a private working folder there? | IT | Record store location (04) |
| F6 | Which CRM does the employer use? | Manager | CRM Pointers and the commitment fallback (03, 06) |

## Ask once the Working Project is running

| # | Question | Who answers | Decides |
|---|----------|-------------|---------|
| F7 | Which connectors are enabled for members (document suite, CRM, email, calendar, meeting transcripts), and are their write tools allowed, blocked or approval-only? | Claude owner | Ingestion and write-back paths, or the manual fallback (05, 08) |
| F8 | Do connectors work inside Project chats in our workspace? (Undocumented for Team and Enterprise; I can test this myself once I have a seat.) | Claude owner, or observed | Current state as a view or a stored copy (06, 07) |
| F9 | If Microsoft 365: has admin consent been granted for the Claude connector, including write scopes? | IT | Whether Claude can write the record store (08) |
| F10 | How long may I keep copies of customer information, and what triggers deletion (retention schedule, legal hold, customer request)? | Compliance | Tombstone reason categories and deletion handling (03, 06) |
| F11 | Are there data classifications or customer rules that require keeping some information separate (for example a separate Project or folder per customer or partner)? | Compliance | Whether permission preservation needs structural separation (09) |
| F12 | What is the employer's policy on Claude memory: is it on for the organization, and may I turn it off per chat? | Claude owner | Memory handling (decision 10) |
| F13 | How is my quota measured and credited (bookings, revenue, margin, splits, accelerators)? | Manager or comp plan | The quota calculator's inputs (software item 2) |

## Can I find out myself?

F8 and F12 can be observed in the first week without asking anyone. F2, F5, F6 and F13 usually come with onboarding. That leaves F1, F3, F4, F7, F10 and F11 as questions to ask, with F1 and F3 the two that matter most.
