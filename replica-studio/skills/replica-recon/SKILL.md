---
name: replica-recon
description: >-
  Reverse-engineers any app into a recon map: screen inventory, user flows,
  component list, inferred data model and a feature matrix, from public pages,
  screenshots, app store listings, help docs and the user's own account. The
  first step of the Replica pack. Use when the user says "clone this app",
  "reverse engineer X", "how does X work", "map out X", "what screens does X
  have", "I want to build my own version of X", "copy this app", or pastes an
  app's URL or App Store link and wants to rebuild it. 中文触发：克隆这个应用、复刻这个 App、仿一个 X、逆向分析 X、X 有哪些页面和功能、我想做一个 X 的自己的版本、拆解 X 的用户流程。这是本套技能的第一步。
---

# replica-recon

本技能来自 replica-studio 插件，为纯分析/写作流程，无需外部脚本。
工作根目录：当前会话的工作区。文中 `replica/recon.md`、`replica/screens/` 等
均相对该目录，等价于 `$PWD/replica/...`。跨技能调用按技能名，不用斜杠命令。

Everything else in the pack builds from what this skill writes. A bad recon
map means a bad clone, so take the time here.

Output goes in the user's project:

```
replica/recon.md        the recon map (template: recon-map.md in this folder)
replica/features.csv    the feature matrix (template: features.csv in this folder)
replica/screens/        reference screenshots of the original. Never shipped.
```

## The rules, before anything else

This skill rebuilds **functionality and UX patterns**, clean-room style. It
studies what the app does and how a user moves through it. It does not take
anything the app owns.

- **Public sources and the user's own account only.** Never log into an
  account that is not the user's, never ask for a password, never get past a
  paywall or a login by any trick.
- **Reading, not scraping.** No crawlers, no bulk downloads, no loops. If a
  browser tool is connected to the user's own browser, read pages at human
  speed with the user present.
- **No source code, no private APIs.** Do not read or save the app's
  JavaScript bundles, decompile its binary, or log its network calls to copy
  endpoints. Public API docs are fine to read.
- **Check the terms.** Some products' terms forbid using an account to build a
  competing product. If the user's account is under terms like that, say so
  and work from public sources only.
- **Screenshots are reference.** They live in `replica/screens/`, are used to
  compare layouts, and never go into the clone.

## Step 1: scope

Ask three things, or propose answers and get a yes:

1. **Which app, which platform.** Web, iOS, Android, desktop.
2. **Which slice.** "All of Notion" is not a project. "Notion's pages, blocks
   and sharing" is. Default to the core loop: the one flow users pay for.
3. **Who it is for.** The user's own business, a niche, a product to sell.

## Step 2: list the sources

Build a sources table first, with a URL on every row. In order of value:

| source | what it gives you |
| --- | --- |
| help center / docs | the most complete feature list there is, and the settings |
| pricing page | which features matter (they gate them) |
| changelog | what was added recently, what the team thinks is important |
| app store listing | screenshots of every key screen, the pitch, ratings |
| public walkthrough videos | real flows, click by click |
| marketing site | positioning, the core loop in their words |
| the user's own account | the real thing, every state, driven by the user |
| public API docs | the data model, almost for free |

## Step 3: screen inventory

One row per screen. IDs are stable: S01, S02... Every other file refers to them.

`ID | screen | route or how you get there | purpose | key components | states seen`

States matter: empty, loading, filled, error, permission denied, mobile. An
empty state you did not record is an empty state you will not build.

## Step 4: user flows

F01, F02... Each one is a goal and the screens it passes through:

```
F01 Guest books a meeting
    S07 booking page -> S08 pick a time -> S09 details form -> S10 confirmed
    edge: no slots this week, time zone differs, slot taken while filling the form
```

Count the clicks on the happy path. It becomes the number to beat.

## Step 5: components

Every repeated UI part: buttons, inputs, date pickers, modals, tables, toasts,
nav. Name, variants, states, which screens use it. This becomes
replica-design's component list.

## Step 6: inferred data model

Entities, fields and relationships, each with its evidence and a confidence:

