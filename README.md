My personal website and portfolio
=======

Drummer, producer, animator and graphic designer, and a mechanical engineer by day. Live at [www.danielhjerppe.com](https://www.danielhjerppe.com), hosted on GitHub Pages.

The whole site is a single `index.html` with no build step. Cover art and photos live in `images/`.

# The design #
- **Type**: everything is set in EB Garamond. Headings are squeezed to 80% width (`--sq` in the CSS), like Apple's 90s Garamond.
- **The big name** always fills the full width. Letters widen and take on colour under the pointer (or a finger) while the others squeeze, and on load a wave runs through it, rests at a random letter, and moves on when you scroll or click. `WAVE` is how many seconds the whole run takes. `STRETCH` sets how wide a letter gets and `REACH` how many letters join in.
- **Page colour**: the page is tinted by the cover under the pointer, or the one mid-screen on touch screens, and by the letters of the big name. The strength is set with `--amb-l` (lightness) and `--amb-c` (colourfulness), separately for light and dark.
- **The signature** in the top bar is my own lettering, traced to SVG. Scrolling writes it: it starts when the big name leaves the screen, is complete when "Selected work" reaches the top, and is erased again on the way up. The strokes in its `<mask>` set the writing order and timing.
- **The grid** repeats a seven-card pattern of large and small covers, so a card's size depends on its place in the list.

# Adding work #
Every card is an entry in the `WORK` list near the top of the script in `index.html`. Copy the commented-out template at the end of the list:

```js
{artist:"Artist",
 title:"Title",
 year:2026,
 roles:["Drums","Mixing"],
 playlist:"",
 img:"images/artist_-_title.jpg",
 btnLabel:"",
 embed:"",
 fav: false,
 stack:"",
 note:""},
```

| Field | What it does |
|---|---|
| `roles` | Credits shown on the card. Each role becomes a filter with a count, so you can add new ones (e.g. `"Mastering"`). |
| `img` | Path to the cover in `images/`. Leave it empty to show a generated placeholder. |
| `note` | Text in the details view. HTML like `<b>` and `<br>` works. |
| `embed` | Player in the details view: a Spotify, Apple Music, Bandcamp, YouTube or Vimeo embed URL (see Players below). |
| `embedH` | Optional player height in pixels (the default is 175). Not used for videos. |
| `playlist` / `btnLabel` | A button that links out, with optional custom text ("Listen to the record!" by default). |
| `fav` | `true` tilts the card and gives it a glow in the cover's own colour. |
| `glow` | Optional fixed glow colour for a `fav` card, e.g. `"#3d4bd6"`. |
| `stack` | Groups cards into a stack (see below). |

The list is shown in the order it's written, newest first.

# Players #
A card opens into a full-screen view in a colour picked from its cover. The strength is set with `--sheet-l` and `--sheet-c`.

- **Music** (Spotify, Apple Music, Bandcamp): the details view shows the cover on the left and the player under the note. A tall player, like an album track list, keeps its full height and the text column scrolls.
- **Videos** (YouTube, Vimeo): the details view puts the video on top at 16:9, sized to the screen, with the text in two columns underneath.
- **Bandcamp**: use the `bandcamp.com/EmbeddedPlayer/album=…` URL from Bandcamp's share/embed dialog. Its background and link colours are set to match the light or dark theme automatically, so the colours in the URL don't matter. Bandcamp players aren't sandboxed, because browsers can block their cookies when they are. Safari's tracking prevention can still block the player on the live site (it works on a local server), so give Bandcamp cards a `playlist` link to the album page as a backup. For Bandcamp cards the button is shown above the player.

# Stacks #
Cards with the same `stack` name are shown as one slightly messy pile, placed where the newest of them would be. Clicking the pile opens a frosted glass panel with all the cards, and Esc, Close or a click outside puts them back. The stack name is the pile's title.

- The cards don't need to be next to each other in the list.
- A card can only be in one stack.
- Filters apply inside stacks. If only one card of a stack matches a filter, it shows as a normal card.
- The title has a hand-drawn underline in colours picked from the stack's covers, sorted like a rainbow and drawn anew on each opening (`underline` and `rag` in the script). `--frost` sets how solid the glass is.
- The count badge gets a random colour from the site palette on each load.

# Other settings #
- Covers look like record sleeves, and their finish follows the `embed`: cards with a music player are slightly worn, cards with a video have only the shadow, and cards without a player have a light sheen. In the CSS, `--wear` sets how worn they look (0 turns it off) and `--sleeve` is the shadow. The wear is one texture, `images/wear.webp`, turned or flipped for each album.
- `PORTRAIT`: path to the profile photo.
- `MAIL_USER` / `MAIL_DOMAIN`: the contact email, split in two so it isn't written out in the page source.
- `PAL`: the palette (light and dark versions) used for hover colours, the signature, the active filter, stack badges and the page tint from the big name. The same colours are also in the CSS as `--p0` to `--p4` (for the letters and the role links in the intro), so change both.

# Previewing locally #
Run a local server in the project folder:

```
python3 -m http.server
```

Then go to http://localhost:8000 in Chrome or Safari.

Opening `index.html` straight from the folder mostly works, but YouTube won't play there (it shows "Error 153") and the cover colours don't work. PyCharm's built-in preview can show "Video unavailable" too. Everything works through the local server and on the live site.

# Tools used #
* Claude!
