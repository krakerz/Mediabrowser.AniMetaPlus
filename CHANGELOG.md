# Changelog

All notable changes to AniMeta+ are documented here. The format follows Keep a Changelog, and the project uses semantic versioning.

## [Unreleased]

## [2.25.1] — 2026-11-28

### Fixed
- The log line for a season that stops short of its AniDB entry's end shows all its values

## [2.25.0] — 2026-10-26

### Changed
- The Jellyfin plugin's requests identify as AniMeta+ instead of the Jellyfin AniDB plugin
- Source files taken from the Jellyfin AniDB plugin carry a notice of their origin, and its authors are credited in the README and CONTRIBUTORS.md

## [2.24.1] — 2026-10-23

### Fixed
- A movie mapped by hand to an AniList or MyAnimeList entry is filled from it instead of asking AniDB with that id, which AniDB refused
- Movies that kept such a link as their AniDB id stop sending it to AniDB

## [2.24.0] — 2026-10-23

### Added
- Set manually on the Mapping tab also takes TVDB and TMDB ids, and keeps any id you type
- Set manually finds the AniDB entry from a TVDB id when no AniDB, MyAnimeList or AniList id is given
- The Mapping tab marks a show as TVDB conflict when its AniDB and MyAnimeList or AniList entries are filed under different TVDB shows, with both ids and the reason

### Fixed
- A show whose AniDB mapping names a TVDB series TheTVDB has deleted gets the TVDB id its MyAnimeList or AniList entry is filed under

## [2.23.1] — 2026-10-22

### Fixed
- Identify results on Emby showed blank posters, because Emby's web client has the server fetch them and the server could not reach the address

## [2.23.0] — 2026-10-22

### Added
- The Status tab says when a newer AniMeta+ release is out on GitHub, with a link to it; checked at most every 6 hours while the settings page is open

## [2.22.0] — 2026-10-21

### Added
- Upcoming and Missing episodes for anime series on Emby, from TheTVDB renumbered to the library's seasons, or from cached AniDB air dates
- On Jellyfin, ticking TheTVDB and its Missing Episode Fetcher below AniMeta+ in the anime library adds upcoming episodes

## [2.21.0] — 2026-10-21

### Added
- Page arrows at the top of the Unmatched, Review, Blocks, Status and Image overrides lists
- Filter box on the Unmatched tab
- Counts on the Unmatched, Review and Blocks tab buttons
- The settings page reopens on the last tab used
- Accept, Keep and Lock all matching on the Review tab
- Field and text filters on the Review tab
- Sortable columns on the Unmatched and Review tabs
- Image overrides marks posters of shows no longer in the library, with a Forget missing button
- Identify also searches AniList, MyAnimeList, TheTVDB and TheMovieDb by name
- Identify offers AniList and MyAnimeList entries AniDB does not list yet
- Identify results can show posters and years from AniList, MyAnimeList, TheTVDB and TheMovieDb
- Identify posters carry a label: base show or season, how the result matched, and its sites

### Changed
- List tabs share one toolbar layout
- Image overrides page arrows moved from the bottom to the top
- The General tab groups its settings into sections, and settings that depend on another are greyed out while it is off
- Search on the Unmatched tab covers the current page
- Lift all shown on the Blocks tab is now Lift all matching

### Fixed
- Forget reverted appears right after a revert
- Revert skips shows no longer in the library instead of counting them as reverted

## [2.20.0] — 2026-10-21

### Fixed
- A season missing its last episodes no longer pushes its leftover AniDB episodes onto the start of the next season
- A season missing its first episodes is no longer read as numbered straight through the show, which shifted every episode
- Seasons and episodes follow the current mapping again when it changes, instead of keeping the AniDB entry stored on an earlier refresh; an AniDB id you set on a season by hand still wins
- Season 1 follows a mapping file that places it in a different AniDB entry, like its episodes already did
- A slow TheTVDB or TheMovieDb lookup gets 90 seconds instead of 20, and timing out blocks only that show instead of the whole source
- Items waiting for a source that is resting or at its hourly or daily cap are no longer refreshed every queue run just to wait again
- Two AniDB requests at once can no longer go one past the hourly or daily cap

