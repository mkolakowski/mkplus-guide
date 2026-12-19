---
title: "Browsing your files"
parent: "Use the app"
nav_order: 2
---

# Browsing your files

<div class="device-switcher" role="group" aria-label="Pictures for" markdown="0">
<span class="device-switcher-label">Pictures for</span>
<button type="button" data-device="iphone-18-pro-max" aria-pressed="true">iPhone 18 Pro Max</button>
<button type="button" data-device="duo-front" aria-pressed="false">iPhone Duo — closed</button>
<button type="button" data-device="duo-open-side" aria-pressed="false">iPhone Duo — open, on its side</button>
<button type="button" data-device="iphone-17e" aria-pressed="false">iPhone 17e</button>
<button type="button" data-device="ipad-air-11" aria-pressed="false">iPad Air 11-inch</button>
</div>

Every server you've saved opens as folders you can look through. This page covers finding your way around a server, changing how a folder looks, and working with the files in it.

## Open a server

You can open a server from Home, or from the **Servers** tab if you've turned it on (Settings → Home Screen → **Servers Tab**). The **Servers** tab lists every saved server in three groups: **Shares** (SMB shares, cloud storage and folders from Files), **Jellyfin** and **Catalogs** (book servers).

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/servers-tab.png" alt="The Servers tab listing saved servers, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/servers-tab.png" alt="The Servers tab listing saved servers, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/servers-tab.png" alt="The Servers tab listing saved servers, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
<div class="shot-variant shot-iphone-17e"><img src="images/iphone-17e/servers-tab.png" alt="The Servers tab listing saved servers, on an iPhone 17e" loading="lazy"><div class="shot-label">iPhone 17e</div></div>
<div class="shot-variant shot-ipad-air-11"><img src="images/ipad-air-11/servers-tab.png" alt="The Servers tab listing saved servers, on an iPad Air 11-inch" loading="lazy"><div class="shot-label">iPad Air 11-inch</div></div>
</div>

- Tap a server to open it.
- Swipe a server to **Edit** or **Delete** it. Settings → Server List → **Swap Swipe Directions** flips which way does which.
- Press and hold a server to put it on Home with **Add to Home**.

