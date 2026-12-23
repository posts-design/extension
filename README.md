# posts.design new tab

A featured launch post from [posts.design](https://posts.design) on every new tab in Chrome.

It features posts.design's picks, the posts chosen for its socials and newsletter: the newest 50,
about three weeks of them. With **Explorations** on in Settings, it features posts.design's
Explorations instead, independent designers' posts, the newest 50. Each new tab opens on the post
whose turn it is: a new pick comes first and keeps coming back for its first days (a pick under two
days old comes up eight times for each time one over two weeks old does, under a week four times,
under two weeks twice), with the older ones mixed in between and never the same post two tabs running.
It keeps the count of what it has shown in the browser.

With **Headers** on, most new tabs open on a random X header from posts.design's
[header gallery](https://posts.design/headers) instead, with those posts an arrow away. It comes from the
whole gallery, leans towards headers added or changed in the last three weeks, and is one the
extension hasn't shown you lately. About one tab in five opens on a post from the last two weeks, with
the header an arrow away.

Beside the post, the pointer becomes an arrow: click either side to step, swipe sideways with two fingers on a trackpad (or one on a touchscreen), or click the page
and use the ← and → keys, to go back through them. Videos play muted on a
loop, at the quality of the post's page; with **Low data** on in Settings, or on a slow connection, they
play a lighter file. With reduced motion or Chrome's Data Saver turned on, they show their still and the light stays
put. A carousel post pages through its images as on posts.design's wall: point at it for its arrows,
drag it with the mouse or swipe over it, and it turns by itself every 8 seconds until you do. A video
in a carousel plays while its slide is showing.

Point at the post to see who posted it and when, as on posts.design's wall. When a person posted it
for a brand, the brand's avatar shows with theirs beside it. Click the post to open its page on
posts.design, where the original post and the video player are; a Cmd- or Ctrl-click opens it in a new
tab.

Point near the top for **Copy for agent** and the settings gear. Copy for agent copies a short prompt
about the post on screen to paste into an AI agent with your own brief: its links, its categories and
subjects, and how to open it with posts.design's MCP server for its media and full details, connecting
it first with a free account if it isn't. The gear opens a menu with posts.design's About page, the
Explorations, Headers and Low data switches, the choice of System, Light or Dark, and posts.design's profiles on X,
LinkedIn and Threads.

Every post takes about the same share of the window, whatever its shape, so a wide post and a square
one weigh alike and only the tallest reach the window's height; a post never grows past one and a half
times its own pixels at your screen's density. Its colours light the page faintly around it and wash softly
across the whole page, which takes on a calm tone of its colour and follows a playing video slowly. In
dark mode the page stays black and only just brightens where the post itself is bright.
It follows your system's light or dark mode unless you choose one in Settings.

## Install

From the [Chrome Web Store](https://chromewebstore.google.com/detail/ifaedhfopgmopmbnnnnikmokimaldfbo),
[Firefox Add-ons](https://addons.mozilla.org/firefox/addon/posts-design-new-tab/) or
[Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/failmjjhhicfepijlfcahjceihkakomc), or from this folder:

1. Download or clone this repository.
2. In Chrome, open `chrome://extensions`, turn on **Developer mode** and select **Load unpacked**.
3. Choose the folder. Open a new tab, and select **Keep it** when Chrome asks.

Remove it from `chrome://extensions` to get Chrome's own new tab back.

## What it does with data

- It asks for no permissions. Chrome's only notice at install is that it replaces the page you see
  when opening a new tab.
- It reads public files from posts.design: `feed/new-tab.xml` (the picks) or, with Explorations on,
  `feed/explorations.xml`. It keeps a copy of each in the page's local storage, so a new tab opens
  without a connection, and reads each again when its copy is over five minutes old, holding the tab for
  at most about a second. Beside it, it keeps the addresses of the posts it has shown you, so the next tab opens on
  one it hasn't, and your theme, Explorations, Headers and Low data if you chose them in Settings.
- With Headers on, it also reads `api/new-tab/headers`, a random draw of 24 headers that is the same
  request for everyone, about once a day or when it has shown them. Which ones it has shown stays in the browser.
- Posts, videos and avatars load from posts.design. With Data Saver on, only the post on screen loads,
  and a video post stays on its still.
- Copy for agent writes to your clipboard only when you click it, and never reads it.
- It has no analytics and no account. Beyond the ordinary requests for the feed, pictures and videos,
  it sends nothing about you. Links to posts.design carry `utm_source=chrome-extension`, so
  posts.design can count visits that came from it. posts.design's privacy policy:
  https://posts.design/privacy.

## How it works

Plain HTML, CSS and JavaScript with no build step and no dependencies:

- `manifest.json`: replaces the new tab page (Manifest V3).
- `newtab.html`: the page, with the filter that caps the light's brightest parts in dark mode.
- `theme.js`: applies System, Light or Dark before the page paints.
- `newtab.js`: reads the feed and shows the posts.
- `newtab.css`: the layout, using posts.design's colours.
- `social-*.png`: posts.design's X, LinkedIn and Threads glyphs, for a light and a dark page.

The feed has the format of posts.design's public Atom feed (`/feed.xml`), with its picks instead of
every post: the newest 50 with
[Media RSS](https://www.rssboard.org/media-rss) pictures and videos. Its own fields, in the
`https://posts.design/ns/feed` namespace, give the title without the account's name, the account that
posted it (`handle`, `kind` brand or person, `avatar`, and a brand's `page`), the brand a person posted it for (`brand`:
`name`, `avatar`, `page`), when it went out (`postedAt`), a carousel's images in order (`slide`:
`url`, `width`, `height`, and `video` for a slide that plays one) and a video's opening frame (`still`: `url`), shown until it plays.

## Licence

MIT. The posts.design name and logo are not covered by the licence.
