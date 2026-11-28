# C. T. Winters author website

Static author website for C. T. Winters, hosted on GitHub Pages at https://www.ctwintersauthor.com. The `CNAME` file keeps the custom domain configured. There is no build step or package install required to serve the site.

## Main pages

- `index.html`: author bio, writing desk, bookshelf, series links, reader extras, news, selected social posts and retailer information.
- `mynydd-draig.html`: school lore, houses, common rooms and grounds.
- `the-archon.html`: spoiler-free science-fiction story, character and world introductions.
- `my-neighbour-is.html`: Cedar Hollow lore, public resident introductions and the chapter-inspired Spotify playlist.
- `sorting-quiz.html`: Mynydd Draig house quiz and shareable results.
- `cedar-quiz.html`: Cedar Hollow creature quiz.
- `acceptance-letter.html`: personalised, browser-only Mynydd Draig acceptance letter and printing.
- `bookmarks.html`: four cover-inspired bookmark downloads and printing.
- `olive-and-adder.html`: fictional English/Ancient Greek diner menu.

The homepage Reader extras section links to the playlist, bookmarks, both quizzes and acceptance letter. The main navigation on active pages links back to that section. Legacy feature URLs redirect to the remaining extras or relevant lore, without loading external widgets or scheduled content.

## Serve and check

Serve this directory with any static HTTP server, such as `python -m http.server 3000`. Open `http://localhost:3000/` in a browser. There is no application backend. Run the retained checks with `node --test tests/*.test.cjs`.

## Editing content

Most visible copy is authored directly in HTML. Preserve the author’s exact approved blurbs and spellings, and avoid inventing release dates or progress. The writing desk distinguishes chapters plotted from chapters drafted. Confirmed publication dates live in each relevant card's `<time datetime>` element.

`writing-desk.js` hides a writing project once its confirmed publication date has passed in Europe/London, retaining it throughout release day. Vampire leaves on 26 June 2027, Witch on 26 July 2027, and Werewolf on 26 August 2027. Undated projects remain visible; remaining cards fill the grid. The page checks on load, every minute and when a reader returns to the tab. Bookshelf cards and other page content are unaffected. `tests/writing-desk.test.cjs` checks release-day and clock-change boundaries.

The bookshelf uses a fixed row gap to keep additional rows clear of the note below. Original covers are displayed without cropping at a maximum width of 310px. Update image dimensions and cache-version parameters when replacing artwork. The author’s latest Werewolf and Archon covers are stored in `assets/`.

## News and social posts

See `NEWS.md` for owner-authored GitHub news and static `data-local-news` updates. Both share a six-post expand/collapse layout. Announcements promoting retired features are excluded from externally fetched news so removed functions are not advertised again. Local historical announcements for those features were removed from the homepage.

Selected social embeds are authored in `index.html` with direct links to their platforms. Six posts show initially; the button expands the whole collection. Social profile and Gmail contact links appear in active page footers. Preserve selected post IDs when changing account handles.

## Series pages and artwork

`the-archon.html` introduces the opening premise, five characters and places from the shared prologue and chapters 1–9. Keep later discoveries and mission outcomes private. The writing desk still reflects the author’s separately confirmed 18-chapter final-draft project.

The author removed homepage and series-page illustration banners. Keep the text introductions, without seasonal image switching. Banner artwork is privately archived outside the site.

## Quizzes and reader keepsakes

`sorting-quiz.js` contains the house quiz, tie handling, result sharing and download card. Shield assets and school crest are author-approved. `cedar-quiz-data.js` and `cedar-quiz.js` implement the creature quiz, with guidance in `CEDAR-QUIZ.md`. Add new results only when authorised and keep identities and discoveries private.

The Spotify playlist is embedded at `my-neighbour-is.html#cedar-playlist`. Spotify manages its tracks; updates to the same playlist do not require copying a track list into this site. A direct link accompanies the responsive player.

The acceptance letter uses local fonts and waits for fonts and crest before printing. Bookmark and menu downloads are fictional reader extras. Do not add the unfinished town map without the author’s separate approval.

## Content boundaries

Public profiles use approved, spoiler-free jobs, personalities and everyday details. Private manuscripts, identity notes and author planning material stay outside this repository. Blurb details explicitly supplied by the author may appear in the corresponding book description; that does not automatically authorise revealing more secrets in other pages.