Folders open one inside the other, with a back button at the top left. Pull down in a folder to refresh it. Tap a video to play it in the [video player](Video-Player.html). Tapping a comic, book or PDF opens its page, with a **Read** button that opens it in the [reader](Reader.html) (see [A book's page](OPDS-Catalogs.html#a-books-page)); the **Read** button on its cover opens it straight away. Pictures open in the image viewer.

On the iPhone Duo, folding, unfolding or turning the phone keeps your place: the page you had open in the **Servers** tab, and a book you opened from a series, stay as they were.

## A folder

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/folder.png" alt="The Shared Media folder with thumbnails, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/folder.png" alt="The Shared Media folder with thumbnails, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/folder.png" alt="The Shared Media folder with thumbnails, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
<div class="shot-variant shot-iphone-17e"><img src="images/iphone-17e/folder.png" alt="The Shared Media folder with thumbnails, on an iPhone 17e" loading="lazy"><div class="shot-label">iPhone 17e</div></div>
<div class="shot-variant shot-ipad-air-11"><img src="images/ipad-air-11/folder.png" alt="The Shared Media folder with thumbnails, on an iPad Air 11-inch" loading="lazy"><div class="shot-label">iPad Air 11-inch</div></div>
</div>

### Layout

The layout button changes how a folder looks. The choices are **List**, **Small Grid**, **Large Grid**, **Cards** and **Carousel**. A Jellyfin movie or show library, and a book library's list of series, also offer **Posters** and open in it to start with. Tap the button to go to the next layout, or, with Settings → File Browsing → **Layout Button Cycles** off, tap it to choose from a menu. On a share, the layout you pick in a folder stays for that folder. A swipe along the **Carousel** always stops with one cover in the middle; a hard flick glides past several first. For one cover a swipe, turn off Settings → File Browsing → **Flick Through the Carousel**. In a book library's **Carousel**, the series in the middle shows its counts and progress and a button to read next (**Start Reading**, **Continue** or **Read Again**).

### Sort

The sort button orders a folder by **Name**, **Date** or **Size**. Choose the one that's already picked again to reverse it. Jellyfin adds **Episode**, and book catalogs add **Catalog**. Where a folder is mostly books, **Series** orders them by series name, then by each book's place in it, and a list of books starts that way (Settings → Catalogs → **Sort Books by Series**). In a series of books, **Number** goes by volume and chapter number, and **Read Status** puts what you're reading first. In Settings → File Browsing, **Sort Button Reverses** makes a tap reverse the order and a hold open the menu.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/folder-options.png" alt="A folder's Sort menu, with Name, Date and Size, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/folder-options.png" alt="A folder's Sort menu, with Name, Date and Size, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/folder-options.png" alt="A folder's Sort menu, with Name, Date and Size, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

### Filter

Where a server has something to filter by, a **Filter** button appears. A book catalog offers its own groupings, such as genres, and **Show All** takes the filter off. In a Jellyfin search, **Show** narrows the results to one kind of thing and **Filter by Genre or Year** narrows them further.

### Search

The search bar searches the folder you're in. On a book server it searches the whole catalog. On Home, **Search All Servers** looks across every server: see [Your Home](Home-Screen.html).

### Thumbnails and the A–Z index

Settings → **File Browsing** has two switches for long folders:

- **Thumbnails** shows real previews of videos, images and comics in place of plain icons. It's on to start with.
- **A-Z Index** puts a strip of letters down the right edge, like Contacts, so you can jump straight to a letter. It's off to start with, and it works in the **List** layout when sorted by **Name**.

## The press-and-hold menu

Press and hold a file or folder to see what you can do with it. What's in the menu depends on the server and on what you've held.

- **Pin to Top** (folders) keeps a folder at the top of its list. **Unpin** puts it back.
- **Add to Home** (servers, libraries and folders) puts a widget on your Home.
- **Mark as Watched** and **Mark as Unwatched**, and **Add to Favorites** and **Remove from Favorites**, on Jellyfin.
- **Mark as Read** and **Mark as Unread**, for books on a book server and comics in a series folder on a share. A swipe right does it too.
- **Download** (Jellyfin movies, episodes and songs), **Download Album** and **Download Playlist** (Jellyfin music), and **Download to Read Offline** or **Download to Listen Offline** (books on a book server). See Downloads below.
- **Select**, **Copy**, **Cut**, **Move**, **Rename**, **Show Info** and **Delete**, for files and folders on a share or in your cloud storage.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/file-menu.png" alt="The press-and-hold menu on a video, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/file-menu.png" alt="The press-and-hold menu on a video, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/file-menu.png" alt="The press-and-hold menu on a video, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

If you'd rather press and hold start selecting right away, turn off Settings → File Browsing → **Hold Shows File Menu**.

## Show Info

**Show Info** opens a sheet about the file: its **Name**, **Kind**, **Size**, **Where** it is, and when it was **Created** and **Modified**. For a video, picture or song it adds a **Media** section with things like **Duration**, **Resolution**, **Frame Rate**, **Video Codec**, **Video Bitrate** and **Audio**. Tap **Done** to close it.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/show-info.png" alt="Show Info for a video, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/show-info.png" alt="Show Info for a video, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/show-info.png" alt="Show Info for a video, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

## Move, copy, rename and delete

These work on SMB shares, cloud storage, S3 buckets and folders from the Files app. They don't apply to Jellyfin or book servers.

**Rename**

1. Press and hold the file and choose **Rename**.
2. Type the new name and tap **Rename**.

**Move to another folder**

1. Press and hold the file and choose **Move**, or tap **Select**, tick several files and tap **Move**.
2. Open the folder you want. **Move Here** puts the files in it.

**Copy to another folder**

1. Press and hold the file and choose **Copy** (or **Cut**, to move it). With **Select**, tick several files first.
2. Open the folder you want.
3. Tap **Paste**. It shows up whenever there's something to paste.

**Delete**

1. Press and hold the file and choose **Delete**, or swipe it.
2. Confirm. Deleting removes the file from the server itself.

### Select several at once

Tap **Select**, then tap files to tick them. **Select All** ticks everything in the folder, and **Deselect All** clears it. The buttons at the bottom do the rest: **Copy**, **Paste**, **Move**, **Rename**, **Pin to Top** and **Delete**. On a book server, tick books and tap **Mark Read or Unread** instead. Tap **Done** when you're finished.

## Downloads for offline

**Downloads** keeps things on your iPhone so you can use them without a connection. Press and hold a Jellyfin movie, episode or song and choose **Download**; press and hold an album or a playlist and choose **Download Album** or **Download Playlist** to save all its songs. For a book on a book server, choose **Download to Read Offline**, or **Download to Listen Offline** for one that is only an audiobook.

The **Downloads** tab lists what's saved, in groups: **Downloading**, **Ready to Watch**, **Ready to Listen** (songs and audiobooks, which play in the music player) and **Ready to Read**, where a book you've started says how far you've read ("25% read", with a bar along its cover) or that it's finished. A show's episodes are one row, and so are a book series' chapters or books: the row says how many there are, how much room they take and, when you keep it in sync, what it keeps. Tap it to open its page, with the episodes under their seasons. On the iPhone Duo open on its side, that page opens beside the list. Movies, books on their own, songs and albums keep rows of their own, and a search lists the episodes and chapters it finds. To list every download on its own row instead, turn off Settings → **Downloads** → **Group by Show and Series**. Shows, seasons and series you keep in sync appear under **Keep in Sync** too. Copies made with the player's copy buttons are listed at the top, under **Copies** (see [Copy buttons](Video-Player.html#copy-buttons)). Where you got to is sent back to the server as soon as it can be reached, unless you've got further on another device in the meantime. To get rid of one, press and hold it and choose **Remove Download**. To get rid of a whole show or series at once, swipe its row left and tap **Delete**: it asks first, saying how many downloads go and how much room that frees. Turn Settings → **Downloads** → **Swipe to Delete a Whole Show** off to leave that swipe out.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/downloads.png" alt="The Downloads tab, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/downloads.png" alt="The Downloads tab, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
<div class="shot-variant shot-duo-open-side"><img src="images/duo-open-side/downloads.png" alt="The Downloads tab, on the iPhone Duo, open on its side" loading="lazy"><div class="shot-label">iPhone Duo — open, on its side</div></div>
</div>

### Keep a show or series in sync

**Sync** keeps a Jellyfin show, one of its seasons, or a manga or book series on your iPhone and follows the server as it changes. On a show's page it's the tile beside **Favorite** and **Home**. For a season, it's the round button at the end of the season chips. On a series page it sits under the read button, next to **Read**.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/keep-in-sync.png" alt="Keep in Sync on an iPhone 18 Pro Max, a panel over a series page with Off, Everything, Unread, The Next 3 ticked and New Ones Only, and a card saying one chapter is on the iPhone and it waits for Wi-Fi, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
<div class="shot-variant shot-duo-front"><img src="images/duo-front/keep-in-sync.png" alt="Keep in Sync on an iPhone 18 Pro Max, a panel over a series page with Off, Everything, Unread, The Next 3 ticked and New Ones Only, and a card saying one chapter is on the iPhone and it waits for Wi-Fi, on the iPhone Duo, closed" loading="lazy"><div class="shot-label">iPhone Duo — closed</div></div>
</div>

Tap **Sync** and choose what it keeps:

- **Everything**: every episode or book, kept.
- **Unwatched** or **Unread**: what you haven't finished. One you finish goes a day later.
- **The Next 3**: the next few from where you're up to. Settings → **Downloads** → **The Next** sets how many.
- **New Ones Only**: only what arrives from now on.
- **Off**: stops following. What's on your iPhone stays.

Once it's on, the button is filled in and says what it keeps, such as **Next 3**. The sheet also says how many are on your iPhone, how much room they take and when it last checked.

A sync checks when MK Plus opens or comes back, and now and then in the background. It downloads only on Wi-Fi, and not in Low Data Mode, unless you turn on Settings → **Downloads** → **Sync on Mobile Data**. It stops downloading when your iPhone has less free space than **Leave Free**, and **Downloads** says so. A download that fails is tried again up to three times.

What you downloaded yourself always stays. A sync never removes an episode or book that's open, or one whose place hasn't reached the server yet. If you remove one of its downloads, it isn't downloaded again. Tap a show or series under **Keep in Sync** to change what it keeps, or swipe it to stop.

### When a server is out of reach

With no connection, or when a Jellyfin or book server doesn't answer, its pages still open as you last saw them: a show's page with its seasons and episodes, a library, and a book series with its chapters. A bar at the top says **Offline** and when you last saw the page. What's on your iPhone opens and plays as usual. What isn't is grey, says **Not on iPhone**, and opens once the server can be reached again. In the **Servers** tab, a server that doesn't answer has a crossed-out Wi-Fi mark beside it.

<div class="shot" markdown="0">
<div class="shot-variant shot-iphone-18-pro-max"><img src="images/iphone-18-pro-max/servers-offline.png" alt="Night Ferry's page on an iPhone 18 Pro Max with its server out of reach: a bar at the top saying Offline and when it was last seen, Season 1's first episode greyed with a Not on iPhone tag, and the other two episodes as usual, on an iPhone 18 Pro Max" loading="lazy"><div class="shot-label">iPhone 18 Pro Max</div></div>
</div>

A page you've never opened isn't there offline, so open the shows and series you want while you're connected. Your iPhone keeps these pages for as long as it has room for them. Where you got to, and what you finished, reach the server when it can be reached again.

## Good to know

- Files on Jellyfin and book servers can't be moved, renamed or deleted from MK Plus. Do that on the server.
- Pull down in a folder to refresh it if it looks out of date.
- Settings → File Browsing also has switches for card titles, which side the selection mark is on, and where the sort and layout buttons sit.

## Related pages

- [Your Home](Home-Screen.html): Add to Home and Search All Servers
- [Watching video](Video-Player.html): what happens when you tap a video
- [Reading](Reader.html): opening comics, books and PDFs
- [Pictures](Image-Viewer.html): opening a picture
- [Home & Browsing](Settings-Home-Browsing.html): the File Browsing settings

---

Previous: [← Your Home](Home-Screen.html) · Next: [Watching video →](Video-Player.html)
