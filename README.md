# VidTube + GeoTube

Self-hosted video platform. VidTube is the general platform; GeoTube (`/geotube`) is the moderated corner for mapping and Countryballs videos.

Requirements: Node.js 22.5 or newer (no npm packages needed) and FFmpeg on the PATH for transcoding and thumbnails.

## Start

Double-click `start.cmd`, or run:

```
npm start
```

The site runs on http://localhost:4321. Data (database, uploaded media, thumbnails) lives in `data/`.

## Configuration (`config.json`)

Copy `config.example.json` to `config.json` and fill it in. Nothing in it is required, but **without SMTP settings no real email is sent**: password-reset messages are then only listed under Moderation → Mail outbox.

| Key | Meaning |
|---|---|
| `siteUrl` | Public address of the site, used in email links (e.g. `https://vidtube.lucasswebsite.be`). |
| `adminEmail`, `adminPassword` | The first administrator account, created on the first start only. Use a real mailbox so password resets can reach you. |
| `smtp.host`, `smtp.port`, `smtp.secure` | Your mail server. Port 465 with `secure: true` (SMTPS) or port 587 with `secure: false` (STARTTLS). |
| `smtp.user`, `smtp.pass` | Mailbox login. |
| `smtp.from` | Sender shown to users, e.g. `VidTube <noreply@lucasswebsite.be>`. |
| `frameAncestors` | Extra origins that may embed VidTube in an iframe, e.g. `["http://localhost:5180"]` for the Pindows1 desktop simulator. Empty = same origin only. Env: `FRAME_ANCESTORS` (comma-separated). |
| `giphyApiKey` | GIPHY API key (free at developers.giphy.com) for GIF search in comments and posts. Without it the GIF search button says it is not set up; uploading your own pictures and GIFs always works. |

Environment variables override the file: `PORT`, `GIPHY_API_KEY`, `DATA_DIR`, `SITE_URL`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `FFMPEG_PATH`, `COOKIE_SECURE=1` (behind HTTPS), `TRUST_PROXY=1` (behind a reverse proxy).

## Email

Email is only used for password resets. Sign-in and registration work without it.

## Layout

- `src/` server: `server.js` (HTTP), `db.js` (migrations), `core.js` (helpers), `mail.js` (SMTP client), `routes-*.js` (API), `media.js` (uploads + FFmpeg queue), `geo.js` (GeoTube eligibility check), `seed.js` (first-run data).
- `public/` front-end: a dependency-free single-page app (`js/app.js`, `views.js`, `studio.js`, `admin.js`).

## Views

A view is counted the moment a video or Short starts playing, every time: the same person watching three times is three views, playing a video again after it ended is a new view, and the channel owner's own plays count too. A Short counts each time it scrolls onto the screen; it always restarts from the beginning. Videos start playing automatically when the watch page opens. Watch time and the resume position keep being reported while the video plays.

## Ads

House ads for befriended YouTube channels (`src/ads.js`, list in `DEFAULT_SETTINGS.ads`, avatars in `public/img/ads/`). Every feed page and watch page shows one banner, and the browser remembers which channel it showed last so a refresh or the next page gets a different one. On the watch page (never in Shorts) there is a pre-roll with a given chance: the player is covered by one channel for 5–10 seconds, then the video starts. Moderation → Settings → "Ads for friendly YouTube channels" has the switches, chance, durations, per-channel on/off and how often each ad was shown and clicked.

## YouTube import

Every check reads the channel's RSS feed and the Shorts and Videos tabs of the channel page, because the feed can lag a quarter of an hour or more behind an upload.

