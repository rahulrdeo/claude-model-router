# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project uses [Semantic Versioning](https://semver.org/).

## [1.4.2] - 2026-12-23

### Fixed
- **The first message of a desktop chat was misjudged.** The desktop app puts a hidden note of
  several hundred words in front of it, and the router scored the note as if you had typed it:
  "What is 2+2?" counted as 633 words and went to Sonnet at high effort. The note is now taken
  off before the message is scored, sent to the classifier or remembered as the last task. What
  Claude itself receives is unchanged.

### Removed
- The 1.3.0 rule that read a "simple" verdict as moderate when the rules scored the prompt high.
  It came from log entries distorted by the same note. The classifier's "simple" now stands.

## [1.4.1] - 2026-12-23

### Changed
- **Opus is for whole products and professional deliverables.** 1.4.0 set the bar too low: it
  told the classifier to rate advice, planning and calculations "complex". Those are now
  moderate (Sonnet). Complex means a web app, a game, a desktop or mobile app, an Excel
  workbook with macros, a professional presentation and similar, even when asked in one line.
  A question about an app, or a change to one part of it, is moderate.

## [1.4.0] - 2026-12-23

### Changed
- **The classifier's rating chooses the model, not the prompt's length.** A new task rated
  "complex" now runs on Opus at medium effort (`classifier.bands.complex` is 65–74, was 48–74).
  Before, a one-line prompt rated complex always landed on Sonnet, because its length put it at
  the bottom of the range. For the old behaviour, set the range back to 48–74.
- **The classifier rates the thinking an answer needs.** Its instructions described coding work
  only; they now cover calculations, logic, optimisation, planning and decisions, with one-line
  examples, and tell it to choose the higher level when torn.
- **When the classifier gives no answer** and the rules find nothing but the length to go on, the
  current model is kept. Before, a short prompt went to Haiku.

## [1.3.0] - 2026-12-23

A review of the router against a month of its own log.

### Fixed
- **A resumed chat forgot its task.** The chat's level lived only as long as the process, so
  after a restart "continue", or any short message, in a big Opus build chat went to Haiku. The
  level, the routed model and effort, and the last task are now kept with the transcript and
  come back on a resume. In a chat the router has no record of, a message that continues
  earlier work keeps the model, and the classifier is given the last task from the transcript.
- **Automatic handoffs repeated** each time a long chat was resumed. Now once per long chat.
- **`/clear` carried the old chat's level** into the new one.
- **Work stuck on Haiku.** A move up asked for by the classifier was held by the switch margin.
- **Complaints were too weak.** One that only the classifier recognises now moves one step up, as
  a keyword complaint does, and a task that had to move up a model stays there.
- **Harder follow-ups kept a small task's level.** They now rise to their own complexity.
- **"Simple" verdicts on Opus-sized prompts** went to Haiku; they are now read as moderate.
- **Short keywords matched inside words** ("it" in "items", "app" in "approve").
- **Test runs read as failed** when a test's name contained "error"; the runner's count decides.
- **Classifier timeouts on long prompts:** it is sent the first 2,000 and last 1,000 characters.
- A rate limit, an overloaded API or a network error no longer pauses routing.
- A message sent while a Keep warm ping ran was neither routed nor priced.
- The log named the wrong model and effort for `/route next` turns.
- **Prices:** one-hour cache writes cost 2x input (they were priced as five-minute ones, 1.25x),
  and Haiku costs five times more in chats over 100,000 tokens. Earlier totals are not recalculated.
- Sessions running side by side overwrote each other's all-time savings and log lines.

### Added
- Config: `context.keepModelAboveTokens` (100,000; 0 = off). In a bigger chat whose cache is
  still warm, the router lowers the effort but does not move to a smaller model, because that
  rebuilds the whole cache.

### Changed
- Needs Claude Code 2.1.354 or newer.

## [1.2.0] - 2026-11-15

### Fixed
- **"Continue" dropped to Haiku after a stopped turn.** The classifier
  read "Continue" as a new simple task, and the simple band (0–29) sent it to Haiku even
  though the task it continued was on Opus. A message that continues the last task now keeps
  that task's level:
  - feedback on it (as before);
  - a message of up to 4 words asking to continue (`context.continueKeywords`: "continue",
    "go on", "keep going", "yes", "do it"…);
  - any message of up to 4 words right after a stopped turn.
  Such messages do not enter the score history. A new short question after a finished task
  is still judged on its own.

