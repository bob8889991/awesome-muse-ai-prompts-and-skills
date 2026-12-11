# Awesome Muse AI Prompts and Skills

**[Try the free interactive web version: 205 Muse video prompts + 68 agent skills, searchable and one-click copy → musetopup.shop/resources](https://musetopup.shop/resources)**

205 production-tested Muse video prompts and 68 agent skills, organised for people who would rather copy a working structure than start from a blank box. Every prompt in [`prompts.json`](prompts.json) is exported in English with its category, duration, aspect ratio and structural breakdown, so you can filter the file locally, feed it into your own tooling, or read the full text in the web version above.

## What's inside

| Category | Prompts |
|---|---:|
| Boyfriend POV | 39 |
| Multi-shot beat cut (reference-sheet template) | 31 |
| Selfie and vlog | 28 |
| Chinese period and historical | 23 |
| Dance | 14 |
| Fantasy, animation and CG | 14 |
| Fashion portrait | 12 |
| One-liners and chat instructions | 12 |
| Long-form and multi-clip scripts | 11 |
| Documentary and landscape | 9 |
| Transitions and outfit changes | 5 |
| Cinematic and story | 5 |
| ASMR | 2 |
| **Total** | **205** |

The collection leans practical. Boyfriend-POV and selfie/vlog prompts show how creators keep one character consistent across cuts. The multi-shot beat-cut set is built around reference sheets: lock the face, outfit and props first, then describe each timed beat separately instead of asking for one long continuous action. Period-drama, dance, fantasy and fashion sets reuse the same skeleton — character, scene, props, storyboard, camera, style, audio, parameters, negative prompt — which is the single most transferable lesson in the dataset. When a generation drifts, it is almost always because one of those sections was left implicit.

## How to use a prompt from this list

1. Pick by structure, not by topic. A 10-second, five-beat template that works for a mirror selfie also works for a product reveal if you swap the props and keep the timing.
2. Keep the consistency block verbatim. The lines that pin face, hairstyle, outfit and accessories to a reference image are doing real work; deleting them to save characters costs you continuity.
3. Describe camera movement per shot. "Handheld phone, slight breathing sway, low angle" produces a different clip than a static tripod line, even with identical action text.
4. Always ship a negative prompt. Face swapping, extra limbs, flicker, watermarks and subtitles are the recurring failure modes across all 205 entries, and the negative block is where they are suppressed.
5. Match duration and aspect before you generate. Each entry records its intended seconds and ratio; forcing a 16:9 storyboard into 9:16 crops the composition the beats were timed for.

## Featured prompts

### Afternoon at home: floor mirror and black cat

- Category: Multi-shot beat cut (reference-sheet template)
- Format: 10s · 16:9
- Structure: sections: 人物 / 道具 / 场景 / 风格 / 音频 / 参数 / 负面提示词 · 5 timed beats

> Chinese prompt **Character:** The character's facial features, hairstyle, makeup, outfit, and accessories must strictly follow the [reference image]. In every shot, keep the face, figure, and clothing consistent; do not change the styling. **Scene:** The scene is a cozy home interior, with the character sitting on the floor. In the background on the left is a full-length mirror reflecting white wardrobe doors, a wood…

### Waiting for you at the door

- Category: Boyfriend POV
- Format: 10s · 9:16
- Structure: 4 timed beats

> Vertical 9:16, first-person boyfriend POV, apartment entryway at night. Overall a realistic iPhone everyday-life candid capture, quiet, relaxed, with warming ambiguity, and an intimate story feeling of "she has been waiting for you for a long time and has finally waited until you arrived." 0-2 seconds: The door is pushed open with a key, "you" walk into the entryway, the camera has realistic handheld phone shake, war…

### Friday morning in old Beijing, home-video style

- Category: Selfie and vlog
- Format: 30s · —
- Structure: —

> Create a 30-second ultra-realistic personal home-video-style video of a young Chinese woman spending a relaxed and pleasant Friday morning in an old residential neighborhood in the old city of Beijing. Use the attached image as the character reference, and ensure that her facial features, long black hair in a messy side ponytail, light blue fitted top, loose off-white trousers, black sneakers, silver necklace, and ov…

### Beat-cut hand dance against a white wall

- Category: Dance
- Format: 10s · 9:16
- Structure: sections: 禁止 · 8 timed beats

> 10 seconds, real-person live-action footage, the realistic texture of a phone on a fixed tripod, bright neutral tones, 9:16 vertical. A fixed camera position throughout with only slight natural shake, mainly medium close-ups to emphasize power and expression, with a plain room with off-white walls and a dark wood floor as the fixed background running through the whole piece. Real-time 1x speed throughout; slow motion…

### Fashion portrait at a car show

- Category: Fashion portrait
- Format: 15s · 9:16
- Structure: sections: 负面提示词 · 5 timed beats

> Generate this video: Generate a 15-second, 9:16 vertical, ultra-high-definition 4K, 30fps, cinematic realistic-portrait-quality fashion portrait short film. The subject of the frame is a young Asian woman of about 20-25 years old, with a high-end face, cool and aloof with a hint of youthful innocence, refined facial features that are not overly perfect, a smooth face shape, a natural nose bridge, full lips, and eyes…

### 15-second fashion lookbook MV

- Category: Transitions and outfit changes
- Format: 15s · 16:9
- Structure: 11 timed beats

> Based on the reference images, create a 15-second 16:9 fashion lookbook MV combining rapid outfit changes, magazine-style imagery and beat-synced transitions. This is not a narrative video. Core structure: Locked-off camera → text reveal → close-up → rapid viewpoint switches → hero ending Throughout the video, keep the same female character at the center of the frame. No matter how the outfits change, keep her facial…

### Sword dance in white on a bamboo-forest terrace

- Category: Chinese period and historical
- Format: —s · —
- Structure: —

> Ancient-style wuxia film texture: a young Oriental woman wearing a moon-white wide-sleeved cross-collar long dress, draped with a light cyan gauze outer garment, long black hair half-bound in a high bun, a silver hairpin and slender hair ribbons fluttering in the wind, holding a three-foot green-edged long sword, standing in the center of a stone platform in a bamboo forest wreathed in morning mist. Her expression is…

### Van Gogh's Starry Night, animated

- Category: Fantasy, animation and CG
- Format: —s · —
- Structure: —

> In the oil-painting style of Van Gogh's "The Starry Night," thick impasto brushstrokes clearly visible, the brushstrokes flowing with the image, cobalt blue and ultramarine as the dominant colors, chrome-yellow starlight and warm yellow window lights as accents, a swirling night sky, Post-Impressionism, canvas texture, cinematic light and shadow

### Fields in the drizzle, southern countryside

- Category: Documentary and landscape
- Format: 15s · —
- Structure: sections: 人物 / 场景 / 风格 · 4 timed beats

> Style: Cinematic realism, one continuous take, no cuts throughout, slow and steady camera movement. Soft diffuse light on an overcast day, fine drizzle, a faint thin mist over the fields, a fresh and warm color tone with a touch of 1990s southern-countryside nostalgia. Shot script: (0–3 seconds) Low-angle opening. On the left side of the frame is an old stone-built ditch, its edges covered in moss and weeds, tiny rai…

### Pebble on a riverside picnic mat, ASMR

- Category: ASMR
- Format: 10s · 9:16
- Structure: —

> On a picnic mat by the river, a gray-brown pebble sits in the center of a wooden tray. Its surface has natural mottling, its shape is rounded, and it looks almost identical to the real stones beside it. A young East Asian adult woman with an hourglass figure reaches out, picks it up, knocks on it tentatively, then cuts it open with a table knife. The thin, crisp chocolate shell cracks open, revealing ring after ring…

## Agent skills (68)

Skills are reusable instruction packs that teach an agent a repeatable workflow — reading synced health data, booking flows, document handling, media generation and more. The full text of each skill is readable in the [free web version](https://musetopup.shop/resources); the index below is the map.

| Skill | What it does |
|---|---|
| `apple-healthkit` | The user's synced Apple Health (HealthKit) data: daily metrics (steps, distance, calories, heart rate, HRV, VO2max), sleep sessions (stages, quality, efficiency), and workouts. |
| `artifacts/document` | Create, read, edit, or manipulate Word documents (.docx) and Word templates (.dotx). Use whenever a build task's artifact kind is document with the default docx output, or the task… |
| `artifacts/markdown` | Build or revise a plain markdown file (md) deliverable such as notes, a README, meeting minutes, documentation, or text the user will edit or paste elsewhere. Use whenever a build… |
| `artifacts/pdf` | Build, revise, or manipulate a fixed-layout PDF (report, guide, one-pager, printable document). Use whenever a build task's artifact kind is pdf, a document build's output format i… |
| `artifacts/presentation` | Build or revise a slide deck (pptx by default; pdf or html on request). Use whenever a build task's artifact kind is presentation, or the user asks for a deck, slides, or a present… |
| `artifacts/spreadsheet` | Create, read, edit, fix, or clean spreadsheet files (.xlsx, .xlsm, .csv, .tsv). Use whenever a build task's artifact kind is spreadsheet, or the task names a spreadsheet file and w… |
| `artifacts/testing` | Verify an artifact before delivering it - file deliverables (pdf, pptx, docx, xlsx, csv) and web artifacts alike. Use whenever a build is about to return a link, or a build task as… |
| `booking` | Primary entry point for direct flight, hotel, restaurant, or event-ticket transactions and for bounded live availability checks delegated by Travel Planning. Always use before prov… |
| `calendly` | View Calendly events and event types, and manage scheduling data using the Calendly CLI. |
| `device-data` | Read cached contacts and calendar events from Muse storage. Delete Muse's local copy of either source without modifying paired devices. |
| `duffel` | Use Duffel to search, book, pay for, or manage flights. Use Duffel to monitor an already booked flight's fare when the user directly asks for ongoing price monitoring. |
| `facebook-cli` | Use when the user provides a Facebook URL or asks to read personal posts, comments, reactions, friends, timelines, profiles, stories, feeds, groups, events, or saved items, or to d… |
| `flightaware` | Use for questions about a specific flight’s departure or arrival time, including “when’s my flight?” and confirmation of remembered times, plus flight status, delays, and cancellat… |
| `forget` | Remove a personal fact, preference, relationship detail, topic, or prior event from Muse's active memory and stop existing copies or automations from bringing it back. Use for expl… |
| `function-health` | Retrieve lab biomarker results and clinician notes from Function Health. |
| `generate_podcast` | Compose and deliver audio content: a podcast episode, briefing, or narrated summary, with one or more voices, as an MP3. For reading supplied text aloud verbatim, use tts. |
| `gmail` | Work with the user's Gmail: search, read threads, draft, send, reply, forward, unsubscribe from mailing lists, manage labels, and open attachments. |
| `goals` | Guidance for helping users create and accomplish goals. Read it before you create a goal for the user when no goal-creation contract is in context, and whenever you help with an ex… |
| `google-calendar` | Work with the user's Google Calendar: agenda views, event details, and scheduling changes. |
| `google-contacts` | Search, view, create, update, and delete the user's Google Contacts. |
| `google-docs` | Read, create, and edit the user's Google Docs. |
| `google-drive` | Work with the user's Google Drive: files, folders, uploads, downloads, and sharing. |
| `google-forms` | Read, create, and update the user's Google Forms, and read responses. |
| `google-health-connect` | The user's synced Google Health Connect data from their Android device: daily metrics (steps, distance, calories, heart rate, HRV, VO2max), sleep sessions (stages, quality, efficie… |
| `google-sheets` | Read, write, and manage the user's Google Sheets. |
| `google-slides` | Read, create, and edit the user's Google Slides presentations. |
| `google-tasks` | Manage the user's Google Tasks: lists, task details, creation, updates, and completion. |
| `granola` | Search and read Granola meeting notes and transcripts through Granola's OAuth-backed MCP server. |
| `healthex` | Use to connect HealthEx and ask questions about your medications, lab results, and other health records. |
| `image-search` | Search the web by text query for image URLs and source pages for feeds, artifacts, and visual references. Does not identify a supplied image or person. |
| `instagram` | Answer questions about Instagram posts and reels, including links the user shares, using post context, media descriptions, and visual inspection when needed. Read profiles, followe… |
| `instagram-messages` | Use this to interact with the user's Instagram messages. Read inboxes, threads, top recipients, filtered inbox views, DM search results, and send messages through `instagram-messag… |
| `magic-moment` | Make a "magic moment" video — turn a creator's talking-head recording into a vertical video preserving the source narration where their Muse story replays through artifacts and bri… |
| `media-library` | Search and inspect the user's photo library, including connected device galleries. Use for photo requests and whenever a photo could ground or personalize a response; lookups of up… |
| `messenger` | Work with the user's Messenger account: read call history; read and search contacts; read, search, and summarize conversations; send, react to, unsend, or edit messages; and messag… |
| `muse-early-access` | Use for questions about Muse's general early access program, requests to join it, checking or withdrawing a join request, and admission updates. |
| `muse-feedback` | Use for feedback and feature requests to the Muse team. Whenever your response tells the user you can't do a specific thing they wanted, or accepts them giving up on one, offer onc… |
| `muse-mail` | Manage Muse Mail. Use this skill for Muse Mail, mail forwarded to the mailbox, or the main agent's name plus mail. Route the user's inbox and generic sends to the user's account. C… |
| `muse_db` | Inspect database-backed Muse records for diagnosis and cross-table tracing when purpose-built product tools do not expose the needed state. |
| `notion` | Search, read, create, and update Notion pages via the Notion MCP. |
| `opentable` | Find restaurants on OpenTable, check availability, and make, change, or cancel reservations. Use for restaurant booking and live reservation data. |
| `outlook-calendar` | View, create, update, and delete events in the user's Outlook Calendar. |
| `outlook-contacts` | List, search, create, update, and delete contacts in the user's Outlook account. |
| `outlook-mail` | Read, search, send, reply to, and delete messages in the user's Outlook Mail. |
| `peloton` | Connect to Peloton to browse fitness classes, check schedules, and book workouts. |
| `philips-hue` | Control Philips Hue smart lights, rooms, scenes, and devices via the Hue Remote API v2. |
| `places-search` | Find, compare, and share details on physical places near the user or in a specified area, including restaurants, cafes, bars, hotels, parks, attractions, shops, and businesses with… |
| `plaid` | Use to connect Plaid and read linked financial accounts: metadata, balances, transactions, recurring transactions, liabilities, and investments. |
| `printify` | Use Printify to browse catalog data, manage shops and products, and review or create orders. |
| `self-awareness` | Ground self-referential answers in the agent's actual filesystem. Use when the user asks who the agent is, what it can do, what it knows, what it remembers, what it has built, what… |
| `share-ideas` | 'Publish a reusable native Muse Idea with idea.share when the user explicitly asks to share or publish an Idea or asks for a muse.ai/ideas link. Never offer it unprompted. Not for… |
| `shopping` | Use for any product or shopping question: find, reverse image search, shopping Instagram/Marketplace links, buy, compare, or evaluate real products with prices, images, and product… |
| `skill-creator` | Create or update a workspace skill: its description, structure, instructions, and supporting files. |
| `spotify` | Discover, search, and manage Spotify music, podcasts, and playlists, including deleting shows or episodes you created with Save to Spotify. |
| `subscription-status` | Answer questions about the user's Muse subscription, account or plan, current tier, usage, credits, remaining balance, quota, usage or rate limits, billing, reset timing, available… |
| `tailscale` | Set up Muse's built-in Tailscale connector, join a tailnet or Headscale network, check status, and reach private machines through the TCP tunnel proxy. Read for Tailscale, VPN, Mag… |
| `tessie` | Monitor a Tesla vehicle, inspect live state, and run explicit Tessie command endpoints. |
| `threads` | Read and manage the user's Threads account: profile, posts, feed, saved posts, activity, insights, social graph, search, trends, and a specific post by URL or ID. Can tune feed ran… |
| `threads-messages` | Use this to interact with the user's Threads messages: read inboxes and message threads, and send messages through `threads-messages-cli`. |
| `ticketmaster` | Search Ticketmaster events and seats with pricing. Returns Buy-now links to Ticketmaster checkout; it cannot complete a purchase itself. |
| `travel-planning` | Use this skill when an active or proposed trip needs planning, logistics, feasibility, entry or transit checks, itinerary work, or investigation of an airport process, immigration,… |
| `tts` | Turn supplied text into spoken audio, single or multi-speaker. For composed audio content (a podcast, briefing, or narrated summary), use podcast. |
| `voice-design` | Choose or design a new speaking voice when the user asks for a new, different, custom, invented, or generated voice. |
| `voice-selector` | Provides the static system voice catalog used by Jarvis. It does not define a user-facing workflow. |
| `wearable-device-skills` | Use when the user asks to discover, inspect, or invoke an agentic capability dynamically published by a paired phone or wearable, including device controls, app actions, camera or… |
| `wearables-comms` | >- |
| `wide-research` | Use when the user needs broad parallel research across many independent inputs with a shared output schema. |
| `withings` | Use when linking Withings or reading Withings body measurements, activity, sleep, workout, heart, and intraday data. |

## Data format

`prompts.json` is a flat array. Each record carries `id`, `title`, `category`, `seconds`, `aspect`, `structure`, `prompt_en` and the original author credit. No API key, no build step: load it with `jq`, pandas, or `fetch` and filter on category.

```bash
jq '[.[] | select(.category | test("Dance"))] | length' prompts.json
jq -r '.[0].prompt_en' prompts.json
```

## Related free tools

- [Muse token calculator](https://musetopup.shop/#calculator) — work out what your weekly usage actually costs on each plan.
- [Muse in your IDE: MCP and local gateway setup](https://musetopup.shop/api) — configuration guides for Cursor and Claude Code.
- [Local gateway downloads and docs](https://musetopup.shop/gateway)

## Credits and disclaimer

Video prompt collection originally compiled by apimodels (muse-video-prompts), used under CC BY 4.0; English translations and structure metadata added for this export. Individual prompt authors are credited inside `prompts.json`.

This is an independent community resource maintained by MuseTopUp. It is not affiliated with, endorsed by, or sponsored by Meta. Muse is a product of Meta; all product names belong to their respective owners.
