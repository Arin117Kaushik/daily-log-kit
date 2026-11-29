# Cyberpunk theme

A theme kit for Daily Log. The app code is the same as the Valorant theme; only art, fonts and colours change.

Images and two fonts are not in this repo, because they belong to other people. `scenery.csv` lists every image with its Wallhaven link, and the font table below links each font. Your AI downloads them when it builds.

## Art rules

- Fan art only. No in-game screenshots, no official key art, no real city photos.
- Scenery only. The city is the subject; people appear only as small silhouettes. No character portraits.
- `scenery.csv` has 122 PC images (landscape, 1920 to 5K wide) and 46 phone images (portrait, at least 1080x1920). The `set` column says which.
- Download from the `wallhaven` link (or its API: `https://wallhaven.cc/api/v1/w/<id>` gives the full image path). Keep the `uploader` and `source` columns as credit.

## Logo study

Measured from the official Cyberpunk 2077 logo SVG on Wikimedia Commons.

| Part | What it does | Value |
|---|---|---|
| Word "Cyberpunk" | Hand-cut brush lettering, heavy right slant, strokes taper to blades. The C and K throw long tails past the word | Custom, no official font |
| Fill | Flat, never a gradient | Yellow `#FFF200` |
| Shadow | Same shape, cyan, offset down and right, no blur. This one move is most of the look | Cyan `#42C4DD`, about 0.03em right, 0.04em down |
| Glitch | Thin horizontal slices cut out of the letters, a few px tall | Scanline gaps |
| "2077" | Thin condensed numerals, wide tracking, sat on a circuit line with small nodes | Bahnschrift SemiCondensed, cyan |

Game UI colours often quoted by fans (not measured): yellow `#FCEE0A`, cyan `#00F0FF`, red `#FF003C`, near black `#0B0D12`.

## Type

| Job | Font | Licence | Where |
|---|---|---|---|
| Big titles, logo look | True Lies (Jonathan Harris). Closest downloadable brush face to the logo | Personal use only | [dafont.com/true-lies.font](https://www.dafont.com/true-lies.font) |
| Closer match, capitals only, no numbers | "Cyberpunk" by Lyon ArtZ | Personal use only | [fonts4free.net/cyberpunk-font.html](https://www.fonts4free.net/cyberpunk-font.html) (needs a manual click) |
| Numerals, dates | Bahnschrift SemiCondensed | Ships with Windows | Use `Bahnschrift` in CSS, fall back to Rajdhani |
| UI text, labels | Rajdhani (free stand-in for Blender Pro, the in-game UI face) | OFL, any use | Google Fonts |

True Lies has no small caps, so it reads best for one word or two. Use Rajdhani for everything else.

### Logo-style title (CSS)

```css
.cp-title{
  font-family:"True Lies";
  color:#FFF200;
  transform:skewX(-12deg) scaleX(1.15);      /* slant and stretch */
  text-shadow:.03em .04em 0 #42C4DD;          /* hard cyan copy, no blur */
  -webkit-mask:repeating-linear-gradient(180deg,#000 0 .42em,transparent .42em .46em);
          mask:repeating-linear-gradient(180deg,#000 0 .42em,transparent .42em .46em);
}
.cp-num{font-family:Bahnschrift,Rajdhani;font-stretch:semi-condensed;letter-spacing:.6em;color:#42C4DD}
```

On bright art, put a dark scrim behind the yellow title so it reads. Tune the mask so only two or three cuts cross each letter. One title per screen.