### Changed
- The classifier's instructions say that "continue", "go on" and similar, also after a
  stopped answer, continue the previous task. When the last answer was stopped, the classifier
  is told so.

### Added
- Config: `context.continueKeywords`.

## [1.1.0] - 2026-11-15

### Added
- **Chat-size note.** While the cache is warm, the band under the prompt says once the chat
  reaches `handoff.warnAtTokens` (150,000 by default; 0 turns it off): every turn re-reads the
  whole chat, so a fresh chat with `/handoff` is cheaper. It is not shown while the cache is cold,
  where the existing handoff button already appears for big chats.
- **Token totals per turn.** Each `turn` line in `routing.log` has a `totals` object: input,
  output, cache reads, cache writes and their sum, so Haiku and Opus turns can be compared
  with the session percentage directly.

## [1.0.0] - 2026-11-15

The first consolidated release. It covers all changes from the original build through the
earlier 2.x numbering (up to and including 2.9.0). Earlier per-version notes were not kept.

### Added
- **Routing.** Each prompt is routed to Haiku, Sonnet or Opus with an effort level. Modes:
  `auto`, `recommend`, `manual`, `off` and `lock <model>`. `/route next <model> [effort]`
  covers one prompt only, and `/route effort auto|lock <level>` sets effort.
- **Classifier.** A Haiku classifier (low effort) reads each new message with the last exchange
  and judges its complexity, sentiment and whether it is feedback. Feedback inherits the task's
  level; negative feedback raises it. Complexity maps to a score band (`classifier.bands`):
  simple 0–29 (Haiku), moderate 30–64 (Sonnet), complex 48–74, architecture 65–74 (Opus medium).
  Opus high and xhigh come only from negative feedback, `/route next` or an effort lock.
- **Task types.** Build (webapps, sites, dashboards, tools), code, writing and general types,
  with a structure cap (bullets, file names, code blocks and stack traces add at most 20 points)
  and per-type ceilings (build, code and writing cap at 70, Opus medium at most).
- **Stickiness and escalation.** Model and effort stay put to protect the prompt cache, with a
  cool-down that starts only after a routed switch. Failed tests or API errors escalate the next
  prompt; the router falls back to the session model after a routed model fails.
- **Subagent router.** Subagent runs are routed too. A risk rule sends risky tasks (for example
  anything that could lose data or touch production, credentials or payments) to Opus at
  `subagents.riskyAt` (75%).
- **Savings.** Each answer and subagent run is priced from its real token counts, on the model
  that ran and on the one it replaced. The Savings pane (`/route savings`, with `reset`) shows
  the net saving for the session and all time, with the router's own calls taken off. The
  per-item ledger is `cost-ledger.jsonl`.
- **Cache clock.** A countdown under the prompt to when the chat's prompt cache goes cold, with
  the cost of a keep-warm ping and of going cold. The band shows the session's saving once
  something is priced (`savings.enabled` and the cache clock must be on).
- **Keep warm.** One setting, switched from the band or `/route warm [on|off]`, that follows the
  session you type in. It sends up to `cacheClock.maxPings` (2) pings per pause, starts by itself
  only for chats of at least `cacheClock.autoStartMinTokens` (50,000), and stops after
  `cacheClock.maxMinutes`. Every ping is recorded in the savings ledger.
- **Handoffs.** `/handoff` writes a detailed prompt for a fresh chat, with a Handoff pane offering
  Start new chat, Copy and Continue here. It is written automatically at `handoff.autoAtTokens`
  (250,000 by default). Secrets are redacted before anything is sent to the helper.
- **Recommend mode.** A dialog asks which model and effort should run a prompt. Every choice is
  logged (`accepted`, `picked`, `declined` or `dismissed`).
- **Configuration and logging.** A commented JSONC config at `~/.claude/model-router/config.jsonc`
  with defaults for every setting, a status line, `/route status`, and an optional decision log
  (`routing.log`, JSON lines) switched with `/route log on|off`.

### Changed
- The earlier `manual` mode (ask before a switch) is now `recommend`. A saved `manual` setting is
  migrated, and a config without a `configVersion` is read as the earlier format.

### Removed
- An unused earlier copy of the hooks module. It caused a type warning in `claude plugin validate`.

### Fixed
- The log's `ms` field no longer includes the time a recommend dialog was open.
- A session you had left kept pinging its cache until its limits ran out. Each session now records
  when you last typed (`active.json`) and checks it before every ping.
