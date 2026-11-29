



# Debrief: DESIGN.md

Book 1 of [[Personal Books Plan]]. A nightly debrief of the day, mostly taps, under a minute.

Dial: ENERGY 2 / RHYTHM 2 / MOTION 1

Reading this as: a private nightly check-in, in a tactical shooter menu language, dial ENERGY 2 / RHYTHM 2 / MOTION 1.

## Source study

Captured with REA (`rea capture-browser-scenario`, headless Chrome, 1440x900 and 390x844) from the official Valorant site: home, agents, one agent page, maps, arsenal, news. Client notes are from memory of the agent select and collection screens, not captured.

What the site does, and what we take from it:

| Seen on the site | Why it works there | What Debrief takes |
|---|---|---|
| Two grounds only: deep ink navy and a warm bone off-white | Pages alternate between "night" (agents) and "paper" (arsenal, maps) | Ink ground, bone used as the "filled" state of a tile |
| One hot red, used on thin rules, index numbers, the main button | Red never fills big areas, so it stays loud | Red only on the date number, short rules and the save mark. Never on an empty or missed item |
| Heavy condensed caps for names, ending in a period: `BANDIT.` `CLASSIC.` | A name reads like a callsign, short and final | Item names in condensed caps with a period: `WATER.` `WALK.` |
| Tiny meta lines with double slashes: `TYPES // SIDEARMS` | A cheap, consistent grammar for metadata | Section labels: `CORE // DAILY`, `WEEKLY // 2 OF 3` |
| Items shown as a flat tile, object centred, name and meta below | The thing is the hero, no card chrome | Habit tiles: big name, small meta, flat fill, square corners |
| Huge index number on agent pages (`11.` in red, top right) | Gives each page a number to anchor the eye | The day number is the focal point: `29.` large, in red |
| Buttons with a 1px frame offset a few px outside the fill | Feels like a targeting frame | Primary action and keyboard focus both use the offset frame. This is the identity motif |
| Square corners everywhere, no shadows, no glass | Hard UI, reads as equipment | Radius 0 on everything except the mood bar pips (2px) |
| Stray tick marks and short red dashes scattered on the ground | Texture without a grid | One short red rule above each section label, nothing else scattered |

Not taken: logos, the wordmark, the Tungsten and DIN font files, the outlined giant ghost type.

## Art (v2, 2026-11-29)

Feedback: v1 read as a generic minimal app. Source: valorant-api.com, downscaled to webp in `art/` (67 files, 2.2 MB).

| Book part | Game screen it borrows | Art |
|---|---|---|
| Backdrop (v3) | Match loading screen | Custom painted map of a pink sandstone Indian city at dusk, made with FLUX.1-schnell (free, Hugging Face). Two cuts: `bg-pc.webp` 1920x1088 and `bg-phone.webp` 832x1472, picked by aspect ratio. Fixed behind the page, clear at the top, darkened below so text reads. The date sits on it like a loading screen title |
| Core and course | Agent select | Core: agent portrait, grey until locked, then the agent's own gradient colour floods in and the bar flips to `LOCKED IN`. Course: a player card |
| All core done | Round start | `ALL LOCKED IN.` banner with the offset frame. Not a score: it shows only for that day |
| Weekly | Collection screen | Weapon skin on its tier colour (Premium pink, Exclusive orange, Ultra gold), tier gem in the corner, slanted pips in tier colour |
| Mood | Skin tier gems | 5 tier icons, cool to warm: Select blue (rough) to Ultra gold (great) |
| Extras | Gun buddies | Hanging charm per extra, swings when ticked |
| Day strip | Spike plant diamonds | Rotated squares |

Each item has an `art` field. In Loadout, tapping the picture cycles to the next one.

## v4 (2026-11-29): scenery only

Feedback: no agents, guns, buddies or player cards. Art is backgrounds only.

- Backdrop covers the whole page, fixed, one map per day from 13: the custom Jaipur painting (own phone cut) plus 12 official map loading-screen splashes (Lotus, Ascent, Sunset, Haven, Abyss, Breeze, Pearl, Fracture, Corrode, Split, Icebox, Bind). Fan art search (Wallhaven, ArtStation) turned up mostly characters, so loading-screen art won.
- Panels are smoked glass (ink at 74%). A locked-in tile turns clear, so the map shows through it: the reward is the art.
- Weekly rows: left edge and pips in a skin-tier colour. Mood keeps the 5 tier gems.
- Header is one row: date left, Loadout right. Save status is a toast bottom right.
- PC (960px and up): two columns, date, mood, note and extras on the left (sticky); lock in, weekly and done-elsewhere on the right.

## v5 (2026-11-29): strict grid, art on every item

Feedback: v4 had blank space, uneven alignment and empty boxes.

- One panel style for every section: smoked ink, 1px line, same padding, same title bar (red tick, title left, one short label right).
- 8px unit. Phone gap 16, PC gap 20. Same inner gap inside every panel.
- PC (1024+), fits one 1440x900 screen: header row (date, 7-day strip, Loadout), lock-in row (all dailies on one line), then three equal-height panels (This week, Mood with the note, Extras).
- Phone: same panels stacked, lock-in still one row of 4.
- Art: 27 scenery-only Valorant player cards (no agents, no guns), each in three cuts: tall for lock-in cards, wide for weekly rows, square-ish for extras. Grey until done, full colour when done. Each item picks its card in Loadout (tap the thumbnail). Files in `art/c/`.

