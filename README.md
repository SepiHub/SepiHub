# Hi, I'm Seph 👋

I build practical software that people use every day: a cross-platform app with its own installer and automatic updates, a website with interactive data stories, and tools with real users. I care about the parts users don't see too. That means security, testing, releases and code that other people can work on.

💼 **4 years of professional experience** as a programmer-analyst and IT analyst (2020–2025): C#/.NET applications, SQL databases and business process automation.

**What I work with:** Dart & Flutter (Windows, Android) · JavaScript, HTML & CSS · Python & SQLite · Lua · Git & GitHub (pull requests, code review, releases) · Windows APIs · HTTPS & networking · automated testing · AI-assisted development (Claude Code)

## Featured project

### [PocketDrive](https://github.com/SepiHub/PocketDrive) · Flutter app for Windows + Android · [latest release](https://github.com/SepiHub/PocketDrive/releases/latest)
<img src="assets/pocketdrive.gif" width="760" alt="PocketDrive demo: opening a PC folder on the phone, swiping through photos, then uploading six pictures">

Turns a folder on your Windows PC into extra storage for your Android phone over home Wi-Fi. You can browse, view photos, stream videos, upload, move and delete, with no cloud account and nothing leaving your home network.

- **Secure by design:** all traffic is encrypted with HTTPS. The phone pairs by scanning a QR code that carries the PC's certificate fingerprint, so it trusts only that PC. Each paired device gets its own key (stored only as a hash), checked on every request, and the server blocks any attempt to reach files outside the shared folder.
- **Smooth media:** streams video with seeking, resume where you left off, subtitles (including tracks built into the video, extracted with FFmpeg) and gallery-style gestures. Photo thumbnails come from Windows itself.
- **Works without setup:** the phone finds the PC on the network by itself (mDNS). On the PC it runs quietly in the system tray and can start with Windows.
- **Shipped like a real product:** a Windows installer, a signed Android app, and one-tap updates in both apps that download from GitHub Releases and check each file's SHA-256 checksum. A one-command script builds and publishes each release.
- **Tested:** 120 automated tests, including security checks for blocked file paths and full HTTPS round trips.
- Three-part codebase: a Windows server app, an Android client app, and a shared package for the protocol both apps speak.

## More projects

### [Quebec Job Tracker](https://github.com/SepiHub/quebec-job-tracker) · data project + website · [live site](https://sepihub.github.io/quebec-job-tracker/)
<img src="assets/jobtracker.gif" width="760" alt="Quebec Job Tracker demo: adding a CV that fills in the town, seeing new jobs picked for it, opening the best field, marking a job as applied, then switching to light mode">

Finds current jobs in Quebec and ranks them by how well they match your CV, across 12 fields from programming to health care.
- **Private by design:** the CV (PDF, Word or text) is read inside the browser and never uploaded. A content security policy stops the page from contacting any other site.
- **Explains every match:** a match % and odds for each job, with the skills you have, the ones you're missing, and why the odds dropped
- **Data pipeline:** a Python collector reads Canada's Job Bank at the pace the site asks for, saves the ads to SQLite, and filters out mass-posted copies. GitHub Actions is set up to update it daily.
- **SQL analysis:** cleaned a year of Quebec tech postings, where 5,038 ads came down to 1,851 real ones once mass-posted ads, reposts and copies were removed
- Automated tests cover the data cleaning, the matching and the website itself

<sub>The recording uses a made-up CV. The odds are a rule of thumb, not a real probability.</sub>

### [StreamChatters](https://github.com/SepiHub/StreamChatters) · data website · [live site](https://sepihub.github.io/StreamChatters/)
<img src="assets/streamchatters.gif" width="760" alt="StreamChatters demo: sorting through the stats table, hovering channels on the scatter chart, then opening one channel to see its history">

Compares how active a Twitch streamer's chat is with how many people are watching, for any dates you pick. It covers 316 VRChat channels, almost 32,000 streams and over 70 million chat messages.
- A Python script gathers public viewer and chat data, removes bots, and builds a SQLite database
- The whole database runs in the visitor's browser (SQLite compiled to WebAssembly), so there's no server to run or pay for
- Each channel is compared with a trend line for its size, and numbers far from normal are shaded with an explanation
- Sortable table, interactive chart, and a page per channel with its history

<sub>Channel names are replaced in the recording. An unusual number is a reason to look closer, not proof of anything.</sub>

### [GuildWrapped](https://github.com/SepiHub/GuildWrapped) · website · [live site](https://sepihub.github.io/GuildWrapped/)
<img src="assets/guildwrapped.gif" width="720" alt="GuildWrapped demo: picking a member card and playing their year as a series of story slides">

A "Spotify Wrapped"-style yearly recap for an online gaming community. Each member gets a card that plays their year as a slide-by-slide story.
- Turns raw activity data into story slides and skips any slide that has no data
- Members submit their data by pasting a code. The site validates it with a CRC32 checksum and decodes it, so nobody needs a GitHub account.
- Keeps a version history per member, with a "since last time" comparison
- Plain HTML, CSS and JavaScript with no framework, hosted on GitHub Pages

### [GatherMaxing](https://github.com/SepiHub/GatherMaxing) · published plugin
<img src="assets/gathermaxing.gif" width="760" alt="GatherMaxing illustrated demo: loot values floating up, tooltips, the skill book and the trainer map">

A real-time stats overlay for World of Warcraft, published on CurseForge. It shows what each action is worth as it happens, and keeps session history with gold per hour. <sub>(The demo above is illustrated, not in-game footage.)</sub>
- Live prices read from another plugin's public API, with a fallback when it's missing
- Sortable history tables, plus a per-session breakdown that saves each price at the time it was earned
- Migrates saved user data safely from one version to the next

### [GFoA Guild Sync](https://github.com/Harl3yVT/gfoa-guildsync) · open-source contributor
<img src="assets/gfoa.gif" width="760" alt="Guild leaderboard illustrated demo: sorting the Overall tab, a player climbing the World PvP board, then the Gold ranking">

I contribute to another developer's project through reviewed pull requests. **8 pull requests merged**, including:
- A new **leaderboard tab** comparing members on several stats ([#15](https://github.com/Harl3yVT/gfoa-guildsync/pull/15), [#19](https://github.com/Harl3yVT/gfoa-guildsync/pull/19), [#20](https://github.com/Harl3yVT/gfoa-guildsync/pull/20), [#27](https://github.com/Harl3yVT/gfoa-guildsync/pull/27))
- A **kill board** with filtering rules ([#13](https://github.com/Harl3yVT/gfoa-guildsync/pull/13)), and a bug fix for a counter stuck at zero ([#22](https://github.com/Harl3yVT/gfoa-guildsync/pull/22))
- Smaller UI improvements ([#12](https://github.com/Harl3yVT/gfoa-guildsync/pull/12), [#14](https://github.com/Harl3yVT/gfoa-guildsync/pull/14))

<sub>(The demo is illustrated from the addon's layout, with made-up players.)</sub>

→ [All my pull requests](https://github.com/Harl3yVT/gfoa-guildsync/pulls?q=author%3ASepiHub)

<!-- Optional: add a way to contact you, e.g. email or LinkedIn -->
