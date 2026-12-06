My personal website and portfolio
=======

Drummer, producer, animator and graphic designer, and a mechanical engineer by day. Live at [www.danielhjerppe.com](https://www.danielhjerppe.com), hosted on GitHub Pages.

The whole site is a single `index.html` with no build step. Cover art and photos live in `images/`.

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
| `roles` | Credits shown on the card. Each role becomes a filter button, so you can add new ones (e.g. `"Mastering"`). |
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
- **Music** (Spotify, Apple Music, Bandcamp): the details view shows the cover on the left and the player under the note. A tall player, like an album track list, keeps its full height and the text column scrolls.
- **Videos** (YouTube, Vimeo): the details view switches to a wide layout, with the video full width on top at 16:9 and the text in two columns underneath. It's sized to fit the screen without scrolling.
- **Bandcamp**: use the `bandcamp.com/EmbeddedPlayer/album=…` URL from Bandcamp's share/embed dialog. Its background and link colours are set to match the light or dark theme automatically, so the colours in the URL don't matter. Bandcamp players aren't sandboxed, because browsers can block their cookies when they are. Safari's tracking prevention can still block the player on the live site (it works on a local server), so give Bandcamp cards a `playlist` link to the album page as a backup. For Bandcamp cards the button is shown above the player.

# Stacks #
Cards with the same `stack` name are shown as one slightly messy pile, placed where the newest of them would be. Clicking the pile opens a floating panel with all the cards, and Esc, Close or a click outside puts them back. The stack name is the pile's title.

- The cards don't need to be next to each other in the list.
- A card can only be in one stack.
- Filters apply inside stacks. If only one card of a stack matches a filter, it shows as a normal card.
- The count badge gets a random colour from the site palette on each load.

# Other settings #
- `PORTRAIT`: path to the profile photo.
- `MAIL_USER` / `MAIL_DOMAIN`: the contact email, split in two so it isn't written out in the page source.
- `PAL`: the palette (light and dark versions) used for hover colours, the name in the header, the active filter and stack badges.

# Previewing locally #
Run a local server in the project folder:

```
python3 -m http.server
```

Then go to http://localhost:8000 in Chrome or Safari.

Opening `index.html` straight from the folder mostly works, but YouTube won't play there (it shows "Error 153"). PyCharm's built-in preview can show "Video unavailable" too. Both work fine through the local server and on the live site.

# Tools used #
* Claude!
