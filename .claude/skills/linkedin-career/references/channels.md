# Channels: what each one can do, and its limits

Tools are deferred in most sessions. Load them with ToolSearch (`select:<name>`) before the first call. If a channel isn't connected, produce the draft anyway and tell Vojtěch in one line what connecting it would add.

## Gmail (connector `mcp__Gmail__*`)
Purpose: recruiter email, LinkedIn notification email (InMail, job alerts, "X sent you a message"), and reply drafts.

- Search: `mcp__Gmail__search_threads`, then `get_thread`. Useful queries:
  - LinkedIn mail: `from:(linkedin.com) newer_than:14d`, and more narrowly `from:(jobs-noreply@linkedin.com OR inmail-hit-reply@linkedin.com OR messages-noreply@linkedin.com)`
  - Recruiter mail, English: `newer_than:30d (job OR position OR opportunity OR contract OR "your profile" OR B2B)`
  - Recruiter mail, Czech: `newer_than:30d (pozice OR nabídka OR příležitost OR spolupráce OR projekt OR IČO)`
- Reply: show the text in chat first. After his yes, `mcp__Gmail__create_draft` with the thread id puts it in the thread. **The connector also has `send_message`, `reply` and `forward`. Never call them without an explicit yes to that exact text and recipient.**
- Labels: create or apply `Career/Offers`, `Career/Applied` and `Career/Declined` so the inbox mirrors the tracker. Labelling is reversible, so it's fine without asking. Trashing or marking as spam is not: ask first.
- LinkedIn notification emails contain a preview only. To read the full message or reply in LinkedIn chat, use the browser.

## Zapier → LinkedIn (`mcp__Zapier__*`, app `LinkedInCLIAPI`)
Purpose: publish approved posts to the **personal** profile. It can't read the feed, comments or messages, and it can't schedule on its own.

First-time setup:
1. `inspect_zapier_actions` with no arguments. If LinkedIn isn't listed, run `discover_zapier_actions({app: "LinkedIn"})` and then `enable_zapier_action({selected_api: "LinkedInCLIAPI"})`.
2. `inspect_zapier_actions({selected_api: "LinkedInCLIAPI"})` lists the actions. Use the share-update action for the personal profile, not company pages.
3. If there's no connection yet, `manage_zapier_connections` gives Vojtěch a link to connect LinkedIn himself. He does that step; you never handle his password.
4. Check `connections.default`. It has to be his personal account.

Publishing:
- Inspect the action's schema with `tool_name`. Pass the approved text verbatim, plus the link (the site case study, repo, etc.) and visibility `anyone` unless he says otherwise.
- `execute_zapier_write_action`. Give him the returned post URL/id, and propose adding it to the calendar event with `Status: posted`.
- Once a post is published, an edit means LinkedIn's UI (browser) or a deletion. Get the text right before posting.

Scheduling:
- Each approved post is one Google Calendar event "LinkedIn post: <title>" at its slot. The description starts with `Status: approved`, then has the exact text. That event is the only place the post is stored; the tracker has no posts section.
- The post can then be published in one of two ways:
  - **(a)** Vojtěch says "publish today's post" and you run Zapier for that event;
  - **(b)** a scheduled task (Claude Code `create_trigger` / Cowork scheduled task, with the Zapier connector granted) runs at each slot. It publishes only the event at that slot with `Status: approved`, posts the exact stored text, and never rewrites it.

## Google Calendar / Google Drive
- Calendar: one event per approved post slot (30 min, description = status + post text), so he sees the plan next to his meetings. Creating or changing an event needs a yes. Use `mcp__Google_Calendar__create_event`, and `list_events` to avoid clashing with interviews.
- Tracker: the private Claude Doc "Job search tracker" (workflows.md, section 7), through the Claude Docs connector. Don't create a tracker in Drive.

## Browser on Vojtěch's machine: Claude in Chrome or a Playwright MCP
This is also the only way to read ProtonMail. If the browser isn't available, report LinkedIn and ProtonMail as "not read".

Purpose: whatever only the LinkedIn UI offers:
- reading the inbox and the full job posts;
- editing profile sections;
- Easy Apply;
- replying in chat;
- accepting invitations;
- reading his profile to compare it with the CV.

Before the first step, load the matching skill: `chrome-browser` for `mcp__claude-in-chrome__*`, or `built-in-browser` for the app's pane. For a Playwright MCP (`mcp__playwright__browser_*`: navigate, snapshot, click, type, file_upload), run it with his **persistent** browser profile (`--user-data-dir`), so he is already logged in.

LinkedIn restricts automation and can restrict accounts that behave like bots. These limits keep his account safe:
- **He logs in.** Never type or store his password, 2FA codes or recovery details. If you hit a login wall, CAPTCHA or "verify it's you" page, stop and hand over.
- **Human pace, small volume.** Open what the task needs, one page at a time, with no background crawling. Per session, no more than a few dozen profile or job page views, and no bulk invites, bulk messages, auto-likes or auto-comments.
- **Read with snapshots, not scraping.** Take the visible text you need; don't harvest other people's profiles into files.
- **Every submit is a checkpoint.** Before you click Send, Post, Submit application, Connect or Save on a profile section, upload a file or tick a consent box, show him what will be sent and to whom, then wait for a yes. Afterwards, confirm with a snapshot that it went through.
- **File uploads:** each file needs its own yes. Upload the CV from the repo copy (`public/cv/Vojtech_Spacek_CV.pdf`), or from a download of the live URL. Check the file is the current one (see `scripts/check_cv_live.py`).

Useful LinkedIn URLs (logged in):
- Messaging: `https://www.linkedin.com/messaging/`
- Job alerts and recommendations: `https://www.linkedin.com/jobs/`
- Applied jobs: `https://www.linkedin.com/my-items/saved-jobs/?cardType=APPLIED`
- His profile, edit mode: `https://www.linkedin.com/in/sparesparrow/edit/forms/...` (open the section's pencil icon from `https://www.linkedin.com/in/sparesparrow/`)
- Invitations: `https://www.linkedin.com/mynetwork/invitation-manager/`
- Post composer: the "Start a post" button on `https://www.linkedin.com/feed/`

## No-tool fallback
Everything still works as drafts. Put each item in its own fenced block with its target, and add a checklist of where to paste it.
