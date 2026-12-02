# Status

Where the site restructuring stands, so work can continue in a later session.
Background and ground rules are in CLAUDE.md. Lauri makes all commits himself.

*Last updated: 2 December 2026*

## Last completed

- Visual update, step 4b: the theme colours are now in one shared file, themes.css, used by the front page and the story pages. On story pages the dots that pulse over the drawing while the music plays use the theme colour (70 % strength; theme 4 uses mauve because cream was invisible). The story page uses the same theme as the front page. Changed: themes.css (new), gallery.css, gallery.js, style.css, audio.js, templates/story.html, index.html, stories.

## Next actions

### Visual update

Designed and approved on a test page: ignore-from-git/testisivu.html (open it in a browser to see the result). Next: move it into the real site in small steps, one commit each: 1. fonts and section headings (done), 2. top bar with the themes (done), 3. bottom bar (done), 4a. story page fonts (done), 4b. theme colours on story pages (done). Next: rename style.css to stories.css (own commit).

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

## Decisions

- **Image and audio names without ä/ö, underscores or .JPEG.** The letters ä and ö can be stored in two different ways inside a file name, which caused mix-ups. Simple names are easier to type and work the same everywhere.
- **Image compression in its own script (shrink.py), not in build.py.** build.py stays short, and if the site is ever updated on Windows, only shrink.py needs changing. It only needs running after adding or changing an original.
- **Web images: max 2400 px, JPEG quality 85.** Tested 1600, 2000 and 2400 px; chose the sharpest, as it still roughly halves the size. Images of 2400 px or less are copied unchanged, because saving them again made 15 of 16 bigger.
- **Originals in the project's originals folder**, not read straight from iCloud: simpler, and works the same on Windows. Backed up in iCloud.
- **Instructions for adding work stay in README.md**, not in a separate file: one place to keep up to date.
- **No naming check in build.py.** Considered a warning for badly named files, but left out: it's not essential, and checking names by eye is easy. build.py stays shorter.
- **Markdown and a small Python script.** Jekyll was considered, but it brings its own folder rules and template language, and the site would be harder to understand.
- **Front page file:** the top block holds the site title and the bottom bar text ("footer:"). Each "##" heading is a gallery section; each image line is a drawing. A heading with no images is shown on its own.
- **Story links** in the front page file point to the story's Markdown file, so they can be clicked in Typora. The script turns them into links to the web pages.
- **Story files:** the top block holds the title and the audio file. The drawing is an ordinary image line in the text, so Typora shows it while writing. The file name becomes the page address.
- **Formatting in stories:** paragraphs, italic and bold only. Other elements (subheadings, lists, links) are added when actually needed, each with styling Lauri approves – otherwise they would look out of place on the site.
- **Drawing sizes:** three drawings in a section are shown large, two are shown huge. Any other number: large, plus a warning, because the mobile layout only handles two or three.
- **No intro text** on the front page for now.
- **The script is written from scratch**; the earlier draft wasn't found.
- **Colour themes in one file (themes.css)**, loaded by both the front page and the story pages, so a colour is only changed in one place.
- **Styling stays split** between the front page and the story pages. They look different, so this is fine. Front page: gallery.css and gallery.js. Story pages: style.css and audio.js.
- **Safety:** the script stops without changing anything if an image, audio file or story is missing or misspelled.
- **Audio is optional.** Not every drawing has a soundscape. A story without one leaves out the music button and the credit line instead of showing a button that does nothing.

## Good to know

- **README.md** has a step-by-step example of adding a new section and a story.

- **Image and audio names:** lowercase, hyphens between words, no ä/ö, ending in .jpg or .mp3. Example: *Jäätynyt järvi* → jaatynyt-jarvi.jpg. Capital letters matter online.
- **Typora theme "Matkalla":** shows images at half size while writing. It's based on Typora's default GitHub theme, so it's easy to tell apart from the theme used for other documents. Choose it from the Themes menu when working on the site. The file is matkalla.css in Typora's themes folder (Typora → Preferences → Appearance → Open Theme Folder). It's outside the project, so git doesn't track it. It didn't seem to work on the first try; still to be checked (first step: fully quit Typora with Cmd+Q and reopen).
