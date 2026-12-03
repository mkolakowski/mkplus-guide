---
title: "Media"
parent: "Settings"
nav_order: 3
---

# Media

<div class="device-switcher" role="group" aria-label="Pictures for" markdown="0">
<span class="device-switcher-label">Pictures for</span>
<button type="button" data-device="iphone-18-pro-max" aria-pressed="true">iPhone 18 Pro Max</button>
<button type="button" data-device="duo-front" aria-pressed="false">iPhone Duo — closed</button>
<button type="button" data-device="duo-open-side" aria-pressed="false">iPhone Duo — open, on its side</button>
</div>

The **Media** group has a page for each kind of thing MK Plus plays or opens: **Video Playback**, **Jellyfin**, **Catalogs**, **Reading** and **Image Viewer**. This page says what each Settings page is for and what's on it. The pages for each feature, such as [Watching video](Video-Player.html) and [Reading](Reader.html), show the settings in use.

Some settings only show with **Show Advanced Settings** on, and some only on an iPhone Duo or an iPad. Each page below says which. See [Settings](Settings.html#settings-display).

## Video Playback

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/settings-video-playback.png" alt="Settings → Video Playback, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/settings-video-playback.png" alt="Settings → Video Playback, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/settings-video-playback.png" alt="Settings → Video Playback, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Settings → **Video Playback** opens four pages: **Gestures & Buttons**, **Subtitles**, **Up Next & Playback** and **Page Turners**. Under them is one switch, **Play MKV in Apple's Player**, which sends MKV files on a share to Apple's player when it can play them. See [Files that open in a different player](Video-Player.html#files-that-open-in-a-different-player). The player's buttons themselves are laid out in Settings → **Media Controls**: see [Settings](Settings.html#controls).

### Gestures & Buttons

Swipes and taps on the video, the title, and what the player's buttons open. [Watching video](Video-Player.html#gestures) shows them at work.

- **Gestures**: **Vertical Swipes** is **Off**, **Swipe Down to Close** or **Swipe Between Videos**. **Player Slides Up** brings a video's player up from the bottom as it opens; off, it's there at once. **Tap to Pause** makes a tap in the middle pause and play. **Lock Buttons While Scrubbing** fades the buttons while you scrub, so a finger passing over one doesn't set it off.
- **Title & Buttons**: **Hide Controls** (**After 3 Seconds**, **After 5 Seconds**, **After 10 Seconds** or **Never**: how long a playing video's controls stay up before they go on their own), **Show Title**, **Settings Button Opens** (**Menu**, **Player Settings Sheet** or **All Settings**), **Playback Options Button Opens** (**Short Menu**, **Full Menu** or **Sheet**), **Rotate Keeps Menu Open**, **Timeline Only While Scrubbing** and **Time Left on the Timeline**.

With Show Advanced Settings on, this page also has **Video Change** (how one video gives way to the next), **Show Play/Pause on Tap**, **Title Above Controls** and **Scrub Preview Popup**. The iPhone Duo has an **iPhone Duo** section here too: see [On your device](Devices.html).

### Subtitles

Whether subtitles turn on by themselves, where they sit and how big they are. [Audio, subtitles and speed](Video-Player.html#audio-subtitles-and-speed) covers using them while you watch.

- **Subtitles**: **Auto Subtitles** is **Off**, **Always** or **Foreign Audio**. **Subtitle Files Beside Videos** offers subtitle files that sit next to a video on a share. **Generate Subtitles** has the app make subtitles from the sound, on your iPhone, for videos Apple's player doesn't play. They show in the video's list as, for instance, "English (Generated)".
- **Generated Subtitles Engine**: **Subtitle Engine** is **Apple** (iOS's own speech recognition, with nothing to download) or **Whisper** (a speech model that runs on your iPhone, better with film sound and about 100 languages). With **Whisper**, **Whisper Model** is **Automatic**, **Tiny**, **Base**, **Small** or **Large v3 Turbo**, from fastest to most accurate. **Download** fetches the model now, and **Delete Model** frees the space. **Download Models on Cellular** lets it download away from Wi-Fi, and **Translate Generated Subtitles to English** gives foreign audio English subtitles. **Show Subtitle Status** puts a short message over the picture while they're being made.
- **Kept Subtitles**: **Keep Generated Subtitles** saves them, so watching again shows them at once. **Space Used** says how much room that takes, and **Clear Generated Subtitles** removes them.
- **Subtitles Above Controls** lifts them clear of the timeline. **Subtitle Size** is **Smaller**, **Standard**, **Larger** or **Largest**, and **Reset Subtitle Style** goes back.

The engine and kept-subtitle sections are greyed out while **Generate Subtitles** is off. The first time you use generated subtitles, the app reads the video a second time from the server, a couple of minutes ahead.

### Up Next & Playback

What happens when a video ends, and how playback starts. See [When a video ends](Video-Player.html#when-a-video-ends).

- **Up Next**: **Auto-Play Next**, then **Ask Before Playing Next** and its **Countdown**, and **Skip Intros Automatically**.
- **Playback**: **Playback Speed** is where every video starts. **Picture in Picture on Leaving**, **Keep Playing When Locked**, **Lock Screen Controls** and **Lock Screen Buttons** (**Skip 10 Seconds** or **Previous & Next Video**). **2.1 Sound** sends a surround track's bass to its own channel, for a soundbar or receiver with a subwoofer (off to start with). **Convert Sound on Jellyfin** has a Jellyfin server convert a video's DTS or Dolby TrueHD sound so it plays: when every soundtrack is one, or when you choose one in the audio menu (on to start with). See [Picture in Picture and playing while locked](Video-Player.html#picture-in-picture-and-playing-while-locked).

### Page Turners

What each button of a keyboard, Bluetooth page turner, foot pedal or game controller does, in **Reading** and in **Videos**. Tap an action, then **Add Button…** and press the button on your device. **Camera Remotes** covers remotes that press Volume Up, and **Reset to Defaults** puts every button back. The same page is under Reading → **Turning Pages**.

## Jellyfin

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/settings-jellyfin.png" alt="Settings → Jellyfin, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/settings-jellyfin.png" alt="Settings → Jellyfin, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/settings-jellyfin.png" alt="Settings → Jellyfin, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Settings → **Jellyfin** is for how Jellyfin videos stream and how a server's page looks. It has no advanced settings. [Jellyfin](Jellyfin.html#streaming-quality) explains the streaming settings.

- **Streaming Quality** is **Original**, or a lower rate for away from home. **Apply to Playing Video** reopens a playing video at the quality you pick. **Lower Quality When Stalling** turns a video that keeps stopping down a step.
- **Partly Watched Videos** is **Ask**, **Resume** or **Start Over**: what happens when you start a video you've begun.
- **Artwork Backgrounds** puts a show's or season's artwork behind its list.
- **Home Rows** opens a page for the rows above a server's libraries. **Show** turns **Continue Watching**, **Next Up** and **Favorites** on and off. **Order** is **Continue Watching First** or **Next Up First**. **Style** is **Wide Thumbnails** or **Posters**.

## Catalogs

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/settings-catalogs.png" alt="Settings → Catalogs, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/settings-catalogs.png" alt="Settings → Catalogs, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/settings-catalogs.png" alt="Settings → Catalogs, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Settings → **Catalogs** is for Kavita, Komga and the other book servers: how they're laid out, what a series' card shows, and reading from them. It has no advanced settings. See [Book servers](OPDS-Catalogs.html).

- **Layout**: **Exploring** is for a catalog's sections and libraries, **A Library's Series** for a library's series (**Posters**, covers three across, to start with), and **Inside a Series** for its volumes and chapters. Each is a layout, such as **List** or **Cards**.
- **Series Cards**: **Volumes & Chapters**, **Reading Progress**, **Last Added**, **Start Year**, **Continue Button** and **Summary** switch what a series' card shows. The button says Start Reading, Continue or Read Again, and the summary is on to start with.
- **Section Cards**: **Covers on Section Cards** shows what's in **On Deck**, **Recently Added** or a library on its card. **Cover Cycle** is how they move, **Speed** is how long each stays, and **Blurred Background** washes the main cover behind them.
- **Books**: **Book Pages** opens a book's page when you tap it, with a button to read it; off, a tap opens the book. **Read Button on Covers** puts a **Read** button on each book's cover. **Sort Books by Series** starts a list of books sorted by series, then by each book's place in it. **Published Dates in Lists** shows when a catalog's books were published: the full date in a list, on cards and in the carousel, the year under a grid's covers. See [A book's page](OPDS-Catalogs.html#a-books-page).
- **Series Pages**: **Series Pages** puts a series' cover, summary, progress and a button for what to read next above its volumes. **Cover Behind Series Pages** puts the cover behind the page: with **Series in the Poster's Colors**, as a soft wash of its colors; off, the cover itself, blurred. **Series Slide Up as Cards** opens a series as a card sliding up over the library, which dims under it; off, it grows out of its cover. **Series Color Around the Card** (iPhone Duo and iPad) lets the series' colors fill the strip and the band above a series page's card too; off, they keep your Home's colors. **Series Shelf Snaps to Covers** makes the row of covers (a series with volumes and chapters) stop on a cover after each swipe, with a round read button on the one to read next; off, it scrolls freely and the button stays off the cover. **Swipe to Mark Read** lets a swipe right on a volume or chapter mark it read, or unread if it's read.
- **Reading**: **Stream Comic Pages** opens a comic straight away and loads its pages as you read. **Sync Reading Progress** keeps your place in sync with the server; a server can turn it on or off for itself, under its **Reading**. **Pick Up From Other Devices** checks again when you come back to a book you left open, or tap **Play**, and offers the place you reached on another device. **Audiobooks Played Elsewhere** is what a paused Storyteller audiobook does then: **Go There** moves on its own, **Ask First** asks on Now Playing. See [Read, and keep your place](OPDS-Catalogs.html#read-and-keep-your-place).

The iPhone Duo adds two switches to **Series Pages**: see [On your device](Devices.html).

## Reading

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/settings-reading.png" alt="Settings → Reading, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/settings-reading.png" alt="Settings → Reading, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/settings-reading.png" alt="Settings → Reading, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Settings → **Reading** sets how comics, PDFs and EPUBs read. At the top, **Profiles** lists your saved setups: tap one to open its own page and change it, or tap **New Profile…** to start one from what's set now. See [Reading profiles](Reading-Profiles.html). Under it are four pages: the default for every book. A book server, a library or one book can read differently with its own profile or settings.

### Book Types

How each kind of book turns and looks.

- **Comics**: **Turn Style** (**Slide**, **Curl**, **Instant**, **Fade**, **Vertical Paged** or **Vertical Scroll**), **Reading Direction** (**Automatic**, **Left to Right** or **Right to Left**) and **Manga: Yes Reads Right to Left**.
- **PDFs**: its own **Turn Style**. See [PDFs](Reader.html#pdfs).
- **EPUBs** and **EPUB Layout**: **Theme**, **Text Size**, **Turn Style**, **Font**, **Margins**, **Columns**, **Book's Layout**, **Line Spacing**, **Paragraph Spacing**, **Justify** and **Hyphenation**. See [EPUBs](Reader.html#epubs).
- **Around the Text**: an EPUB's **Page Numbers**, **Chapter Name** and **Time Left in Chapter**. The iPhone Duo and iPad add **Controls in the Margins**.

### Page Layout

- **Two-Page Spreads**: the **Two-Page Spreads** choice, **Two Pages When Upright**, **Cover Alone** and **Trim Borders**. See [Two pages at once](Reader.html#two-pages-at-once) and [Trim the blank paper](Reader.html#trim-the-blank-paper).
- **Page Thumbnails**: a row of pages by the timeline, with **Keep Page Centered** and **In Vertical Scroll**.
- **Zoom**: **Double-Tap to Zoom** and what a double tap does, **Fill the Screen** or **Closer (2.5×)**.

With Show Advanced Settings on, this page also has **Lone Pages Like a Book**, **Curl Spreads Like a Book**, **Timeline Below Thumbnails** and **Thumbnails Over the Spine**. The iPhone Duo adds **Pages Either Side of the Fold**.

### Turning Pages

Tap zones have their own page, under Controls below **Reader Controls**: see [Settings](Settings.html).

- **Swiping**: **Invert Swipe Direction** swaps which way a swipe turns the page.
- **Hands-Free**: **Page Turners**, **Volume Buttons** (**Off**, **Down Turns Forward** or **Up Turns Forward**) and **Auto Turn Every**. See [Keyboards, page turners and volume buttons](Reader.html#keyboards-page-turners-and-volume-buttons).
- **Read Aloud**: **Speed**, **Turn Pages to Follow**, **Tap Speed for the Next Speed** (a tap on the Read Aloud controls' Speed moves to the next speed and holding it opens the list; off, a tap opens the list), **Keep Screen On** (the screen doesn't lock on its own while a book reads aloud; on unless you turn it off), **Highlight the Sentence** and its **Highlight Color** (teal unless you pick another), for an EPUB read to you. **Keep Sentences on One Page** starts a readaloud book's sentence on the next page rather than split it across a turn, when that leaves no more than a third of the page blank. **Double Tap to Play From There** and **Keyboard Plays Narration** are for readaloud books, and **Split Screen in Readaloud Books**, **Laptop Mode in Readaloud Books** and **Split Screen Controls on the Left** are for an iPad and the iPhone Duo: see [Readaloud books](Reader.html#readaloud-books).

With Show Advanced Settings on, this page also has **Swipe Sensitivity** and **Swipe Beside the Page**.

### Controls & Closing

- **Controls**: **Keep Controls When Turning**, **Shade Behind Controls** (a soft dark shade behind the controls of a comic, PDF or book, on to start with) and **Haptic on Page Turn**.
- **Closing & the End**: **Swipe Down to Close**, and **At the End**: **Offer Next Book**, **Close the Book** or **Nothing**. With **Offer Next Book**, **Open Without Asking** skips the card.

With Show Advanced Settings on, this page also has **Title Above Controls** and **Center Timeline on Display**.

## Image Viewer

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/settings-image-viewer.png" alt="Settings → Image Viewer, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/settings-image-viewer.png" alt="Settings → Image Viewer, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/settings-image-viewer.png" alt="Settings → Image Viewer, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Settings → **Image Viewer** is one short page with no advanced settings: **Tap Sides to Move**, **Slideshow Every** (how long each picture stays up) and **Loop Slideshow**. See [Pictures](Image-Viewer.html#viewer-settings). The iPhone Duo adds **Two Side by Side When Folded**: see [On your device](Devices.html).

## What went wrong

| What you see | Try this |
|---|---|
| Subtitles don't turn on by themselves | Set **Auto Subtitles** to **Always** in Video Playback → **Subtitles**. |
| No subtitles appear for an MKV | Turn on **Generate Subtitles**, and give it a moment: the first time, a model downloads. |
| A video keeps stopping to load | Lower **Streaming Quality** in Settings → **Jellyfin**. |
| A manga reads the wrong way | Set **Reading Direction** to **Right to Left**. |
| A setting from the guide isn't on your page | It's advanced, or for the iPhone Duo or an iPad only. Turn on **Show Advanced Settings**. |

## Related pages

- [Watching video](Video-Player.html): Video Playback in use
- [Jellyfin](Jellyfin.html): the Jellyfin settings in use
- [Book servers](OPDS-Catalogs.html): the Catalogs settings in use
- [Reading](Reader.html): the Reading settings in use
- [Pictures](Image-Viewer.html): the Image Viewer settings in use

---

Previous: [← Home & Browsing](Settings-Home-Browsing.html) · Next: [Data & Privacy →](Settings-Data.html)
