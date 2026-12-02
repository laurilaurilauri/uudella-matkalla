# Status

Where the site restructuring stands, so work can continue in a later session.
Background and ground rules are in CLAUDE.md. All commits are made by me.

*Last updated: 2 December 2026*

## Last completed

- Visual update finished: the music button on story pages is now light grey (#e6e6e6, Inter, no border) with the original slightly rounded shape; a pill shape was tried. Theme-coloured versions were tried, but the text was hard to read in some themes. Changed: stories.css.

## Next actions

### Visual update

Designed and approved on a test page: ignore-from-git/testisivu.html (open it in a browser to see the result). Next: move it into the real site in small steps, one commit each: 1. fonts and section headings (done), 2. top bar with the themes (done), 3. bottom bar (done), 4a. story page fonts (done), 4b. theme colours on story pages (done), music button (done). Everything is in; Lauri may still tweak details by hand.

What was decided:

- **Four colour themes** (from otsikot-parhaat.pptx, slides 3–6). Each has a bar background, a text colour and a dot colour:
  1. teal #58BEBC, cream text #ECEDDB, indigo dots #4C3D9B
  2. parchment #F6ECD5, sage teal text #74B7B4, mauve dots #7D6F86
  3. mauve #7D6F86, parchment text #F6ECD5, orchid dots #E496E0
  4. amber #FFCF84, mauve text #7D6F86, parchment dots #F6ECD5
- **Switching:** the page opens with a random theme. Clicking the dots goes to the next one in order (1 → 2 → 3 → 4 → 1) with the same fade-in as when the page opens.
- **Page background** stays white.
- **Top bar:** full width, in the theme colours. "Matkalla" in Urbanist Bold, not all-caps, followed by three round dots, all centred together. Its size follows the screen width. The bar reaches down to where the first divider line was; that divider is gone.
- **Section headings:** Urbanist, weight 200, 2rem (1.75rem on phones). No dots after them (tried, looked better without).
- **Bottom bar:** replaces "Coming soon". Theme colours, "© Lauri Prudant 2026" in Urbanist 800, 3.3rem (on phones the same size as "Matkalla").
- **Story pages:** title and back link in Urbanist, body text stays Inter. The pulsing dots use the theme colour.

### Other ideas

- Possibly using a very large font size when user opens website, with a colored "Matkalla" header?
  - When scrolls down, the header shrinks into a small top bar
- Self-drawn header to the site?
- Top bar stays visible when scrolling, showing "Matkalla" (like [Kansallisgalleria](https://kokoelma.kansallisgalleria.fi/en/)).
- A wide, horizontal drawing in the bottom bar.

## Later

**Optional**:

- Change the page language setting from English to Finnish (own small commit)
- Build warnings, and a list of images and audio files the site doesn't use
- Run the build automatically on GitHub
- a Typora theme that looks like the site
- A simple menu in the top bar (plain text links), once there are pages to link to, e.g. an About page ("Tietoa") or a list of stories.

## Good to know

- **README.md** has a step-by-step example of adding a new section and a story.

- **Image and audio names:** lowercase, hyphens between words, no ä/ö, ending in .jpg or .mp3. Example: *Jäätynyt järvi* → jaatynyt-jarvi.jpg. Capital letters matter online.
- **Typora theme "Matkalla":** shows images at half size while writing. It's based on Typora's default GitHub theme, so it's easy to tell apart from the theme used for other documents. Choose it from the Themes menu when working on the site. The file is matkalla.css in Typora's themes folder (Typora → Preferences → Appearance → Open Theme Folder). It's outside the project, so git doesn't track it. It didn't seem to work on the first try; still to be checked (first step: fully quit Typora with Cmd+Q and reopen).
