---
name: chat-title-labeling
description: Organize crowded chat or task lists using concise, searchable labels embedded in chat titles. Use when users say chats or tasks are hard to navigate, ask to label or group project chats, establish title naming conventions, batch-rename conversations, or improve search and revisiting in tools without native labels, folders, or tag views. Also use when explicitly invoked as $chat-title-labeling.
---

# Chat Title Labeling

Create a small, visible title-label system that works inside the host product's
existing chat list and search. Treat it as an organizational convention, not a
claim that the host supports native tags or folders.

## Trigger and invocation

Use this skill when the user expresses a recurring navigation problem, for
example: “对话太多怎么整理”, “给聊天加标签”, “给项目内任务分类”,
“建立标题命名规范”, or “批量给对话改名”. It may be selected automatically
for those requests, and can be explicitly invoked with `$chat-title-labeling`.

Do not force this workflow for an ordinary one-off rename. Do not rename a
batch of existing chats until the user has reviewed and explicitly approved a
proposed old-title → new-title mapping.

## Diagnose the constraint

1. Confirm whether native folders, labels, status views, pins, archives, and
   search already exist. Do not state that a capability is absent unless it has
   been checked or frame it as "no documented way found."
2. Use title labels only when they preserve the user's normal navigation: the
   user should still select the original chat from its ordinary list.
3. Do not recommend this convention as a substitute for a feature when the
   user specifically needs hierarchical collapse, multiple independent labels,
   color coding, or automatic two-way synchronization.

## Design the label set

1. Infer labels from the user's recurring workstreams, not the accidental
   wording of individual chat titles.
2. Propose four to six mutually understandable labels. Prefer one primary label
   per chat; a title label is not a database taxonomy.
3. Default to one distinctive colored Emoji followed by a short fixed label at
   the start of every title, such as `🧭〔Research〕`, `🛠️〔Build〕`, or
   `🧪〔Review〕`. Preserve the original outcome-oriented title after the
   prefix. The Emoji is for visual scanning; the text label remains the
   searchable key.
4. Keep the vocabulary portable across projects. If a domain needs an extra
   label, explain why it cannot fit the common set before adding it.

Default cross-domain set:

- `🧭〔Explore〕` discovery, research, feasibility, options
- `🛠️〔Build〕` creation, implementation, design, production
- `🧪〔Review〕` evaluation, analysis, testing, critique
- `📚〔Learn〕` study, reading, explanation, skill building
- `⚙️〔Maintain〕` setup, troubleshooting, upkeep, administration

Replace labels only when the user's language, domain, or screen width makes a
different compact set clearer.

## Preserve visual color contrast

1. When several labels will coexist in the sidebar, choose Emoji whose dominant
   hues are easy to distinguish at a glance. Do not rely on the label text alone.
2. Avoid assigning visually similar blue, teal, gray, or neutral Emoji to
   different high-frequency categories. Inspect the actual title list after a
   batch rename and revise the Emoji if the groups still blur together.
3. Prefer a strongly separated palette for recurring categories. For example,
   use `🔍〔探索〕` for blue exploration, `🧰〔维护〕` for red maintenance,
   and `💜〔陪伴〕` for purple companionship; preserve any established project
   Emoji when it remains visibly distinct.
4. Treat Emoji appearance as platform-dependent: the color is a visual aid in
   title text, not a guaranteed native color label.

## Deliver a usable convention

Return, in this order:

1. A one-sentence boundary: title labels are visible naming markers, not native
   tags.
2. The proposed label vocabulary with brief meanings.
3. A small before-and-after list using the user's actual titles when supplied.
4. A usage rule: by default, label once when creating or revisiting a chat;
   do not demand retrospective relabeling of every historical chat. If the
   user explicitly wants all existing chats organized, first inventory them,
   then present the mapping for approval before making batch changes.
5. Existing host features that complement the convention, such as pinning
   current work and archiving completed work. When the host has sidebar
   search, tell the user to type the exact title prefix (for example,
   `〔Review〕`, `〔Learn〕`, `〔评〕`, or `〔学〕`) in that sidebar search to
   find chats in the same workstream.

Use exact, copyable title examples. Preserve meaningful title text rather than
replacing it with generic categories.

## Avoid false promises

Do not imply that prefixes create native colored labels, nested groups,
filters, cross-device synchronization, or changes to the host sidebar. The
Emoji is a colored glyph in plain title text, not a host-rendered tag or an SVG
icon. Do not build a second tracking system unless the user explicitly asks
for one. If a user asks to rename many chats, present the proposed mappings
first and obtain approval before changing titles.