## [2.19.0] — 2026-10-21

### Added
- Sources tab: "Genres and tags" rebuilds every anime's genres and tags from the answers already cached, never asking AniDB, so shows that lost their AniDB tags get them back without a refresh. A "Rebuild now" button, a daily task, and an option to ask MyAnimeList and AniList for shows they have no cached answer for. Locked genres and tags are left alone
- Import/Export carries the ids you set or verified on the Mapping tab, and puts imported hand-set ids on the shows in the library

### Changed
- Mapped by hand moved from the Unmatched tab to the Mapping tab: such shows are marked "mapped by hand", can be filtered, and the hand mapping can be removed there

## [2.18.0] — 2026-10-21

### Added
- Shows and movies get their Anime News Network id where AniDB links one, with an Anime News Network link on the item's page next to the AniDB, MyAnimeList and AniList ones
- Extra data from Anime News Network for shows and movies AniDB links to it: directors, writers, composers and producers the item does not have yet, the animation studio, ANN's rating as one more part of the combined rating (from 10 votes), and English episode titles where the episode would otherwise have none or only "Episode N". Each ANN entry is fetched at most once a week, one request a second, and no images are taken. On by default; General tab
- The English dub cast from Anime News Network, added after the existing cast. Off by default; General tab
- "Identify anime libraries" gives every show and movie that lacks one the Anime News Network id its cached AniDB answer names, without a request, so the whole library gets its ANN links without being refreshed
- FlareSolverr for Anime News Network: where ANN answers with Cloudflare's security check, AniMeta+ asks the FlareSolverr you set in General to solve it, keeps the cookie and user agent it gets in its database, and sends them with later ANN requests until ANN asks again. FlareSolverr is only used for that check, at most once every 10 minutes, and has to reach the internet from the same public IP as the server. Its address and the longest it may take (default 90 seconds) are in General
- A source that starts answering with a Cloudflare security check (or a Cloudflare refusal page) is named as such: a warning in the log once per source, and "(a Cloudflare security check)" in the failure, so the block on the Blocks tab says it too. Covers AniDB, the titles dump, AniList, MyAnimeList and Jikan

### Changed
- Mapping tab: the count and page buttons sit in the filter row as "250 of 250  ‹ 2 / 3 ›" instead of a row of large buttons of their own