## v6 (2026-11-29): dashboard

Feedback: v5 read as a web page, the owner wants a dashboard to leave open, like a Notion home page (cover banner over a grid of widget boxes).

- App shell: sidebar on PC (logo, Today, Log, Loadout), tab bar on phone. Hash routes `#today`, `#log`, `#loadout`.
- Today on a 12-column grid: cover (live clock, greeting, day's map, date, progress diamonds) + Mood (gems, 14-day bar trend) / Lock in (all dailies in one row) + Calendar (month, mood-coloured diamonds, tap a day) / This week + Record (14-day habit grid) + Note (input, last 3 notes) / Extras + Done elsewhere.
- Page background is the day's map blurred; the cover shows it sharp.
- Art: HD crops cut from the 1920 to 4K map art: two tall crops, one wide strip and one 4:3 crop per map, 13 maps (`art/hd/`). Items store an art id like `lotus-1`.
- Icon: angular D, bone bar plus red bowl (`icon.svg`, PNGs at 512, 192, 180). Gallery thumbnail `thumb.png`.
- Artifact title is "Daily Log".

## Sound (v2)

Synthesised with Web Audio, no files. Lock in: low thump, blade swish, two bright pings. All locked in: rising four note sting. Untick: soft low blip. Always on, no toggle (v3).

## Clutter rule (v3)

Section titles only, no `A // B` sublabels. Save status fades after 2.5s. The laptop section only appears when it has something. Weekly rows show pips and `2 of 3`, nothing else.

## Colour

| Token | Value | Job |
|---|---|---|
| `--ink` | `#0E1620` | Ground. Filled at night, before bed, so a dark ground is the reason, not "dark looks tech" |
| `--ink-2` | `#18232F` | Empty tile surface, inputs |
| `--line` | `#3A4856` | 1px tile borders |
| `--bone` | `#EBE6DC` | Text on ink, and the fill of a done tile |
| `--mute` | `#9AA6B2` | Meta lines (contrast 7:1 on ink) |
| `--signal` | `#FF5247` | The one accent. Date number, section rules, save mark, focus frame |

Single look, dark only. A done tile flips to bone with ink text: the "lock in" moment. Undone stays as an outlined ink tile. There is no third state, so a skipped item looks the same as an untouched one.

## Type

All Google Fonts, SIL Open Font License.

- Display: **Anton**. Tall, heavy, condensed caps. Closest open face to a callsign name. Used for item names, the date and section titles only.
- Body: **Barlow**. A DIN-like grotesk, readable at small sizes, fits the equipment feel.
- Labels: **Barlow Condensed** 600, caps, letter-spacing 0.08em, for the `A // B` meta lines.

Scale: 72 / 32 / 22 / 16 / 13 px.

## Layout

One column, phone first, max width 560px, centred on PC. Top to bottom in the order the day is reviewed:

1. **Day strip.** Last 7 days as square slots. A logged day is a bone square, a blank day is an outlined square. Tap one to open it. Today is framed. Nothing is ever red here.
2. **Date.** `29.` huge in red, `SUN // NOV` beside it.
3. **Core.** Up to 3 square tiles in one row, like an agent select row. Tap to lock in.
4. **Course.** Same tile, with `ENDS 12 DEC` meta. Hidden after its end date.
5. **Weekly.** Wide rows: name, then pips `▮▮▯` and `2 OF 3 THIS WEEK`. Tapping marks today. No daily miss is ever shown.
6. **Mood.** One 5 step segmented bar (like a weapon stat bar): ROUGH, LOW, OKAY, GOOD, GREAT. Optional.
7. **One line.** A single text input. Optional.
8. **Auto.** `FROM THE LAPTOP`: finished tasks and spending, written by a Claude session. Read only. Empty says so plainly.
9. **Extras.** Folded by default, a `<details>`. Chips, never counted anywhere. An extra untouched for 21 days shows one inline question: keep or remove.
10. **Loadout.** Edit items: name, type, end date, weekly target. Core capped at 3.

Rhythm: tiles (3) then rows (5) then a bar (6) then text (7, 8). Each block has its own shape, so the page does not repeat one template.

## Motion

MOTION 2 (v2). Only taps cause motion: tile flash and stamp on lock in, gun kick on weekly, buddy swing on extras, banner rise when all core is done. Nothing loops. All off under reduced motion.

## Rules it must keep

- No streaks, scores, percentages, red boxes or catch up anywhere, including the day strip.
- Saves on every tap. No submit button.

## Data

`db` capability, owner only (`rules: [{path:"", read:"owner", write:"owner"}]`).

- `config/main`: `{items:[{id,name,type:"core"|"weekly"|"course"|"extra",target?,ends?,added}]}`
- `days/<YYYY-MM-DD>`: `{done:[ids], mood:1-5|null, line:"", updated}`
- `auto/<YYYY-MM-DD>`: `{tasks:[string], spend:[{payee,amount}]}`, written by a Claude session through ArtifactData
- `extras/<id>`: `{lastAsked}` for the 3 week question
