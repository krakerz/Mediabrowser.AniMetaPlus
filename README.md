<div align="center">

# AniMeta+

**Anime metadata for Emby and Jellyfin from AniDB, AniList and MyAnimeList, with the server's own TVDB and TMDB providers as fallbacks.**

[![Latest Release](https://img.shields.io/github/v/release/krakerz/Mediabrowser.AniMetaPlus?style=for-the-badge&logo=github&label=Release&color=7EC8E3)](https://github.com/krakerz/Mediabrowser.AniMetaPlus/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/krakerz/Mediabrowser.AniMetaPlus/total?style=for-the-badge&label=Downloads&color=4A5A6A)](https://github.com/krakerz/Mediabrowser.AniMetaPlus/releases)
[![Platform](https://img.shields.io/badge/Emby%204.10%2B%20%7C%20Jellyfin%2010.11-.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://github.com/krakerz/Mediabrowser.AniMetaPlus/releases/latest)
[![License](https://img.shields.io/github/license/krakerz/Mediabrowser.AniMetaPlus?style=for-the-badge&color=5C7CFA)](LICENSE)

[Installation](#installation) • [Features](#features) • [Dependencies](#dependencies) • [Building](#building-from-source) • [Usage](#usage) • [FAQ](#faq) • [Credits](#credits)

</div>

![AniMeta+ settings page](https://gist.githubusercontent.com/krakerz/072045a807d5dbdb5bb80ad6dbc0ce29/raw/screenshot.png)

## Description

AniDB bans an IP address when it is asked too often, and every install of the old Jellyfin AniDB plugin shared one borrowed client name, so one busy library could get the whole user base banned. Native TVDB and TMDB metadata is often wrong for anime.

AniMeta+ identifies anime from a local AniDB titles dump and mapping files first, and only asks AniDB with the user's own registered client name. It remembers every failed request so it does not repeat it, and fills each field from other sources in an order the user sets. One codebase builds two plugins, one for Emby and one for Jellyfin.

> [!IMPORTANT]
> AniDB is never queried until you register your own client name on anidb.net and test it under **Clients & keys**. Releases before 2.0.0 targeted Jellyfin 12; current releases target Emby Server 4.10+ and Jellyfin 10.11.

## Features

### Metadata & sources

- Works on Emby Server 4.10+ and Jellyfin 10.11 (separate DLL for each); releases before 2.0.0 targeted Jellyfin 12
- Sources: AniDB (needs your own client name; off until set), AniList (no key), MyAnimeList (official API with a client id, or Jikan), Anime News Network (extra staff, studios, rating and English episode titles where AniDB links an entry, with optional FlareSolverr support for Cloudflare checks), plus the server's installed TheTVDB and TheMovieDb providers, asked by AniMeta+ itself even when unticked in the library
- Source order per kind of data: titles, overview, dates & studios, genres & tags, rating, cast & staff, episodes, poster, fanart, banner, logo
- Genres/tags, rating (vote-weighted) and cast are combined across sources; the rest comes from the first source that has it
- Genres and tags can be rebuilt for the whole library from the answers already cached (button on the Sources tab, and a daily task), without asking AniDB (and optionally asking MyAnimeList and AniList when uncached); locked genres and tags are left alone
- Images from every source in the image order, labelled by source in the image picker, such as "AniMeta+ (AniList)"
- AniDB, MyAnimeList, AniList and Anime News Network links on shows and movies
- Upcoming and missing episodes: automatic on Emby (from TheTVDB renumbered to the library's seasons, or cached AniDB air dates); supported on Jellyfin via TheTVDB and its Missing Episode Fetcher ticked below AniMeta+
- Adult content is always included; AniDB's restricted flag still sets the parental rating

### Identification & resilience

- Identification without network: local titles dump (`anime-titles.dat.gz` or `.xml.gz`), AniBridge and Anime-Lists mappings, manual mappings; folder notes like "(Fall)" or "[BD]" are ignored
- Every failed request is remembered as a block, either for the whole source (ban, rate limit, server down, Cloudflare check, refused key) or for one item (not found, unreadable), with growing backoff; blocks can be lifted or pinned by hand
- Per source, when it is blocked: Pause (item keeps its data and waits), Switch (next source fills in, replaced automatically later), or Switch + review (replacement waits for Accept / Keep / Lock)
- Unmatched list with filter box, sortable columns, suggestions from the titles dump, title search, AniList and MyAnimeList search, and mapping by AniDB, AniList or MyAnimeList id or link; a show AniDB has no entry for is filled from AniList, MyAnimeList, TVDB and TMDB
- Identify by title, AniDB id, MyAnimeList id, AniList id, TVDB id or TMDB id (searches AniList, MyAnimeList, TVDB and TMDB by name with posters, years and labels; Emby shows the id fields)
- Titles dump downloaded by a scheduled task or by hand, never more than once every 3 days
- Cached AniDB, AniList and MyAnimeList answers listed with the date scans reuse them until, and reset per source
- Request gaps per source can be raised but never set below their defaults

### Library management & UI

- Library scan task that identifies the whole library from local data each run; only shows that need a new AniDB answer are paced, by AniDB's bursts, rests and daily cap on the Sources tab
- Settings page (reopens on the last tab used, with counts on Unmatched, Review and Blocks) with Status (including a GitHub update check at most every 6 hours while open), Sources, Clients & keys, Titles dump, Unmatched, Mapping, Review, Blocks, Image overrides, General and Import/Export tabs; recent request log
- Export/Import of mappings, the ids set or verified on the Mapping tab, review decisions and pinned blocks (never keys), usable across Emby and Jellyfin
- Takes over settings and any active ban from the earlier AniDB plugin on first start; existing AniDB ids on items are kept

## Dependencies

### Runtime

- **Media server**: Emby Server 4.10+ (runs plugins on .NET 8) or Jellyfin 10.11 (`targetAbi` `10.11.0.0`, `net9.0`; releases before 2.0.0 targeted Jellyfin 12).
- **Optional server plugins**: TheTVDB and TheMovieDb (if enabled in AniMeta+'s source order).
- **Optional external services and credentials** (depending on enabled sources):
  - AniDB registered client name (required to query AniDB).
  - MyAnimeList client id (or Jikan).
  - FlareSolverr (optional, for Anime News Network when behind Cloudflare; must share the server's public IP).
- `LiteDB` (`5.0.21`) is merged into `AniMetaPlus.dll` via ILRepack, so no separate runtime library is required.

### Build

- **.NET SDK 10.0** (CI builds with .NET SDK 8.0, 9.0 and 10.0; .NET 10 SDK alone auto-restores the `net8.0` and `net9.0` targeting packs and NuGet dependencies including `ILRepack` and `LiteDB`).
- **ASP.NET Core 10.0 runtime** (`Microsoft.AspNetCore.App` `10.0.0`), required only to execute the unit test binary (`tests/AniMetaPlus.Tests` targets `net10.0`).

## Installation

| Server | Target | Release artifact | Install method |
|---|---|---|---|
| **Emby Server 4.10+** | `.NET 8` | `AniMetaPlus-Emby-v<version>.zip` | Copy `AniMetaPlus.dll` to plugins folder |
| **Jellyfin 10.11** | `.NET 9` (`targetAbi` `10.11.0.0`) | `AniMetaPlus-Jellyfin-v<version>.zip` | Plugin repository (recommended) or manual folder |

### Emby

1. Download the Emby zip for your server from the GitHub release and copy `AniMetaPlus.dll` into Emby's plugins folder:
   - Linux package: `/var/lib/emby/plugins`
   - Docker: `/config/plugins`
   - Windows: `%AppData%\Emby-Server\programdata\plugins`
2. Restart Emby.
3. Open Settings > AniMeta+ and go to **Clients & keys**. Enter your own AniDB client name (register one on anidb.net, under your profile, "Client registration") and press **Test**. AniDB is not asked anything until a client name is set. (Optional: enter a MyAnimeList client id, or turn on Jikan.)
4. In the anime library's settings, tick AniMeta+ as metadata and image downloader for Series, Season and Episode, and untick TheTVDB and TheMovieDb. AniMeta+ still uses them itself where its source order lists them.
5. Optional: put AniDB's `anime-titles.dat.gz` in `<plugins>/configurations/AniMetaPlus/` so anime can be identified at once. Otherwise the "Refresh AniDB titles dump" task downloads it, at most once every 3 days.

### Jellyfin

From the plugin repository (updates show up in Jellyfin by themselves):

1. Open Dashboard > Plugins > Manage Repositories, add a repository named `AniMeta+` with the URL `https://raw.githubusercontent.com/krakerz/Mediabrowser.AniMetaPlus/manifest/manifest.json`, and save.
2. Find AniMeta+ in the plugin catalog under Anime, install it, and restart Jellyfin.

If you installed it by hand before, delete that `AniMetaPlus_*` plugin folder first, so that Jellyfin does not load two copies.

By hand instead:

1. Download the Jellyfin zip for your server from the GitHub release. Create the folder `<jellyfin config>/plugins/AniMetaPlus_<version>/` (for example `AniMetaPlus_2.25.1.0`) and copy `AniMetaPlus.dll` into it (when updating, replace the DLL in the `AniMetaPlus_*` folder you already have instead of adding a second one):
   - Linux package: `/var/lib/jellyfin/plugins`
   - Docker: `/config/plugins`
   - Windows: `%ProgramData%\Jellyfin\Server\plugins`
2. Restart Jellyfin.

Then, either way:

3. Open Dashboard > Plugins > AniMeta+ and go to **Clients & keys**. Enter your own AniDB client name and press **Test**. AniDB is not asked anything until a client name is set. (Optional: enter a MyAnimeList client id, or turn on Jikan.)
4. In the anime library's settings, tick AniMeta+ as metadata and image fetcher for Series, Season and Episode, and untick TheTVDB and TheMovieDb. AniMeta+ still uses them itself where its source order lists them, so the TheTVDB plugin must stay installed for TVDB data.
5. Optional: put `anime-titles.dat.gz` in `<plugins>/configurations/AniMetaPlus/` as for Emby.

## Building from source

Prerequisites: .NET SDK 10.0 (the `net8.0` and `net9.0` targeting packs are restored automatically).

```bash
git clone https://github.com/krakerz/Mediabrowser.AniMetaPlus.git
cd Mediabrowser.AniMetaPlus
dotnet build AniMetaPlus.slnx -c Release
```

Outputs (LiteDB is merged into each DLL):

- `src/AniMetaPlus.Emby/bin/Release/net8.0/merged/AniMetaPlus.dll`
- `src/AniMetaPlus.Jellyfin/bin/Release/net9.0/merged/AniMetaPlus.dll`

<details>
<summary>Project layout & running tests</summary>

Tests require the ASP.NET Core 10.0 runtime (`Microsoft.AspNetCore.App` `10.0.0`):

```bash
dotnet tests/AniMetaPlus.Tests/bin/Release/net10.0/AniMetaPlus.Tests.dll
```

Layout:

- `src/Shared`: all logic, compiled into both plugins
- `src/AniMetaPlus.Emby`: Emby host (`net8.0`)
- `src/AniMetaPlus.Jellyfin`: Jellyfin host (`net9.0`)
- `tests/`: unit tests (`net10.0`)

</details>

## Usage

### Quick start

1. Register an AniDB client on anidb.net and enter the name under **Clients & keys**, then press **Test**.
2. Create an anime library with only AniMeta+ ticked as metadata provider (untick TheTVDB and TheMovieDb).
3. Scan the library.

### Settings

- **Status** (*Sources and AniDB queue*, *Waiting for a source*, *Stand-in values*, *Recent requests*): running AniMeta+ version and whether a restart is needed to load an update, GitHub update check (at most every 6 hours while open), ban and block state, request queue, mapping freshness, and recent requests
- **Sources**: enable sources, drag sources into the order each kind of data is asked in, and choose the mode for a blocked source; **Genres and tags** rebuilds every anime's genres and tags from the cached answers (never asking AniDB), once a day if ticked or with Rebuild now, and can ask MyAnimeList and AniList for shows they have no cached answer for
- **Clients & keys**: AniDB client name, MyAnimeList client id, Jikan, and the Test buttons
- **Titles dump**: location and state of the AniDB titles dump
- **Unmatched**: items AniMeta+ could not identify, with filter box, sortable columns, suggestions and manual mapping
- **Mapping**: every identified show's ids with links to each site, what the id check corrected or flagged (including TVDB conflicts, where the AniDB entry and its MyAnimeList or AniList entry are filed under different TVDB shows), and Verify / Revert / Set manually (AniDB, MyAnimeList, AniList, TVDB and TMDB ids; ids you type are kept) / Lift manual; shows mapped by hand on the Unmatched tab are marked and their hand mapping can be removed here
- **Review**: replacement values waiting for Accept / Keep / Lock, with field/text filters, sortable columns, and Accept / Keep / Lock all matching
- **Blocks**: remembered failures, sortable and filterable by source, kind, reason or text, with lift, pin and lift-all-shown
- **Image overrides**: posters the AniDB poster task replaced, side by side with the previous ones, to revert, acknowledge, or forget missing; reverting runs in the background with progress shown, and reverted items are skipped by later runs
- **General** (*Settings*, *Cached answers*): title language for shows and, separately, for episodes (every source; romaji only from AniDB), where season details and season names come from, searchable alternative titles, **Anime News Network** (extra staff, studios, rating and English episode titles where AniDB links an entry; English dub cast off by default; FlareSolverr address and timeout for Cloudflare checks using the same public IP as the server), plus the other plugin options and per-source cached answer management under *Cached answers*
- **Import/Export**: mappings, the ids set or verified on the Mapping tab, review decisions and pinned blocks (never keys)

### Source modes

When a source is blocked, the mode decides what happens to the items it would fill:

- **Pause**: the item keeps its data and waits for the source to recover.
- **Switch**: the next source in the order fills in, and is replaced automatically later.
- **Switch + review**: the replacement waits in the Review tab for Accept / Keep / Lock.

### Scheduled tasks

All tasks appear under the `AniMeta+` category:

- **Refresh AniDB titles dump**: every 12 hours; downloads only when due (at most every 3 days).
- **Process AniMeta+ queues**: every 30 minutes; refreshes items waiting for a source, items holding stand-in values, and items mapped by hand.
- **Identify anime libraries**: hourly; identifies the whole library from local data and sends AniDB only what is left of its current burst and daily cap. It also checks the shows already identified against the mappings and the titles dump, corrects wrong AniList, MyAnimeList and (where two pieces of evidence agree) AniDB ids, and refreshes those shows with their metadata replaced.
- **Group anime franchises into collections**: daily; when the option is on, puts sequels, prequels, side stories and summaries in the library into one collection per franchise, read from cached AniDB answers, named "<first show> Collection" with the earliest entry's poster and backdrop. Collections made by hand are left alone. A collection the task made is deleted once its franchise is gone and fewer than two items are left in it; the shows themselves are never touched.
- **Apply alternative titles to original titles**: daily; writes each anime's alternative titles from the titles dump and cached AniList/MyAnimeList answers into its original title, or takes them out when the option is off. No requests, no refresh.
- **Rebuild genres and tags from cached answers**: daily, when the option on the Sources tab is on; rebuilds each anime's genres and tags from the cached AniDB, AniList and MyAnimeList answers in the Genres & tags order, never sending a request to AniDB. Only a show with a MyAnimeList or AniList id and no cached answer from that source is asked for, when that option is on. Locked genres and tags are left alone.
- **Fill missing posters from cached AniDB answers**: manual only; gives anime without a poster AniDB's picture from the cached answer, without asking the AniDB API.
- **Replace posters with AniDB's from cached answers**: manual only; replaces every anime poster with AniDB's, named by the cached answer, without asking the AniDB API. The previous poster is kept on the Image overrides tab until you acknowledge or revert it. Other images are kept.

### Season mapping and overrides

- Identification uses a TMDB, IMDb or TVDB id another provider has already settled on, looked up in the mapping sources. With no id, the name is matched against the titles dump.
- Season placement comes from the [AniBridge mappings](https://github.com/anibridge/anibridge-mappings), then the [Anime-Lists](https://github.com/Anime-Lists/anime-lists) anime list. Both are cached and refetched only when the publisher says the file has changed. Where neither places a season, AniDB's sequel and prequel relations are used.
- A mapping override file you write is the last word on the entries it names. It is described in [docs/mapping-overrides.md](docs/mapping-overrides.md), which also covers ranges, ratios and movies.

### Data locations

- `<plugins>/configurations/AniMetaPlus/`: database `animetaplus.db`, `decisions.json` (a copy of your review decisions) and the titles dump.
- `<plugins>/configurations/AniMetaPlus/cache/`: what AniDB, AniList and MyAnimeList answered (one entry per anime), cast details and the mapping files. Kept out of the server's cache folder so that the server's cache cleanup does not delete them; reset them per source on the General tab.

## FAQ

**Why is AniDB not asked anything?**
No client name is set, or AniDB rejected it. The Status tab shows which.

**Will a different client name lift an AniDB ban?**
No. Bans are per IP address.

**Why untick TheTVDB/TheMovieDb but keep them installed?**
AniMeta+ calls them itself, only for what its source order says. If they were ticked in the library, the server would also run them for everything, and providers ticked below AniMeta+ would fill any fields it left empty with their own data.

**An anime was not identified.**
Open the Unmatched tab and pick a suggestion, search by title, search AniList and MyAnimeList, or paste an AniDB, AniList or MyAnimeList id or link. Map now refreshes it. Anime too new for AniDB are mapped to their AniList or MyAnimeList entry and move to AniDB by themselves once the mappings list them there.

**What happens when a source is down?**
It is blocked and retried with backoff. Depending on the mode, the item either pauses or falls back to the next source.

**A refresh does not change anything.**
Scans and scheduled tasks reuse fetched answers for the days set under General. A refresh you start by hand asks AniList and MyAnimeList again, and AniDB once its answer is a day old: AniDB asks clients not to fetch the same anime more often.

**How do I get upcoming episodes?**
On Emby it is automatic: AniMeta+ lists a show's episodes from TheTVDB, renumbered to the library's seasons, or from AniDB air dates it has already fetched, and nothing extra is asked of AniDB. On Jellyfin, tick TheTVDB and its Missing Episode Fetcher below AniMeta+ in the anime library, and turn on "Display missing episodes" in each user's settings to see them inside seasons.

**Can I move my mappings between Emby and Jellyfin?**
Yes, using Import/Export.

## Credits

AniMeta+ started as a fork of [jellyfin/jellyfin-plugin-anidb](https://github.com/jellyfin/jellyfin-plugin-anidb), taken from its `master` branch in September 2026. Thanks to [its contributors](https://github.com/jellyfin/jellyfin-plugin-anidb/graphs/contributors) and to everyone listed in [CONTRIBUTORS.md](CONTRIBUTORS.md).

- From upstream, with changes: the AniDB provider core under `src/Shared/Providers/AniDB/` (title matching, AniBridge and Anime-Lists mappings, season resolving, mapping overrides, similar anime, episode and description parsing), the Jellyfin service registration, the original unit tests and `docs/mapping-overrides.md`.
- New in AniMeta+: the Emby plugin, the AniList, MyAnimeList, Anime News Network, TheTVDB and TheMovieDb sources and the source order, blocks and review, the request pacing, and the settings page.

Licensed under **GPL-2.0**, see [LICENSE](LICENSE). The bundled Lucide icons are under the **ISC** license, see [src/Shared/Web/LICENSE-lucide.txt](src/Shared/Web/LICENSE-lucide.txt). Data and mappings are supplied by AniDB, AniList, MyAnimeList, Anime News Network, AniBridge and Anime-Lists.

---

### Notes

Built and maintained with the help of AI.
