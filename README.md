# Orodell MCP server

Connect Claude, ChatGPT, or any assistant that speaks the
[Model Context Protocol](https://modelcontextprotocol.io) to your
[Orodell](https://orodell.com) training. Ask what to do today and why, how
last week went, whether you're recovered, or what your squat has been doing,
and the answers come from your own data and Orodell's engine.

```
https://orodell.com/mcp
```

Body Lab is now Orodell. If you connected an assistant at
`https://bodylab.lol/mcp`, that connection keeps working and there's nothing
to change; new connections use the address above.

This repository is the public home of the server: how to connect, the tool
reference, the MCP Registry entry, and a Claude Code plugin. The server itself
runs at the address above. It's hosted, so there's nothing to install or
run.

## Connect

You need a Orodell account. The first time an assistant connects, it sends
you to Orodell to sign in and approve it.

Orodell isn't listed in assistants' app directories yet, so you add it by
its address.

**Claude (web, desktop, mobile):**

1. On claude.ai or in Claude Desktop, open **Customize → Connectors**.
2. Press **+**, choose **Add custom connector**, paste `https://orodell.com/mcp`
   and press **Add**.
3. Press **Connect**, then sign in to Orodell and allow Claude.
4. In a chat, turn Orodell on from **+ → Connectors**. It's then available in
   the Claude mobile app too.

On a Team or Enterprise plan, an organization owner adds it first
(**Organization settings → Connectors**). The free plan allows one custom
connector. See Anthropic's
[custom connector guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

**ChatGPT** (web; Plus, Pro, Business, Enterprise or Education):

1. Open **Settings → Security and login** and turn on **Developer mode**.
2. Open **Plugins**, press **+**, and create an app with
   `https://orodell.com/mcp`, using OAuth.
3. Sign in to Orodell and allow ChatGPT.
4. In a chat, choose Orodell from **Developer mode** in the message box.

See OpenAI's [developer mode guide](https://developers.openai.com/api/docs/guides/developer-mode).

**Claude Code:**

```sh
claude mcp add --transport http body-lab https://orodell.com/mcp
```

Then run `/mcp` inside Claude Code and choose Orodell to sign in. Or install
the plugin, which adds the server and skills for using it well:

```sh
/plugin marketplace add bodylab-lol/mcp
/plugin install body-lab@bodylab-lol
```

**VS Code, Cursor and other clients:** add a remote (Streamable HTTP) MCP
server with the URL `https://orodell.com/mcp`. For clients configured with
JSON:

```json
{
  "mcpServers": {
    "body-lab": { "type": "http", "url": "https://orodell.com/mcp" }
  }
}
```

## What it can do

An assistant can see your training. With your permission it can also tell
Orodell about today, put sessions you've arranged and strength routines
you've chosen on your calendar and take them off again, add races and goals
at priority B or C, see your lab results and add new ones, for example from a
PDF or photo of a lab report, do the same with body composition scans
such as DEXA, read or record your daily updates: how you felt and what
happened the night before, and the patterns Orodell finds in them, and log
strength workouts you did. Apart from correcting or removing a strength
workout it logged itself, it can't change your training history, delete
anything, or make an event the A race your plan is built around — that's
yours to do in Orodell.

| Tool | For |
| --- | --- |
| `get_today` | Today's (and tomorrow's) prescribed session, with heart-rate and power targets and, on runs once your critical speed is known, a pace; the reasons behind it, alternatives, readiness, and what Orodell is calling out today: a pattern in sleep or recovery readings, a new best, a note about the plan, or missing data; and, when the athlete has picked another way to do today in the app, that choice beside Orodell's pick |
| `set_today_context` | Tells Orodell how long you have today, what equipment is to hand and which sports are out, and returns the re-prescribed session. Today only. Needs `today:write` |
| `set_equipment_place` | Says where you're training — one of the places you named in Orodell, such as your garage or a hotel gym, or what's to hand just for today — and returns the session Orodell writes for it. Needs `equipment:write` |
| `get_week` | The next seven days as the engine projects them: detailed through tomorrow, summarised after, and shifting each morning |
| `schedule_session` | Puts a session you've arranged — a club ride, a run with a friend — on your calendar, one entry per occurrence, so Orodell plans the week around it. The same session twice is stored once. Needs `schedule:write` |
| `schedule_strength_routine` | Puts strength routines you've chosen — a program's days, a session a coach wrote — on your calendar: named exercises from Orodell's catalogue with sets, reps, rest and a weight, a share of your max or reps in reserve. Leave a weight out and Orodell fills it on the day from your own lifting; a weight you state is kept as given. A routine on its own is that day's session, and you run and log it in Orodell's strength runner. The same routine twice on a day is stored once; an exercise Orodell doesn't have is refused with suggestions. Needs `schedule:write` |
| `list_strength_routines` | The strength routines on your calendar over up to 60 days, each with its exercises, sets, reps and weights as written, and your routine library: Orodell's Official routines (read-only, copyable) and the ones you or an app saved, each with about how long it takes and any equipment your active place lacks |
| `save_strength_routine` | Saves a routine to your library, undated, to start in Orodell whenever you choose — "save this as a routine", "change my hotel routine" — or copies an Official or saved routine first. Leave a weight out and Orodell fills it from your own lifting and moves it on as you progress. It can change only routines this assistant saved, and reads the routine back to you first. Needs `strength:write` |
| `remove_strength_routine` | Removes a routine this assistant saved from your library, after reading it back to you. It can't remove an Official routine or one you saved yourself; sessions logged from it are kept. Needs `strength:write` |
| `withdraw_session` | Takes a session you arranged, or a strength routine, off the calendar again. It's kept and marked withdrawn, never deleted; Orodell's own sessions can't be touched. Needs `schedule:write` |
| `log_strength_session` | Logs a strength workout you did, the same as logging it in Orodell: exercises from Orodell's catalogue (by `find_exercises` id, or a name only when it matches one exercise), each set as reps or seconds held, weights in your units, warm-up and assisted sets. It's dated now unless you say otherwise, never in the future, and linked to a recording from your watch or phone at the same time. It answers with what was saved and any record you set. The same workout sent twice is logged once. Needs `strength:write` |
| `update_strength_session` | Corrects a strength workout this assistant logged. It can't change one you logged yourself. Needs `strength:write` |
| `delete_strength_session` | Removes a strength workout this assistant logged, after reading it back to you. It can't remove one you logged yourself. Needs `strength:write` |
| `schedule_event` | Adds a race or goal at priority B or C. It refuses to add an A event, and can't edit one: both are yours to do in Orodell. Needs `events:write` |
| `remove_event` | Takes off a race it added itself, after reading it back to you. It can't remove one you entered, and can't remove an A race even if it added it — promoting a race to A is your decision, so taking it back is too. Removing is permanent. Needs `events:write` |
| `get_weekly_review` | How a complete week went against what was prescribed, load against the band, the strength floor, and whether training so far supports an upcoming event |
| `get_training_status` | Fitness, fatigue, form, workload ratio, strain, intensity balance, week by week, and critical speed for runners: the pace at the edge of sustainable hard running, from your own recent hard runs, with its ± |
| `list_activities`, `get_activity` | Your activities, and one in detail with load, zones, power and speed bests and plan adherence |
| `get_recovery` | Morning resting HR, HRV, sleep and energy scores, and blood oxygen while asleep when your device measures it (shown as recorded, never interpreted); and, during a lasting HRV low, what you said had changed |
| `get_home_air` | The air in each room your room sensors are in (e.g. Airthings): the room where you sleep over each night's sleep window, every other room over the waking hours. Temperature, humidity, CO2, radon, VOC, particulates, pressure, light and sound where the sensor measures them, as lowest, median and highest values, shown as recorded and never judged |
| `get_daily_steps` | Steps counted each day, with the source each count came from and the mean of the last seven complete days. Each day is one source's count, never several devices added together; today's is marked as so far |
| `get_measurements` | Any of your measurement series over a range, several at once: morning readings, steps, weight, VO2max, FTP and threshold values, and every blood pressure reading grouped into sittings. Up to two years per series, within a budget per answer |
| `get_progress` | What has improved lately: FTP, power bests, VO2max, threshold speed, fitness, your heaviest sets, longest and farthest sessions, and changes in body mass, blood pressure, resting HR and HRV, reported as changes rather than verdicts. Blood markers and scans only with `labs:read` and `body:read` |
| `get_strength` | The strength session Orodell would prescribe now, estimated maxes, recent sessions |
| `get_profile` | Heart-rate anchors, FTP, weight, most recent blood pressure, strength equipment, test results, power curve |
| `find_exercises` | The strength exercise catalogue, searched by name or by the other names an exercise goes by ("RDL", "skull crusher"), by movement pattern or by muscle, with the equipment each one needs |
| `suggest_routes` | Routes you've done before that fit today's session |
| `get_patterns` | What your daily updates add up to: for each thing you can note about a night (drinks, late caffeine, a stressful day, a late dinner, a warm bath, a hot bedroom), how the next morning compared with ordinary nights, with the previous day's training accounted for, and whether there's enough to say yet. Also a running 14-night experiment and the ones on offer. Comparisons of your own nights, never a claim about cause. Needs `checkins:read` |
| `record_daily_update` | Records what you tell the assistant about this morning and last night: how you feel, what happened, or that it was an ordinary night; and, once your HRV has read lower than usual for a few weeks and Orodell asks "Has something changed?", what you put it down to. Today only; keeps anything you already noted in the app, and can't record an illness, an injury or a period start. It never changes today's session. Needs `checkins:write` |
| `get_lab_results` | Your blood test results: each marker over time against the lab's range and guideline limits, and whether a change is beyond normal variation. Needs `labs:read` |
| `record_lab_results` | Adds a blood draw and its results as the report prints them, after the assistant checks the values with you. It can't edit or delete results. Needs `labs:write` |
| `get_body_composition` | Your body composition scans: total and regional fat, lean and bone mass, body fat percent, visceral fat, and whole-body bone density, as your report gave them. Needs `body:read` |
| `record_body_composition` | Adds one scan as the report prints it, after the assistant reads every value back to you. It can't edit or delete scans. Needs `body:write` |

Prompts: **What should I do today?** (`todays-session`), **Review my week**
(`weekly-review`), **Record a lab report** (`record-a-lab-report`, needs
`labs:write`) and **Record a body composition scan** (`record-a-body-scan`,
needs `body:write`).

Full reference, with every argument: [TOOLS.md](TOOLS.md). Machine-readable,
with input and output schemas: [tools.json](tools.json).

## Your data and permissions

Every connection can see your training (`training:read`). Daily updates, lab
results and body composition scans are separate from it and from each other.
When you approve an assistant, **Allow everything, including permissions Orodell
adds later** starts ticked, with every permission below ticked under it so
you can see what that means; untick any one and you choose them one by one
instead. You can add or remove them later from a chat or in Settings:

| Scope | Lets the assistant |
| --- | --- |
| `training:read` | See your training, recovery, activities and profile |
| `today:write` | Tell Orodell about today: your time, equipment and sports you can't do. It can't change your training history |
| `equipment:write` | Switch which of your places your sessions are written for — your garage, a hotel gym — and add one just for today. It can't name or delete a place, or change your training history |
| `schedule:write` | Put sessions and strength routines on your calendar — a routine's exercises, sets, reps and weights included — and take them off again. It can't change your training history |
| `events:write` | Add and remove races and goals you give it. It can't make one an A race — that rebuilds months of your plan, and you do that in Orodell |
| `checkins:read` | See your daily updates: how you felt, what you noted about yesterday, including drinks and your cycle, and the patterns Orodell found |
| `checkins:write` | Record a daily update you give it. It can't change your training history |
| `labs:read` | See your lab results |
| `labs:write` | Add lab results you give it. It can't change or delete them |
| `body:read` | See your body composition scans |
| `body:write` | Add body composition scans you give it. It can't change or delete them |
| `strength:write` | Log strength workouts you did, save routines to your library, and correct or remove ones it logged or saved. It can't change a workout or routine you saved yourself, or anything else in your training history |

`schedule:write` covers sessions you've arranged and strength routines you've
chosen, and nothing Orodell prescribed: a withdrawn session stays on record,
marked withdrawn. A routine names exercises from Orodell's catalogue only, so
an assistant can't add an exercise of its own, and any weight it states is
shown to you in the strength runner before you lift, with a note when it's
well above what you've logged. `events:write` adds races and goals at B or C
only; making one your A race, editing it, or removing it stays in Orodell, so
an assistant can't restructure months of your plan or delete a race by
mistake. An event you linked to a race on orodell.com follows the race's
date. Every session or event an assistant adds is recorded as that
assistant's, and each assistant is held to a rolling limit on how much it can
schedule.

### Adding a permission later

You never need to disconnect and reconnect an assistant to give it more.

- **From the chat.** Assistants see every Orodell tool, including the ones
  you haven't allowed yet; those say they need your permission first. If you
  ask for something one of them does — "log the workout I just did":
  - **In Claude** (claude.ai, Desktop and mobile), Claude asks you to
    reconnect Orodell right there in the chat. Orodell's page opens with what
    Claude can already do still ticked and the one new permission ticked and
    named; tap **Allow** and Claude finishes what you asked.
  - **In other assistants**, the assistant gets back a link to Orodell. Open
    it, check which assistant and which permission it names, and tap
    **Allow**. Then tell the assistant to try again: it works straight away,
    in the same chat. The link only works when you're signed in to the Orodell
    account the assistant is connected to, and it adds that one permission
    and nothing else. **Cancel** changes nothing.
- **In Settings.** Under **Settings → AI assistants** (on the web and in the
  iPhone app), each connected assistant has a switch for every permission
  above, worded as on the approval page, and one at the top for **All
  permissions, including future ones**. Turning one on or off applies on the
  assistant's next request; turning the top one off keeps what the assistant
  can do now, each as its own switch. Seeing your training is always on while
  an assistant is connected; disconnect it to stop that.

If you allowed an assistant everything, a permission Orodell adds in a later
release is that assistant's as soon as it exists, and Today shows a short note
naming the assistant and what it can now do, with a link to switch it off.

Orodell keeps a record of when each permission was added or removed, and
whether that was when you connected, from a chat link, in Settings or by
"allow everything" reaching a new permission. It's included in your data
export.

An assistant you already allowed to schedule sessions can put strength
routines on your calendar too: they come under the same permission. To correct
or delete a lab result, to remove a scan, or to change or remove a race, use
Orodell on the web.

Body composition scans, including bone density, are measurements you
recorded. Orodell shows them back to you and nothing more: they are not a
diagnosis, a whole-body scan is not a diagnostic bone density test, and
nothing Orodell prescribes reads them.

- When you approve an assistant, Orodell shows who published it (or that it's
  unverified), where it will send you back to, and what it can do.
- What an assistant reads goes to that assistant's provider, and they handle it
  under their own terms.
- See assistants, change what each may do, and disconnect them any time in
  Orodell under **Settings → AI assistants**. Both work immediately.
- Orodell's recommendations are training guidance, not medical advice.
- Full details: [Privacy Policy](https://orodell.com/privacy) and
  [Terms of Service](https://orodell.com/terms).

## For client developers

The server follows the MCP authorization spec (2026-07-28):

- **Protected resource metadata:** `https://orodell.com/.well-known/oauth-protected-resource/mcp`
- **Authorization server metadata:** `https://orodell.com/.well-known/oauth-authorization-server`
- **Client registration:** Client ID Metadata Documents (preferred), or dynamic
  client registration at `/oauth/register`.
- **Flow:** authorization code with PKCE (S256 only). Include the `resource`
  parameter (`https://orodell.com/mcp`). Authorization responses carry `iss`.
- **Clients:** public only (`token_endpoint_auth_method: none`). Refresh
  tokens rotate. Revoke at `/oauth/revoke`.
- **Scopes:** `training:read` (every connection), plus the optional
  `today:write`, `equipment:write`, `schedule:write`, `events:write`, `checkins:read`,
  `checkins:write`, `labs:read`, `labs:write`, `body:read`, `body:write` and
  `strength:write`. A 401 names all twelve; the athlete chooses the
  optional ones on the consent page, and the token response's `scope` says
  what was granted. The athlete can add or remove optional scopes later
  without a new authorization, or allow every scope including future ones; a
  request's scopes are the grant's as it is at that moment, so a change
  applies to the next request with the access token the client already holds
  (the token's `scope` claim is what was granted when it was issued, not a
  limit). A refresh that sends a narrower `scope` gets a token held to it:
  later additions to the grant don't reach that token, removals still do. A
  refresh that sends no `scope`, or every scope, follows the grant.
- **Missing scopes:** `tools/list` shows every tool. A tool the grant doesn't
  cover has its description prefixed with "Needs the athlete's permission
  first; calling it returns a link." For most clients a `tools/call` for it
  returns a normal result with `isError: true` whose text includes a link to
  `https://orodell.com/settings/assistants/allow?grant=…&scope=…`: show it to
  the athlete, and retry after they allow it. Clients known to run step-up
  authorization on a tool call (today, Claude's
  `https://claude.ai/oauth/mcp-oauth-client-metadata`) get `403` with
  `WWW-Authenticate: Bearer error="insufficient_scope"` and a `scope` naming
  the grant's scopes plus the one needed instead; the consent page then opens
  with the grant's scopes ticked and the new one highlighted, and approving
  updates the same grant. A `prompts/get` for a prompt the grant doesn't cover
  (prompts are listed only when covered) gets the same `403` from every
  client.
- **Transport:** Streamable HTTP, stateless, on protocol 2026-07-28 and the 2025
  `initialize` handshake.

Registry name: `com.orodell/orodell` (formerly `lol.bodylab/body-lab`).

## Issues

Bugs, questions and tool requests: [open an issue](https://github.com/bodylab-lol/mcp/issues).