```
Booking  id, event_type_id, start_at, end_at, guest_name, guest_email,
         status (confirmed | cancelled | rescheduled), answers (json)
         evidence: S09 form fields, S10 confirmation, help article "Cancel a booking"
         confidence: high
```

Mark guesses as guesses. replica-architect turns this into a real schema.

## Step 7: feature matrix

Write `replica/features.csv` (columns: feature, area, priority, original,
clone, notes). Priority is must / should / could. `clone` starts at `no` for
every row and gets filled in during the build. replica-diff scores it.

## Step 8: what cannot be cloned

List it honestly, as `skip` rows with a reason: licensed content (a music
catalogue, a stock library), the network and its users, data the app owns,
partner deals, hardware, regulated licences (banking, health). "Clone any
app" means the features and the flow, not what the app owns.

## Step 9: size it

Screens, flows, entities, and the hard parts (realtime, sync, payments,
calendar or email integrations, offline). Give a size: S (a weekend), M (a
few weeks), L (a quarter), XL (rescope it). No promises of a perfect clone.

## Output

`replica/recon.md` and `replica/features.csv`, then a five-line summary: the
core loop, screen and flow counts, the three hardest parts, what is out of
scope, and the next step: `技能 replica-architect`.

## 附：随技能附带的模板

下列模板已随插件分发，直接复制到工作区的对应路径即可；无需查找插件安装目录。


目标路径 `replica/features.csv`：

```csv
feature,area,priority,original,clone,notes
Sign up with email or Google,onboarding,must,yes,no,
Connect a calendar to read busy times,onboarding,must,yes,no,
Set weekly availability,availability,must,yes,no,
Create an event type (name length location),event types,must,yes,no,
Public booking page with open slots,booking page,must,yes,no,
Book a slot as a guest without an account,booking page,must,yes,no,
Confirmation email to both sides,notifications,must,yes,no,
Guest can reschedule or cancel from a link,booking page,must,yes,no,
Time zone detection on the booking page,booking page,must,yes,no,
Buffer time before and after meetings,availability,should,yes,no,
Custom questions on the booking form,booking page,should,yes,no,
Email reminders before the meeting,notifications,should,yes,no,
Video link added to the invite,integrations,should,yes,no,
Take payment at booking,payments,should,yes,no,
Team round-robin,team,could,yes,no,
Embed the booking page on a website,sharing,could,yes,no,
Analytics on bookings,analytics,could,yes,no,
Marketplace of third-party apps,integrations,could,yes,skip,their partner network is not part of the product you can rebuild
```


目标路径 `replica/recon.md`：

```markdown
# Recon map: {{app}} ({{platform}})

Scope: {{the slice being cloned}}
For: {{who the clone is for}}
Date: {{YYYY-MM-DD}}

## Sources

| # | source | URL | notes |
| --- | --- | --- | --- |
| 1 | help center | | |

## Core loop

{{one sentence: the thing users pay for}}

## Screens

| ID | screen | route / how to reach | purpose | key components | states seen |
| --- | --- | --- | --- | --- | --- |
| S01 | | | | | empty, filled, error |

## Flows

```
F01 {{goal}}
    S01 -> S02 -> S03
    happy path clicks: {{n}}
    edge: {{cases}}
```

## Components

| component | variants | states | used on |
| --- | --- | --- | --- |
| Button | primary, secondary, ghost, danger | default, hover, focus, disabled, loading | all |

## Inferred data model

```
{{Entity}}  {{fields}}
            evidence: {{screen IDs, help articles}}
            confidence: high | medium | guess
```

Relationships: {{User 1-n EventType, EventType 1-n Booking, ...}}

## Feature matrix

See `features.csv`. Must: {{n}}, should: {{n}}, could: {{n}}, skip: {{n}}.

## Out of scope (cannot or should not be cloned)

- {{licensed content, the network, partner deals, ...}}

## Size

Screens {{n}}, flows {{n}}, entities {{n}}. Hard parts: {{list}}. Size: {{S|M|L|XL}}.
```