`src/youtube.js` follows YouTube channels and puts every new video or Short on VidTube automatically. No YouTube API key is needed: the public RSS feed of each channel is read every few minutes (Moderation → YouTube import, default every 2 minutes), a new video is downloaded with [yt-dlp](https://github.com/yt-dlp/yt-dlp) and then goes through the normal FFmpeg queue like any upload. The YouTube thumbnail, title, description and tags come along, the publish date is the moment of import (so it shows at the top of the feeds), and anything shorter than 1:30 becomes a Short while longer videos become normal videos; the owner can switch that in Studio under Options. The sexual-content detector applies to imported videos as well.

- Followed from the first start: @Belgian_Mapper-t6z, @MapperFromMars and @mapperfromgreece, all into the VidTube channel @Belgian_Mapper. Administrators add or remove channels and choose the VidTube channel per source; "auto" gives a YouTube channel its own VidTube channel at the first import (with the house-ad picture as avatar).
- Only videos uploaded after a channel was followed are imported by themselves. Older videos in the feed are listed as "not imported" with an Import button.
- yt-dlp is looked for in `YTDLP_PATH`, in `data/tools/` and on the PATH; when it is missing the server downloads it from GitHub into `data/tools/`. "Update yt-dlp" on the page runs its self-update, which is needed now and then because YouTube changes.
- A failed download is retried up to 5 times with a growing wait (a premiere or a video YouTube is still processing works later).

## Downloads with creator watermark

Every video and Short is downloadable by default (uploads, GIF uploads and YouTube imports alike; the owner can switch it off per video in Studio → Options → "Allow downloads"). A download never hands out the clean file: like TikTok, `src/watermark.js` re-encodes the video once with the VidTube logo and the creator's **@handle**, alternating every few seconds between the top-left and the bottom-right corner. For a YouTube import the handle is the original YouTube channel; for an upload it is the VidTube channel.

- The watermarked copy is made right after processing, so most downloads start at once. If it is not there yet (older videos, a renamed channel), the viewer sees "Adding the creator watermark…" and the download starts by itself when FFmpeg is done. One watermark job runs at a time.
- Cached as `data/media/<asset>/dl_<hash>.mp4`; `GET /api/videos/:id/download?platform=…` sends it, `&check=1` only reports `{ready, error}`.
- There is no download without watermark, not even for the channel owner or moderators: a clean download is exactly how videos get stolen. The owner still has the original file on their own computer.
- The logo is drawn once into `data/tools/watermark_v1.png` from `public/img/icon-192.png`; the handle text uses Arial Bold / Segoe UI from Windows (`WATERMARK_FONT` overrides the font file). Without FFmpeg the plain file is sent.

## Install as an app

VidTube is a Progressive Web App: `public/manifest.webmanifest` + `public/sw.js`. In Chrome or Edge, open **Get the app** in the sidebar (or `/download`) and click **Install VidTube on this computer**. It then runs in its own window with a desktop and Start-menu shortcut. The service worker caches nothing but an offline page, so the app always shows the latest code; it does need the server to be running.

## Special badges

Two picture badges (`public/img/badges/`) appear next to a name on video cards, the watch page, comments, search and the channel page: **VidTube Owner** (held by exactly one account; giving it to someone else moves it) and **VidTube Moderator**. Administrators give or remove them in Moderation → Users (`PUT /api/admin/users/:id/badges`).

## Halloween event

From 1 October to 1 November (or all year with "Ignore the dates" in Moderation → Settings) the logo becomes a jack-o'-lantern (on VidTube and GeoTube) and the home page shows the event banner. A signed-in viewer who starts 10 videos or Shorts (the number is a setting) unlocks the **GIF maker**: press **GIF** under a comment or in a post, open the **My GIFs** tab, pick a video (the one you are watching, or one from your history), a start time and a length of 1–6 seconds, and FFmpeg turns it into a GIF (`src/halloween.js`). GIFs made this way are tied to the account that made them: nobody else can attach them, and they can be deleted from the same tab. At most 30 per account.



Every video's title, description and tags (and every channel's name and description) are checked against a list of sexual terms (`src/safety.js`). **One match is enough**: the video is held with status `pending` and nobody can watch it until a moderator or administrator approves, restricts or rejects it in Moderation → Review queue (filter "Sexual-content flags"). The creator is told the video is being checked; the moderators get a notification.

- Works on VidTube and GeoTube alike, next to the existing GeoTube topic check.
- Runs when a video is published or edited, when tags change, on every server start and when the term list changes. Moderators can also press "Rescan all videos now" under Platform settings.
- A video a moderator approved stays live as long as its matched terms do not change; a new term sends it back to the queue.
- A channel whose name or description matches gets an automatic report in Moderation → Reports. Channels with unreviewed flagged videos are listed under Channels → "Flagged for sexual content".
- Administrators edit the term list and can switch the detector off under Platform settings. The list contains English and Dutch terms; masked spellings such as `s.e.x` are caught too.
- The detector reads text only. It cannot see what is in the video itself, so it can miss things and it can be wrong; that is why it never rejects anything by itself.

## Community, Shorts and creator tools

- **Shorts** load more automatically while scrolling. Every time a Short comes into view it restarts and counts as a new view. Dislikes are shown, comments can be posted without leaving the Shorts page, and clicking the title shows likes, views, dislikes and the upload time. Admins can switch Shorts off completely under Platform settings; then the feed, shelves, uploads and Shorts pages disappear.
- **Watch page**: a 1–5 star rating (one per account, changeable later) only nudges recommendations after at least 50 votes, so a handful of bad ratings cannot punish a video. New accounts and rating bursts count less. The reason a video is recommended is shown under the player. Repeat/loop replays the video and counts each replay as a view. Collaborators (up to 5 channels) are credited on the watch page.
- **Transparent moderation**: title, description and tags get a rule-based AI-generated label and an age rating (3+ … 18+). Suspected 16+/18+ content waits for a moderator. Creators can switch an incorrect AI label off for their own video. Appeals, reports and suspicious ratings are handled in Moderation.
- **Subscriptions & chats**: favourite channels can be organised in folders, channels can be blocked (hidden from feeds/recommendations but still findable via search), and users can have private chats with text, pictures and GIFs. Message requests, reporting, blocking and privacy settings are supported; GIFs are not allowed in live chat.
- **Live**: creators can start a camera or screen livestream from Studio; viewers get sequential WebM playback and a live chat. Moderators can end a live from Moderation.
- **Back-ups & drafts**: finished uploads get a second master copy under `data/backups/` (restorable in Moderation). The upload form is saved as a draft locally and on the server, so an accidental refresh does not lose the work.
- **Source imports**: the normal YouTube import also brings over the original view, like and comment counts, and tops them up every six hours without losing votes VidTube gained. TikTok profiles can be followed from the same page; private profiles need a browser cookie profile or a `cookies.txt` in `data/tools` (its contents can also be pasted in Moderation → import).
- **House ads**: subscriber counts refresh from the public channel pages (6-hour cache). Administrators can add their own ad channels without editing the source.
- **Moderation graphs**: the uploads-per-day graph (including YouTube imports) can be switched between a line and a bar chart.
- **Anti-bot**: scripted clients and empty user agents get much stricter rate limits; sign-up, login, comments, reactions and view beacons all reject a filled-in honeypot field.