### Fixed
- Setting a show's ids by hand left the TVDB, TMDB and IMDb ids it had, which could be another show's (Charlotte kept a different show's TVDB and TMDB ids). The TVDB and TMDB ids now come from the mappings of the AniDB entry you give, or are cleared where the mappings have none, and the IMDb id is cleared for the server's own providers to fill again. Revert puts the old TVDB and TMDB ids back too
- After setting a show's ids by hand or reverting them, its images are replaced as well as its metadata, since its poster and backdrop were found under the old ids

## [2.17.0] — 2026-10-20

### Added
- Mapping tab: a show whose ids are set by hand with a MyAnimeList or AniList id and no AniDB id is linked to the AniDB entry the mappings file under that id, and is filled from AniDB like any other. Where the mappings file none, the show is filled from MyAnimeList and AniList alone, rather than matched to whatever its name comes nearest

### Changed
- Mapping tab: the AniDB id is no longer needed to set a show's ids by hand, as a show may have no AniDB entry at all. One of the AniDB, MyAnimeList and AniList ids is enough
- Mapping tab: a show set by hand is listed under Manual only, and no longer under "Needs a look", which is for the ids that need attention

## [2.16.1] — 2026-10-20

### Fixed
- Stand-in values with no show name on the Status tab, which never went away: a season reading its own AniDB entry ran the show's full lookup, which also asked AniList, MyAnimeList, TVDB and TMDB about the entry and recorded stand-ins for it with no show to refresh. A season now reads only AniDB's answer for its entry, and the stand-ins and reviews left that way are removed once at startup
- Stand-in values that never got replaced, so "Process queues now" queued nothing: when a show was identified as another AniDB entry (as the id check does), its stand-ins stayed under the old entry. Refreshing the show only ever recorded the new one, so the old stand-ins stayed waiting and the queue kept refreshing the show for them. Each queue run now drops the records kept for an entry the show at that folder no longer has

## [2.16.0] — 2026-10-19

### Added
- Mapping tab: every identified show with its AniDB, MyAnimeList, AniList, TVDB and TMDB ids, each linking to the show's page on that site, and what the id check did to it (corrected, with the old ids and why, or possibly wrong). Sortable and filterable, 100 shows a page
  - **Verify** confirms a show's ids; the id check leaves it alone while they stay the same
  - **Revert** puts back the ids a correction replaced and keeps them by hand
  - **Set manually** takes the AniDB id, and optionally the MyAnimeList and AniList ids, you enter. The plugin then never decides that show's ids itself, neither in the id check nor when the show is refreshed; its metadata is still fetched from them
  - **Lift manual** hands the show back to the plugin

### Fixed
- Genres and tags lost AniDB's tags when a show was refreshed while AniDB was resting, capped or banned and set to Pause: the list built from AniList and MyAnimeList alone was recorded as final. Now a genre, tag, rating or cast list built without one of its sources waits for that source, and the queue fills it in once the source answers. Lists that lost AniDB this way before are marked once at startup to be filled again, within AniDB's limits
- A stand-in replaced once its source answers now actually changes on the show: the queue refreshes it with its metadata replaced, since both servers keep a title, overview, genres and tags a show already has on a plain refresh

## [2.15.3] — 2026-10-19

### Fixed
- The id check confirmed a show held as a later season whenever the show's own year matched it: AniDB titles a later season by its year, "Kusuriya no Hitorigoto (2025)", and that year was the wrong entry's. Only a year written in the folder name is used now. Kusuriya no Hitorigoto, Spy Kyoushitsu, Log Horizon, SHY and others held as a later season are corrected
- A show whose folder holds a Season 01 folder is corrected to the entry that starts its TVDB show, even when it is held as another season of that show and its folder name matches no title exactly, such as Monogatari held as Monogatari Series: Second Season, or "Kanojo, Okarisimasu" held as its 2nd season. A later season kept in a folder of its own has no Season 01 and is left alone
- The AniBridge mappings now and then link an AniDB entry to another season's MyAnimeList entry (Bungou Stray Dogs to its 2nd Season). Where AniList's cached answer for the linked entry names a MyAnimeList id, that one is taken, in the id check and when a show or season is refreshed

## [2.15.2] — 2026-10-19

### Changed
- "Identify anime libraries" no longer holds a correction or a newly identified show back until AniDB has requests to spare. The ids are saved and the show is refreshed straight away, filled from the other sources; a field AniDB has to fill takes a stand-in that the queue replaces once AniDB answers, within its rests, caps and bans as before. Only where AniDB comes first for the title, overview or dates does a show still wait for it, rather than be shown under a stand-in title

## [2.15.1] — 2026-10-19

### Fixed
- The id check left a folder holding a whole franchise, such as "Natsume Yuujinchou", identified as one of its specials or movies, because that entry belongs to the same TVDB show. Where the TVDB id and the folder name agree on the first entry, it is now corrected
- An AniDB id only the TVDB id disagreed with was always just logged. It is now corrected where the folder name reads as the TVDB entry's title and clearly not as the current one's, such as "Nakanohito Genome" held as Utawarerumono. A later season kept in its own folder is still left alone
- A year in the show's folder name, as "Ranma (1989)", now comes before the show's own year when the folder name is looked up, since the show's year may be the wrong entry's

## [2.15.0] — 2026-10-19

### Added
- "Identify anime libraries" also checks the shows already identified, from local data only (the mapping sources and the titles dump, no requests):
  - AniList and MyAnimeList ids that differ from the ones the AniBridge mappings link to the show's AniDB entry are corrected
  - An AniDB id is corrected where the show's TVDB id and its folder name both point to the same other entry, such as The Beginning After the End holding Gekijouban Tiger & Bunny's id. Where only one of them disagrees, or they disagree with each other, the show is logged as possibly wrong and left as it is
  - A corrected show is refreshed with its metadata replaced, since both servers keep a title and overview a show already has on a normal refresh. That refresh reuses cached AniDB answers, and one that would ask AniDB counts against the same AniDB limits as the rest of the task
  - Each correction is logged with the old and new ids. A show checked once is not checked again until its ids change or the server restarts

### Changed
- Shorter scheduled task descriptions
- Franchise collections are named "<first show> Collection", such as "Sword Art Online Collection". Collections the task made earlier are renamed on its next run, unless you renamed them
- A franchise that no longer exists, because a show in it was re-identified as another anime or left the library, loses the shows the task put in, and its collection is deleted once fewer than two items are left. A collection you renamed and added your own items to is kept

## [2.14.2] — 2026-10-19

### Added
- The settings are written to the server log at startup and whenever they are saved, as one line: source order per field, gaps, caps, bursts, modes and the rest. Client names and keys are left out, shown only as set or not set. A General tab option turns it off
- The log has one line per show and per season after each refresh with every id it ends up with, AniDB first, such as "Sword Art Online (/media/anime/Sword Art Online) has AniDB 8692, MyAnimeList 11757, AniList 11757, TVDB 259640, TMDB 45782". A season's line has its own AniDB entry and the MyAnimeList and AniList ids it is looked up by

### Fixed
- A show could take a sequel's title, "Sword Art Online" becoming "Sword Art Online II", when the MyAnimeList or AniList title search picked the sequel and its id was then kept on the show. A show's AniList and MyAnimeList ids now come from the AniBridge mappings of its AniDB entry, the title search runs only when the mappings link none, and MyAnimeList's search prefers the result with the title exactly over its first result
- A wrong AniList or MyAnimeList id already on a show is replaced by the mapped one at its next refresh. The servers otherwise keep an id an item already has
- A review came back after Accept with another source proposed (AniDB accepted, then MyAnimeList proposed), because a decided field was compared with the first source in its order rather than with the source decided about. Accept, Keep and keeping a stand-in now remember that source, and the field is only reviewed again when that source's value changes. Decisions made before this update are read from their review, so they stop coming back too; a review already reopened this way needs deciding once more

## [2.14.1] — 2026-10-19

### Fixed
- Review tab: the reviews are one table (item, field, now, proposed, actions), so the columns line up instead of each card's values sitting at a different width
- Unmatched tab: the items to map are one table too (item and path, tries, guess / search / id, actions)

## [2.14.0] — 2026-10-18

### Added
- Blocks tab: click a column header to sort (newest first by default), filter by source, kind, reason or text, and lift every shown block at once. Pinned blocks are left alone, and the lifted items are not refreshed straight away, so lifting hundreds doesn't set off hundreds of requests

### Changed
- The "Most genres per show" setting says that 0 means no limit
- In the overview order, a season's AniList and MyAnimeList entries are taken from the AniBridge mappings of its AniDB entry. Their title search only runs when the mappings link none

### Fixed
- A show is matched to the AniDB entry that has its name exactly (the item's name, the folder name, or the folder name without notes like "(Spring)") before any fuzzy search. "The Beginning After the End (Spring)" was matched to its second season, and a name cut short to "The Beginning" was matched to a Tiger & Bunny film, which also put the show into that franchise's collection
- Specials seasons no longer ask AniList or MyAnimeList for an overview or poster: those describe the whole show, not the specials
- Stand-in values and reviews from before the source order changed are settled once their source no longer comes first, instead of spending AniDB requests and creating reviews against the current order

## [2.13.0] — 2026-10-18

### Added
- Franchise collections take the poster and backdrop of their earliest entry, replacing the collage Emby draws for a new collection; art set by hand later is kept

## [2.12.0] — 2026-10-18

### Added
- Option to make alternative titles searchable: short names such as "DanMachi", the English title and synonyms go into the original title, which Emby and Jellyfin search, while the shown title stays as it is
- Alternative titles come from the local titles dump, then from cached AniList and MyAnimeList answers, so shows without an AniDB entry get them too
- Daily task "Apply alternative titles to original titles" that writes them into existing shows, or takes them out when the option is off, without refreshing or sending any request
- AniList and MyAnimeList synonyms are kept with their cached answers
- Series get a Continuing or Ended status from their air dates
- Option and daily task to group franchises into collections: sequels, prequels, side stories and summaries in the library, from cached AniDB answers; collections made by hand are left alone

### Fixed
- A "Show 2" folder that Emby names "Show" is identified as the sequel, not the first show

## [2.11.0] — 2026-10-18

### Added
- Season details can come from each season's own entry in the Overview and Poster source order, so MyAnimeList or AniList give every season its own synopsis
- Season names setting: from the source the details came from, or always plain "Season 1", "Season 2", "Specials"

## [2.10.0] — 2026-10-18

### Changed
- AniDB's request gap is set only on the Sources tab; a larger gap set on the General tab moves there at startup
- Each scan or queue run sends AniDB only what is left of its current burst, hour and day, replacing the "Shows sent to AniDB per run" setting
- The source status keeps each source on one line: caps follow the counts, the burst shows on hover, and a rest shows in the State column

### Fixed
- Lowering the burst size below what the current burst already sent starts the rest at once
- The mapping lists show "read on first use" after a restart instead of 0 entries

## [2.9.0] — 2026-10-18

### Added
- AniDB requests go out in bursts followed by a rest (20, then 120 minutes, by default), set per source on the Sources tab next to the hourly and daily caps
- The Sources tab estimates how many AniDB requests a day the settings allow, and warns when that, or the day cap, is past the 256 a day AniDB is believed to ban for
- A ban that comes after 256 AniDB requests in 24 hours pauses AniDB for a full day at once
- Season details setting: from the AniDB entry, from TheTVDB / TheMovieDb, or plain "Season 1, Season 2" with nothing fetched

### Changed
- AniDB's default hourly cap is replaced by the burst-and-rest pacing, and its default daily cap is 250 instead of 150
- While AniDB is banned, resting or capped, the library scan and the queue hold back shows AniDB has never answered for, where AniDB comes first for titles, overview or dates, instead of filling them with stand-in values
- The status line shows AniDB's burst progress and when a rest ends

## [2.8.0] — 2026-10-17

### Changed
- AniDB is held to 20 requests an hour and 150 a day unless other caps are set on the Sources tab; leaving them empty no longer means no cap
- AniDB's request counts survive a server restart, so a restart no longer resets its caps
- The library scan and the queue wait while AniDB's cap is used up instead of filling shows with stand-in values
- The Sources status shows each source's caps next to its request counts

## [2.7.1] — 2026-10-17

### Fixed
- Downloading the titles dump no longer fails with "The downloaded dump holds only 0 titles"

## [2.7.0] — 2026-10-17

### Added
- Episode title language setting, so a show can keep its romaji title while episode titles from every source follow another language

### Changed
- Source order is set with draggable source chips, arrows and a Default button instead of comma-separated text
- Episodes follow the Episodes source order: sources placed before AniDB are asked first, and AniDB taken out of it is not asked
- MyAnimeList comes before AniList in the default source order, so AniList is found by its MyAnimeList id rather than by title

### Fixed
- An AniList or MyAnimeList title search that found nothing no longer blocks the show's lookup by id; such blocks from earlier versions are removed once at startup

## [2.6.0] — 2026-10-17

### Added
- Keep, Retry now and Keep all for stand-in values, and a column showing what holds each one back
- AniDB blocks on a single anime show the anime's title on the Blocks tab

### Fixed
- A show with a stand-in value held for review no longer fails every refresh, which kept the stand-in and the rest of its AniMeta+ data from ever updating
- Saving a review, ignore or unmap decision no longer fails with an error after it was stored
- Stand-in values the preferred source has nothing for are no longer refreshed on every queue run; they are retried at most every 6 hours, and not at all while that source blocks the item

## [2.5.0] — 2026-10-17

### Added
- Status shows the running AniMeta+ version and whether the server needs a restart to load an installed update
- Refresh and "Select this page" buttons on the Image overrides tab

## [2.4.0] — 2026-10-17

### Added
- Image overrides tab to compare, revert or acknowledge posters the AniDB poster task replaced; reverting runs in the background
- Downloads from AniDB's image server show in Recent requests as "AniDB image"

### Fixed
- The poster replace task no longer stops on a season without its own folder when artwork is saved with the media
- One poster that cannot be saved no longer ends the poster replace task for the rest

## [2.3.0] — 2026-10-17

### Added
- Manual task "Fill missing posters from cached AniDB answers" that restores posters without asking the AniDB API
- Manual task "Replace posters with AniDB's from cached answers" that sets every anime poster to AniDB's without asking the AniDB API
- Setting to look up AniDB images from the cached answer, so image refreshes and Edit Images don't ask the AniDB API (on by default)

### Changed
- Shows sent to AniDB per scan or queue run default to 20 instead of 25 (saved settings keep their value)
- Shows mapped by hand count against the per-run AniDB limit
- A 401 or 403 from AniList, Jikan, TVDB or TMDB blocks that source for hours instead of until lifted by hand; such old blocks are removed at startup

### Fixed
- Turning AniDB off on the Sources tab now stops all AniDB requests
- The cached AniDB answer is used when AniDB is blocked, capped, unreachable or refuses the anime, instead of no AniDB data
- A cancelled refresh or a non-XML answer no longer corrupts the cached AniDB answer
- A cast name with unusual characters no longer marks the anime as refused by AniDB
- Short AniDB or other source outages no longer escalate into blocks of several hours
- A source's block is no longer lifted by an answer to a request sent before it
- Concurrent requests during an AniDB ban no longer double the ban pause
- Titles with "&" or quotes now match the titles dump
- The titles index loads again after a failed or cancelled first load
- The titles dump is not downloaded twice when the task and the Refresh button run together
- Reimport titles now re-imports, also when the dump path points to an older file
- Items waiting for review are no longer refreshed on every queue run when there is nothing to review
- A failed refresh no longer counts as done in the queue
- Episodes in a gap between mapped ranges no longer get a neighbouring episode's metadata
- A missing season in the library no longer shifts later seasons onto the wrong AniDB entry
- "Opening 1" no longer matches "Opening 10" and later
- Mapping override files saved with a BOM, or with a misplaced list, are read in full
- An unreadable mapping file no longer fails every refresh
- Emby exports can be imported again, and exports keep Keep and Lock decisions
- Mapping an item to AniList or MyAnimeList on Emby no longer shows "Request failed"
- Saving a decision no longer fails after it was stored
- Images for unidentified movies use the movie's own block and lookup

## [2.2.0] — 2026-10-16

### Changed
- The first pause after an AniDB ban is 45 minutes instead of 30, still doubling up to 24 hours

## [2.1.1] — 2026-10-15

### Fixed
- A server restart no longer leaves shows blocked from AniDB or other sources; such blocks from earlier versions are removed at startup
- A show AniDB refused still gets images from AniList, MyAnimeList, TVDB and TMDB

## [2.1.0] — 2026-10-15

### Changed
- Status, Unmatched and General are split into sub-tabs, with the Status buttons at the top

### Fixed
- Mapping or setting aside an unmatched item no longer reloads the list and loses the other items' search results

## [2.0.0] — 2026-10-15

### Changed
- The Jellyfin build is for Jellyfin 10.11 instead of Jellyfin 12; Jellyfin 12 servers should stay on 1.6.0
- The plugin repository lists each release with the Jellyfin version it was built for

### Removed
- Similar items on Jellyfin, which needs Jellyfin 12

## [1.6.0] — 2026-10-14

### Added
- Unmatched tab searches the titles dump, AniList and MyAnimeList together, for one item or for all listed at once

### Changed
- Shows mapped by hand are no longer listed as unmatched; they appear under Mapped by hand

### Fixed
- The Status page could fail to load while counting unmatched items

## [1.5.0] — 2026-10-14

### Added
- Unmatched tab searches AniList and MyAnimeList, showing which results AniDB lists
- Shows can be mapped to an AniList or MyAnimeList entry and are filled from those when AniDB has no entry

### Fixed
- Unmatched entries for shows that already have an AniDB id are cleared by the next scan run
- AniDB requests show in the Status counts and the request log
- AniDB's gap and caps on the Sources tab are applied; the larger of the two AniDB gaps is used

## [1.4.0] — 2026-10-14

### Added
- Setting for how many shows one scan or queue run sends to AniDB, 25 by default

### Changed
- The scan task identifies the whole library each run; only shows needing a new AniDB answer count toward the per-run limit
- Catch-up after an AniDB ban follows the same per-run limit
- How long scans reuse a fetched answer can be set down to 3 days (7 by default)
- Fetched answers are kept in the plugin's data folder instead of the server's cache folder, so cache cleanup no longer deletes them; existing ones are moved on first start

### Fixed
- On Jellyfin the scan task took every show for unidentified and kept refreshing already matched shows

## [1.3.0] — 2026-10-14

### Added
- General tab shows how many AniDB, AniList and MyAnimeList answers are cached and until when, with a Reset button per source

### Fixed
- A refresh started by hand asks AniList and MyAnimeList again, and AniDB once its answer is a day old, instead of reusing week-old answers

## [1.2.1] — 2026-10-14

### Fixed
- Shows AniDB never answered for are identified and filled from local data and the other sources while AniDB is banned
- Episodes AniDB never answered for are filled from TVDB or TMDB while AniDB is banned

## [1.2.0] — 2026-10-14

### Added
- Jellyfin plugin repository, so AniMeta+ installs and updates from Jellyfin's plugin catalog
- Plugin banner in Emby's and Jellyfin's plugin lists

## [1.1.0] — 2026-10-14

### Added
- Identify by AniDB, MyAnimeList or AniList id, each offered while that source is set up and its key accepted; Emby shows the fields in its Identify dialog
- MyAnimeList and AniList links and id fields on shows and movies

### Changed
- License corrected to GPL-2.0 to match the upstream Jellyfin AniDB plugin
- Identify searches the local titles dump only and shows a "Local only" poster; the refresh after a pick fetches the real data
- AniDB titles dump is downloaded at most every 3 days, counted from the last attempt, including "Download now"
- Per-source request gaps can no longer be set below their defaults
- Images in the server's image picker are labelled by source, such as "AniMeta+ (AniList)"
- A throttled client check says how long until the next one is allowed

### Fixed
- AniDB titles failed to load for title matching
- A client check that found no key no longer holds up the next check
- Episodes named without a season on Jellyfin go into season 1 instead of "Season Unknown"
- Settings page fields, dropdowns, the show/hide button and lone buttons line up on Emby and Jellyfin

## [1.0.0] — 2026-10-14

### Added
- Emby 4.10 support alongside Jellyfin, built from one shared codebase
- AniList and MyAnimeList as metadata sources, plus the server's installed TVDB and TMDB providers as fallbacks
- Per-kind source order for titles, overview, details, genres, rating, cast, episodes and each image type
- Genres, rating and cast combined across sources
- Local AniDB titles dump as the primary title source, refreshed only by a scheduled task and never more than once a day
- AniDB client name and version settings, with AniDB turned off until a client name is set
- Client and key test endpoint for AniDB, AniList and MyAnimeList
- Remembered blocks for every failed request, per source or per item, with lift and pin
- Pause, switch, and switch-with-review modes for a blocked source
- Review list for replacing values a stand-in source supplied
- Unmatched list with title search over the local dump and mapping by hand
- Library scan that identifies from local data first and refreshes a batch at a time, newest first
- Export and import of mappings, reviews and pinned blocks
- Recent request log
- Settings page on Emby and Jellyfin with status, sources, clients, titles dump, unmatched, review, blocks and backup tabs
- Movies and seasons filled from the other sources where AniDB has nothing
- MyAnimeList looked up by title when no id is known
- Library scan, queue and titles dump scheduled tasks
- Plugin ships as a single DLL per server

### Changed
- Renamed to AniMeta+ with a new plugin id; existing AniDB ids on items are kept
- Settings and any active AniDB ban are taken over from the earlier AniDB plugin on first start
- Adult tags are included by default
- Mapped TVDB and TMDB ids are written onto shows by default

### Fixed
- AniDB server errors and timeouts no longer get retried immediately by every episode
- AniDB titles dump title types are read correctly
- Folder names with notes such as "(Fall)" or "[BD]" are identified
- A source that does not answer no longer holds up a refresh for more than 20 seconds
