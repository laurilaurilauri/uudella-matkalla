# Decisions

- Decisions that are worth recording are shown here



## Recorded decisions 

### Latest

- **Colour themes in one file (themes.css)**, loaded by both the front page and the story pages, so a colour is only changed in one place.

### Older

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
- **Formatting in stories:** paragraphs, italic and bold only. Other elements (subheadings, lists, links) are added when actually needed, otherwise they would look out of place on the site.
- **Drawing sizes:** three drawings in a section are shown large, two are shown huge. Any other number: large, plus a warning, because the mobile layout only handles two or three.
- **No intro text** on the front page for now.
- **The script is written from scratch**; the earlier draft wasn't found.
- **Styling stays split** between the front page and the story pages. They look different, so this is fine. Front page: gallery.css and gallery.js. Story pages: stories.css and audio.js.
- **Safety:** the script stops without changing anything if an image, audio file or story is missing or misspelled.
- **Audio is optional.** Not every drawing has a soundscape. A story without one leaves out the music button and the credit line instead of showing a button that does nothing.