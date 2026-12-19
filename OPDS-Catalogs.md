---
title: "Book servers"
parent: "Use the app"
nav_order: 8
---

# Book servers

<div class="device-switcher" role="group" aria-label="Pictures for" markdown="0">
<span class="device-switcher-label">Pictures for</span>
<button type="button" data-device="iphone-18-pro-max" aria-pressed="true">iPhone 18 Pro Max</button>
<button type="button" data-device="duo-front" aria-pressed="false">iPhone Duo — closed</button>
<button type="button" data-device="duo-open-side" aria-pressed="false">iPhone Duo — open, on its side</button>
<button type="button" data-device="iphone-17e" aria-pressed="false">iPhone 17e</button>
<button type="button" data-device="ipad-air-11" aria-pressed="false">iPad Air 11-inch</button>
</div>

A book server keeps your comics and books and shows them as a library. Kavita, Komga, Storyteller, Calibre-Web, Stump and Calibre all do. They share a catalog format called **OPDS**, so MK Plus can browse any of them like a folder, open their books in the [reader](Reader.html), and keep your place in step with the server.

## Add a book server

1. Tap **+** on Home or on the **Servers** tab, and choose **OPDS Catalog (Kavita, Komga…)**. [Getting Started](Getting-Started.html) goes through Add Server.
2. Under **Catalog**, enter the server's address in **OPDS URL**. Its web address (the one you use in a browser) is enough: MK Plus works out which server it is and finds the catalog when you save. **Name (optional)** is for your own label, and the catalog's own title is used otherwise.
3. Sign in. Komga and most others want a username and password. See below for Kavita.
4. Tap **Save**.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/books-catalog.png" alt="A book server's catalog showing its libraries, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/books-catalog.png" alt="A book server's catalog showing its libraries, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/books-catalog.png" alt="A book server's catalog showing its libraries, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

With Settings → Server List → **Find Book Servers** on, book servers on your Wi-Fi turn up under **Found on Your Network** in the form, ready to fill in.

### Kavita

A Kavita catalog has a **Want to Read** entry beside **On Deck**. It lists the series on your Kavita Want to Read list, the same list Kavita's own web app keeps, so a series you add on either one shows on both.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/books-want-to-read.png" alt="The Tide Pages series on an iPhone 18 Pro Max with its bookmark filled in and named On List, beside Read, Sync and Home, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

Kavita keeps an API key inside its OPDS address. If you paste that address, MK Plus shows **Kavita API key found** and keeps the key safe on your iPhone. If you'd rather not, sign in with your Kavita username and password and MK Plus fetches the key itself.

A Kavita that signs in with Google or another OpenID login has no password to type. The form then offers two ways in:

- **Sign In with … in Safari** (the name of your login goes where the dots are) opens Safari's sign-in sheet, which can use your passkeys and whatever Safari is already signed in to. Kavita then shows your OPDS address on a page: tap **Copy** beside it, come back, and tap **Paste** where the form says **Paste It Here**. The catalog saves. You only do this once. MK Plus uses only the key from what you paste, and clears your clipboard straight away.
- **Sign In on a Page in the App Instead** opens Kavita's page inside MK Plus. It fetches the key by itself, but passkeys can't work there, so you need a password or a code.

Settings → Server List → **Sign In with Safari First** swaps which of the two comes first. If your server sits behind Cloudflare, see [Cloudflare Access](Cloudflare-Access.html).

### Storyteller

Storyteller lines up an ebook with its audiobook and makes a **readaloud** book: the text and the recording in one EPUB, with the spoken sentence marked. Enter its address (it usually listens on port 8001) and sign in with your Storyteller username and password. MK Plus recognises it, and it turns up as Storyteller under **Found on Your Network** too.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/storyteller-catalog.png" alt="A Storyteller catalog's All Books page on an iPhone 18 Pro Max: The Gift of the Magi, Alice's Adventures in Wonderland and The Yellow Wallpaper as covers and in a list, with a Start Reading button, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

