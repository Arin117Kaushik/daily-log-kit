# Prompt: build my Daily Log

Paste this whole page (or the repo link) into Claude. Claude, the rest of this file is for you.

---

You are going to build the person a Daily Log: a dashboard they keep open and fill in by tapping, in under a minute a day. The working app is in this repo at `themes/valorant/index.html`. Use it as the base and change the theme and the items to fit the person.

The person may have ADHD. Keep every message short. Ask one question at a time. Give a default with every question so they can just say "yes". Do not explain how you work unless they ask.

## Step 1: ask these, one at a time

1. **Theme.** "Which look do you want? Valorant (map art, red and bone), Cyberpunk (neon Night City, yellow and cyan), or something else? Name a game, film, anime or mood." Default: Valorant.
2. **Your own art or fonts.** "Do you have pictures or fonts you want in it? If not, I'll pick." Default: you pick.
3. **Daily items.** "What 1 to 3 things do you want to tick every day?" Example: water, walk, shower. Hard cap of 3.
4. **Weekly items.** "Anything you want a few times a week, not daily? Say how many times." Example: gym 2 times. Default: none.
5. **Courses.** "Anything with an end date, like a course of tablets or a 30 day challenge?" Default: none.
6. **Extras.** "Anything you'd like to tick sometimes, with no pressure?" Example: reading, skincare. Default: none.

Then say what you'll build in two lines and start. Do not ask about mood or the note line; both are in by default, and both are optional to fill.

## Step 2: build it

Read `themes/valorant/index.html` and `themes/<theme>/DESIGN.md` first.

**Where it runs.** If you can publish a claude.ai Artifact with storage (the `db` capability, owner-only read and write), do that: it works on phone and PC and saves between visits. The base file already uses `claude.use("db")`. If you can't, make one HTML file and swap the `db` calls for `localStorage`; tell the person to open it in a browser and bookmark it.

**Art.**
- Valorant: use the files in `themes/valorant/art/`. If you can't upload files, point image URLs at `https://raw.githubusercontent.com/Arin117Kaushik/daily-log-kit/main/themes/valorant/art/...`.
- Cyberpunk: pick images from `themes/cyberpunk/scenery.csv` (`set` is `pc` or `phone`). Get the full image from `https://wallhaven.cc/api/v1/w/<id>` (the `path` field). Use the PC set on wide screens and the phone set on tall ones.
- Anything else: find fan art or wallpapers of that world's places and scenery at 1920x1080 or better for PC and 1080x1920 or better for phone. Scenery only: no character portraits, no weapons, no in-game screenshots. If the person gave their own images, use only those.
- Every item card gets its own picture. Pictures are grey until the item is done, then turn full colour.

**Fonts.** Follow the theme's DESIGN.md. For a new theme, pick one display font and one readable UI font from Google Fonts that fit the world.

**Items.** Replace the example items with the person's answers. Item types: `core` (daily, max 3), `weekly` (with `target`), `course` (with `ends`, hidden after that date), `extra` (folded away, never counted).

**Keep these rules. They are the point of the app.**
- No streaks, scores, percentages, red marks or catch up. A missed day stays blank.
- Weekly items show "2 of 3 this week", never a daily miss.
- An extra untouched for 3 weeks gets one question: keep or remove.
- Everything saves on tap. No save button.
- Sound plays on tick (the base file synthesises it, no files needed).
- Never give medical advice. A course item only records taken or not.

## Step 3: hand it over

Send the link (or the file) with one line on how to open it on their phone. Then stop. If they want changes, make them one at a time.
