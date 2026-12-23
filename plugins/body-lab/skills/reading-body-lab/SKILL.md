---
description: Use when answering questions about the user's training, recovery, activities, strength or fitness from Orodell — which Orodell tool to call, and how to read and present its numbers.
---

# Reading Orodell

Orodell prescribes one session a day from the athlete's training load and
morning recovery signals, and cites the metric behind each call. Most of its
tools read. The ones that write (scheduling a session or an event, telling
Orodell about today, logging a strength session, recording lab results or a
body scan) each need a permission the athlete granted when connecting, and an
assistant uses them only when the athlete asks.

## Which tool

| The question | Call |
| --- | --- |
| What should I do today? Should I rest? Why that session? | `get_today` |
| How's my training going? Am I overdoing it? Compare weeks | `get_training_status` (`days` 28–365) |
| What pace is hard for me? My critical speed | `get_training_status`'s `criticalSpeed` |
| How long until my race? Why is today easier before it? | `get_today`'s `nearestEvent` (also in `get_training_status`) |
| What did I do? How did a particular session go? | `list_activities`, then `get_activity` with its `id` |
| Sleep, HRV, resting heart rate, "am I recovered" | `get_recovery` (and `get_today`'s `readiness`) |
| How much have I moved outside training? Steps lately | `get_daily_steps` |
| How has my weight / blood pressure / resting HR moved? One series against another, over a chosen range | `get_measurements` |
| Anything I should know today? Is my sleep OK? | `get_today`'s `notes` |
| Does drinking / late coffee / stress show in my readings? What have my daily updates found? | `get_patterns` (needs the athlete to have allowed daily updates) |
| "I had three beers last night", "feeling wrecked today" | `record_daily_update`, after checking with the athlete what to record |
| Lifting: what weights next, recent sessions, estimated maxes | `get_strength` |
| Blood tests: how's my ferritin, what did my last panel show | `get_lab_results` (needs the athlete to have allowed lab results) |
| Record this lab report | `record_lab_results`, after reading every value back to the athlete and getting their yes |
| Zones, FTP, max/resting HR, test results, power curve | `get_profile` |
| Is my FTP right? My critical power | `get_profile`'s `powerCurve.ftpCheck` and `criticalPower` |
| Which exercise is which | `find_exercises` |
| Where to ride or run today | `suggest_routes` |

Call `get_today` first when the date, time zone or display units matter: it
returns the athlete's local `date`, `timezone` and `units`.

## Today's notes

`get_today`'s `notes` are what Orodell's timeline calls out, exactly as the
athlete sees them in the app, less any they've hidden. Most days there are
none.

- Pass a note on in its own words. Its `text` states the numbers and, for a
  guideline, who the guideline is for.
- `kind` says what to do with it:
  - `insight`: something the athlete can act on.
  - `observation`: today's plan already accounts for it, so don't tell them
    to act on it a second time.
  - `milestone`: a new best or a first.
  - `gap`: missing data that makes today's plan generic.
- Congratulate only where `improvement` is true.
- Don't name a condition, diagnose, or advise beyond the note. When you
  discuss a sleep note, include its `detail`: that's where the one sentence
  about raising it with a doctor lives.

## Daily updates and patterns

`get_today`'s `dailyUpdate` only says whether today's check-in is waiting;
the answers themselves need `checkins:read`.

- A `get_patterns` card compares one person's nights. Pass on its `text` and
  `cantTell` together, as written. Never say a habit caused a reading, and
  don't stretch a card into advice it doesn't give.
- `state` decides what can be said: `collecting` and `unclear` mean there is
  nothing to conclude yet; `no_difference` is a real answer, not a failure.
- Record only what the athlete says, after checking with them. Never infer
  drinks, stress or anything else from their readings.

## Reading the numbers

- Fields carry their unit: `durationS` seconds, `distanceM` metres,
  `elevationGainM`, `weightKg`, `avgPowerW`, heart rates in bpm. Convert to
  the athlete's `units` (`metric` or `imperial`) when you talk to them. Say
  "45 minutes", not "2700 seconds".
- Dates like `2026-09-13` are days on the athlete's own calendar. Instants
  are UTC. Show times in their `timezone`.
- Training load is on Orodell's own calibrated scale. It's comparable across
  the athlete's activities, not with other apps' numbers. Each session's load
  uses the heart-rate settings in effect on its own date, so a new max or
  resting HR, or a new threshold test, changes loads from then on and leaves
  earlier ones as they were.
- `ctl` is fitness (42-day weighted load), `atl` fatigue (7-day), `form` =
  ctl − atl, `acwr` the acute:chronic ratio (null until there's enough
  history). Readiness `band` is green, amber, red or unknown. Green
  means the morning readings sit within normal day-to-day variation of the
  athlete's own baseline, not that they're above it; a hard session on a
  green morning is as planned. That baseline is the four weeks of mornings
  before the last seven (two months when four weeks hold too few readings),
  the length the HRV-guided training studies used.
- Quote `readiness.scoreOutOf100`, the score as the app shows it: 0 to 100,
  with 50 the athlete's usual and Ready from 38, so 50 is an ordinary morning
  and not a poor one. Don't quote `readiness.score`, the same number from −1
  to +1. For a new athlete, until a contributor has a `usual` or time asleep
  scores, 50 isn't their usual yet. It's Orodell's own score, not a device's
  sleep or energy score. A morning at 38 or more can still be amber when
  `restingHrRaised` holds it there: go by `band`.
- `readiness.hrvChange` (and `get_recovery`'s `hrvChange`) is set only during
  a lasting HRV low, once the athlete has said what they put it down to: a
  move or altitude, a new device or how it's worn, being unwell or a
  medication, a hard block of training, life stress, or nothing. It explains
  the reading; it never changes the band or the session. Mention it when
  talking about their HRV, without judging the cause. If Orodell is asking
  and the athlete tells you, record it with `record_daily_update`'s
  `hrvChange`; `HRV_CHANGE_NOT_ASKED` means there's no such stretch now.
- `excludedActivities` above zero means some sessions had no heart rate,
  effort rating or duration to score. The metrics read low; say so.
- A reading, target or anchor that's `null` is unknown, not zero.
- In `get_recovery`, `sleepMinutes` is minutes asleep on the night that ended
  that morning, awake time excluded; say it as hours and minutes. It's a
  separate reading from `sleepScore`, the device's 0–100 score. Readiness
  uses the score, not the minutes. One night can have either or both.
- In `get_daily_steps`, each day is one device's count, never several added
  together, and a day without a count is absent, not zero. A `partial` day
  (today) is a count so far: say "so far", and don't compare it with whole
  days. Quote `mean7` with `mean7Days`, the number of days it covers. A
  `whoop` count is a WHOOP cycle, which runs from one sleep to the next, dated
  by the morning that sleep ended. `seriesSource` is the device every day's
  count comes from: the athlete's choice (`chosenSource`), or while they
  haven't made one, the one with the most counts. Steps include recorded
  sessions, and nothing in the prescription reads them, so don't explain a
  session by them.
- In `get_measurements`, ask only for the series the question needs:
  series × days is capped at 1,500, and over that it refuses with what would
  fit. Each series is newest first, and a day without a value is absent. A
  series that wasn't asked for is `null`. A dated value (weight, VO2max, FTP,
  threshold HR or speed) marked `carriedForward` was measured before the
  range and is the value in effect when the range begins; say when it was
  measured. Blood pressure comes as sittings: the average of readings taken
  within 15 minutes, with every reading kept. Read blood pressure back as
  numbers only. Never call one high, normal or healthy, never name a
  category or threshold, and send questions about it to a clinician.
- `nearestEvent` is the athlete's nearest A event: its `name`, `daysUntil`
  (negative once it has passed) and `phase`: `build`, `taper`, `event_day`
  or `recovery`. In `taper` and `recovery`, `totalDays` is the window's
  length. Lighter sessions in those phases are deliberate. Explain them from
  the phase and the `rationale`, not as a sign the athlete is falling behind.
- `criticalSpeed` (in `get_training_status`) is running only. Speeds are
  metres per second: say them as pace in the athlete's `units`, always with
  the ±, which comes from GPS error. Use `fit.today` when it's there;
  `fit.seaLevel` is faster than the athlete can run at altitude, so say
  which it is. A change under 5% between two readings is noise. When `fit`
  is null, `refusal.reason` says why: pass that on rather than estimating a
  pace yourself. `deviceThreshold` is a watch's lactate-threshold estimate,
  shown for comparison: never offer it as a target or as their critical
  speed.
- FTP: `get_profile`'s `powerCurve.ftpCheck` is the check to quote.
  `floorW` is the lowest FTP recent riding supports, read from a critical
  power fit (`basis: critical_power`) when one qualifies, else from the
  20-minute best (`best20`); `contradicted` means the athlete's FTP is under
  it. Name its `windowDays`. `impliedFtpRangeW` is the 88–95% of the
  20-minute best that FTP usually falls in (recreational to well-trained
  riders): give it as a range, never one number, and don't call an FTP
  inside it wrong. `criticalPower` is null when the recent hard rides don't
  support a fit; don't estimate one yourself.
- In `get_activity`'s `adherence`, a block with `scoredBy: speed` was a
  short rep (under about 3 minutes) held to the pace it was given, because
  heart rate can't reach a band that fast. It was judged on speed, so its
  heart rate isn't a miss. A short rep with nothing to judge it by (no
  distance recorded) is unmeasured, not failed: say that rather than
  quoting a percentage. `get_weekly_review` calls such a session
  `unmeasured`.
- In `get_activity`, a run's `speedBests` are its fastest averages over each
  duration, `raw` as recorded and `gap` grade-adjusted. Say them as pace.
- When more than one source recorded the same session, `list_activities`
  shows it once, and `get_activity` lists the other copies in
  `alsoRecordedBy`. An activity whose `duplicateOf` is set is one of those
  copies: the session it points to is the one that counts. Don't present a
  copy as a separate workout.

## Presenting it

- Lead with the answer, then the numbers that support it.
- Use Orodell's `rationale` for the "why". Don't invent reasons it didn't
  give. If you disagree with its call, say it's your view and why.
- This is training guidance, not medical advice. For pain, illness or
  anything that sounds like injury, suggest a professional.