- A readaloud book downloads with its recording and opens in the [reader](Reader.html#readaloud-books), where **Read Aloud** plays the narration with the sentence highlighted.
- To have readaloud books start playing as soon as they open, turn on **Play Narration When a Book Opens** under **Read Aloud** in the catalog's **Reading** page (Settings → **Server List**, then the catalog, then **Reading**). It's set for each catalog on its own and follows Settings until you change it (off to start with).
- A Storyteller book opens with taps that only show and hide the controls (swipe to turn the page) and the **Slide** turn style. To change that, see [How a catalog's books read](#how-a-catalogs-books-read).
- A book that's only text opens like any other EPUB.
- A book that's only an audiobook plays in the music player. Under the title is the chapter you're in, and the bar along the bottom runs across that chapter. The buttons either side of Play skip back 15 seconds and on 30. Where the music player has shuffle and repeat, a book has its speed and a sleep timer (after a number of minutes, or at the end of the chapter). The list button shows the book's chapters: tap one to play from its start. It plays straight from Storyteller, and opens where you stopped.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/audiobook-player.png" alt="An audiobook-only book playing on an iPhone 18 Pro Max: the cover, the title, author and Chapter 2 · The Second Tone under it, the bar across the chapter, skip back 15 and skip on 30 either side of Pause, and the speed (1.0×), Stop and the sleep timer below, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

- With **Sync Reading Progress** on, your place goes back to Storyteller, so its own apps open where you left off, and the other way round: a book you read on in Storyteller's app opens there in MK Plus, downloaded or not. While a recording plays with the iPhone locked, your place moves with it.

#### Sign in on Storyteller's own page

Tap **Save** with only the address filled in, and the form offers **Sign In with Web Page** above the username and password. It opens Storyteller's own sign-in page in Safari's sign-in sheet, so whatever your server offers works there: your password, Google or another login your Storyteller is set up with, or a passkey. Once you're in, the sheet closes and the catalog saves. MK Plus keeps the sign-in it was given safely on your iPhone. If your Storyteller sits behind Cloudflare Access, sign in to that first: see [Cloudflare Access](Cloudflare-Access.html).

**Use a Page in the App Instead** opens the same page inside MK Plus. Passkeys can't work there. Settings → Server List → **Sign In with Safari First** swaps which of the two comes first.

If your Storyteller is set up to sign in with Google, or another account service, the form also shows **Sign In with Google** (or that service's name) under these. It skips Storyteller's page and goes straight to Google in Safari's sign-in sheet; once you're in, the catalog saves.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/storyteller-web-sign-in.png" alt="Adding a Storyteller catalog on an iPhone 18 Pro Max: Sign In with Web Page and Use a Page in the App Instead, then the username and password fields under Or with a Username and Password, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

Storyteller's sign-in lasts about a month. When it runs out, the catalog says so: edit the catalog (swipe its row in the server list) and tap **Sign In with Web Page** again. Any other book server that offers the same kind of sign-in gets the same button.

## Browse a library

A catalog opens like a folder, with cover art. Tap a library to see its series, and a series to see its volumes and chapters.

A library's series show as covers, three across or more. The library's name is at the top, with how many series it has and how many you're partway through. Under each cover is how far you've read, such as **25% read** or **Read**, or how many chapters it has if you haven't started. On a Kavita server, **All**, **Reading** and **Unread** under the name narrow the covers to the series you've started or the ones you haven't.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/books-library.png" alt="A Kavita library on an iPhone 18 Pro Max: its name, 2 series and 1 in progress, the All, Reading and Unread chips, and the series as covers with how far each is read, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/books-library.png" alt="A Kavita library on an iPhone 18 Pro Max: its name, 2 series and 1 in progress, the All, Reading and Unread chips, and the series as covers with how far each is read, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/books-library.png" alt="A Kavita library on an iPhone 18 Pro Max: its name, 2 series and 1 in progress, the All, Reading and Unread chips, and the series as covers with how far each is read, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
<div class="shot-variant shot-iphone-17e"><img src="images/iphone-17e/books-library.png" alt="A Kavita library on an iPhone 18 Pro Max: its name, 2 series and 1 in progress, the All, Reading and Unread chips, and the series as covers with how far each is read, on an iPhone 17e" loading="lazy"><div class="shot-label">iPhone 17e</div></div>
<div class="shot-variant shot-ipad-air-11"><img src="images/ipad-air-11/books-library.png" alt="A Kavita library on an iPhone 18 Pro Max: its name, 2 series and 1 in progress, the All, Reading and Unread chips, and the series as covers with how far each is read, on an iPad Air 11-inch" loading="lazy"><div class="shot-label">iPad Air 11-inch</div></div>
</div>

- Long lists load more as you scroll.
- Search looks through the whole catalog, not only the list on screen.
- **Filter** offers whatever the catalog has to filter by, such as genre or status. **Show All** clears it.
- Settings → **Catalogs** changes the layout of a catalog's sections and libraries (**Exploring**), a library's series (**A Library's Series**, covers to start with) and the inside of a series (**Inside a Series**), and what each series card shows.

### A series

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/books-series.png" alt="The Tide Pages series on an iPhone 18 Pro Max: its cover, name and two lines of details, a Continue Chapter 2 button across the page with Read, Sync, To Read and Home under it, the summary, and All Chapters listing each chapter with its read mark and a round Read button, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/books-series.png" alt="The Tide Pages series on an iPhone 18 Pro Max: its cover, name and two lines of details, a Continue Chapter 2 button across the page with Read, Sync, To Read and Home under it, the summary, and All Chapters listing each chapter with its read mark and a round Read button, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/books-series.png" alt="The Tide Pages series on an iPhone 18 Pro Max: its cover, name and two lines of details, a Continue Chapter 2 button across the page with Read, Sync, To Read and Home under it, the summary, and All Chapters listing each chapter with its read mark and a round Read button, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

Tap a series and its page slides up as a card over the library, in colors taken from its cover: light ones in Light mode, dark ones in Dark. Close it to slide it back down. To have it grow out of its cover instead, turn off Settings → **Catalogs** → **Series Slide Up as Cards**. To have the cover itself, blurred, behind the page, turn off **Series in the Poster's Colors**.

A series page shows its cover and name, a line with how many volumes and chapters there are and how much you've read, when it was last updated, the year it started, and its summary. Across the page is a button for what to read next. It says **Start Reading**, **Continue**, **Read Next** or **Read Again**, whichever fits where you are. Under it, **Read** marks the whole series read (it says **Unread** once it all is, and marks it unread), **Sync** keeps the series on your iPhone as it changes, and **Home** adds the series to a Home. On a Kavita series, a bookmark button, **To Read**, adds it to your **Want to Read** list, and the bookmark fills in and reads **On List** once it's there. Tap it again to take the series off. When a series has both volumes and chapters, a row of covers above the list shows one kind at a time, and **Volumes** and **Chapters** switch between them. A swipe along the row stops on a cover, and the cover to read next has a round read button that opens it. If you'd rather the row scrolled freely, turn off Settings → **Catalogs** → **Series Shelf Snaps to Covers**.

On an iPhone Duo open on its side, the series' details fill the left screen and its books the right. On an iPhone Duo or iPad, a series page opens on a card with the series' colors, and the strip beside it keeps your Home's colors. To have the series' colors fill the strip and the band above the card too, turn on Settings → **Catalogs** → **Series Color Around the Card**.

Each book in the list says how far you've got: **Read** with a check mark in a circle, the page you're on (**Page 12 of 40**) with a half-filled circle, or **Unread** with a dot. After it comes the date it was published, where the catalog knows. The same goes for a folder of comics on a share.

Swipe right on a book to mark it read, or unread if it's read. To mark several, tap **Select**, tap the books, then **Mark Read or Unread** at the bottom. Pressing and holding a book offers **Mark as Read** and **Mark as Unread** too. Kavita and Komga keep the change, so it shows in their own apps. If you'd rather not have the swipe, turn off Settings → **Catalogs** → **Swipe to Mark Read**.

The filter button shows only the **Unread**, **Reading** or **Read** books, or **All** of them again; each series remembers its own choice. The sort button adds **Number**, which goes by volume and chapter number, and **Read Status**, which puts the book you're reading first, then the unread ones.

A list of books starts sorted by **Series**: series names A to Z, then each book's place in its series. The place comes from the catalog where it says, otherwise from the book's title, such as "Saga Vol. 3". The sort button changes it, and Settings → **Catalogs** → **Sort Books by Series** turns it off.

The **Mark as Read** button next to the next-up button, a book with a tick, marks every book in the series as read in one go (or unread, once it's all read): it asks first, and **Mark as Read** (or **Mark as Unread**) confirms.

If you'd rather not have series pages, turn off Settings → **Catalogs** → **Series Pages**.

### A book's page

Tapping a book opens its page, the way a movie opens its own: the cover, title and author, the series it's in and where, its pages and size, when it was published, how far you've read and its summary. **Read** opens the book (**Continue** once you've started, **Read Again** once you've finished), and closing the book brings you back to its page. The **Mark as Read** button beside it, a book with a tick, marks the book read or unread. From a Showcase Home set to open pages floating, a book or series opens on a dark page over its cover instead: see [Showcase Homes](Home-Screen.html#showcase-homes). On the open iPhone Duo and the iPad that page covers the whole screen, with the cover and buttons on the left on its side, and above the fold upright. On its side, a book with no summary shows its name and buttons on the left and its cover, larger, on the right.

The publication date comes from the server, or from the file itself for a comic (CBZ) or EPUB on a share. It's as exact as they know: a day, a month or just a year. When neither has one, the page leaves it out.

A catalog's books show it before you open them too: the full date in a list, on cards and in the carousel, the year under a grid's covers. Kavita and Komga are asked about each book as it comes into view, so it can appear a moment later. To keep it to the book's page, turn off Settings → **Catalogs** → **Published Dates in Lists**. Books in a folder on a share show it only on their page.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/book-page.png" alt="The Gift of the Magi's page on an iPhone 18 Pro Max: its cover beside the title, author, format and Published 2005, with a wide Read button and the Mark as Read button, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

Each book's cover in the list has a **Read** button too, which opens the book straight away without its page: a labelled button on big covers, a round one on small covers and in a list.

To have a tap open the book straight away, turn off Settings → **Catalogs** → **Book Pages**. **Read Button on Covers** turns the cover buttons off. Books in a folder on a share work the same way.

## Read, and keep your place

Tap a book to open it. With Settings → **Catalogs** → **Stream Comic Pages** on, a Kavita or Komga comic opens straight away and its pages load as you read. With it off, the whole comic downloads first, which reads more smoothly on a slow connection.

With **Sync Reading Progress** on (also in Settings → **Catalogs**), your page goes back to Kavita, Komga or Storyteller as you read and reaching the last page marks the book read. A book you haven't opened on this iPhone starts where the server says you left off, even if you last read it on another device. A book you have opened here starts at the server's place when you've read or listened further on another device since, such as your iPad, or in Storyteller's own app. With **Pick Up From Other Devices** on, a book you left open checks again when you come back to it or tap **Play**: if you've read further somewhere else, a card asks whether to go there (**Go There**) or keep your page (**Stay**). A paused Storyteller audiobook checks too, when you resume it or come back to the app, and moves to the place you listened to on the other device. To be asked first, set Settings → **Catalogs** → **Audiobooks Played Elsewhere** to **Ask First**: a card then asks on Now Playing, and from the Lock Screen or CarPlay it carries on where this device stopped. The books you're partway through also appear in the **Continue Reading** widget on Home.

### How a catalog's books read

A book server can have its own [reading profile](Reading-Profiles.html) and single settings of its own, so one server's books can read differently from another's:

- On its page (Settings → **Server List**, then the server), tap **Reading**. **Sync Reading Progress** there can be **On** or **Off** for this server only.

Each setting starts as **Same as Settings**. A book's own changes win over its server's.

## Download for offline

Press and hold a book and choose **Download to Read Offline**. It's saved on your iPhone under **Downloads**, in **Ready to Read**, and the catalog opens that copy from then on. A book that is only an audiobook says **Download to Listen Offline** and is saved under **Ready to Listen**. Your place is kept either way and sent back to the server as soon as it can be reached, unless you've read further on another device in the meantime.

On a series page, **Sync** keeps the series on your iPhone: every book, what you haven't read, the next few, or only new volumes and chapters as they appear. See [Keep a show or series in sync](Browsing.html#keep-a-show-or-series-in-sync). Press and hold a download in **Downloads** and choose **Remove Download** to get rid of it. See [Browsing your files](Browsing.html#downloads-for-offline).

## What went wrong

| What you see | Try this |
|---|---|
| The catalog won't save | Check the address opens in a browser on the same network, and the username and password are right. |
| A Kavita that signs in with Google has no password box | Use **Sign In with … in Safari**, then **Copy** and **Paste** as above. |
| The Safari sheet stays open after **Copy** | Close it yourself and tap **Paste** in MK Plus. |
| A book opens at the wrong page | Make sure **Sync Reading Progress** is on in Settings → **Catalogs**. |
| A Storyteller book's narration won't play | The iPhone can't play every audio format. In Storyteller's settings, choose MP3 or AAC as the audio format and process the book again. |
| A comic is slow to open | With **Stream Comic Pages** off the whole comic downloads first. Turn it on. |

## Related pages

- [Reading](Reader.html): opening and turning pages
- [Get started](Getting-Started.html): adding a server
- [Cloudflare Access](Cloudflare-Access.html): a book server behind Cloudflare
- [Browsing your files](Browsing.html): downloads for offline
- [Media](Settings-Media.html): the Catalogs settings

---

Previous: [← Reading profiles](Reading-Profiles.html) · Next: [Pictures →](Image-Viewer.html)
