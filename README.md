![Patrician III Enhanced 2027](docs/banner.png)

# Patrician III Enhanced 2027

> **German CD version *Patrizier II Gold*?** The same mod in German:
> [patrizier2-gold-enhanced-2027](https://github.com/hutzi/patrizier2-gold-enhanced-2027)

Mods & fixes for **Patrician III** (Steam): modern screen sizes, a real window mode, research at the school, a
fifth ship type, the Stecknitz canal, town works with a great shipyard and a university, growing pirate fleets,
better trade routes and many fixes. **Every change can be switched off** in `p3mod\p3mod.ini`.

Version **2026.12.42**

- For Patrician III from Steam (app 33570, English, v1.1).
- Works in memory only: the game's exe, archives and saves are never changed; no game file is overwritten.

<p align="center">
  <img src="docs/screens/1_carrack.jpg" width="49%" alt="The carrack in the shipyard book">
  <img src="docs/screens/2_research.jpg" width="49%" alt="The research window">
  <img src="docs/screens/3_new_town.jpg" width="49%" alt="Choosing the wares of a new town">
  <img src="docs/screens/4_widescreen.jpg" width="49%" alt="The town view at 3840 pixels wide">
  <img src="docs/screens/5_seamap.jpg" width="49%" alt="The sea map filling a wide screen">
  <img src="docs/screens/6_housing.jpg" width="49%" alt="Overview: the houses of your office towns and how satisfied they are">
  <img src="docs/screens/7_businesses.jpg" width="49%" alt="Overview: your businesses, red where a ware is missing">
  <img src="docs/screens/8_hanse.jpg" width="49%" alt="Overview: the wares of the Hanse, what runs out first">
  <img src="docs/screens/9_canal.jpg" width="49%" alt="The Stecknitz canal on the sea map: two locks and the lock keepers' houses">
  <img src="docs/screens/10_trading.jpg" width="49%" alt="The trading window: large stocks as 677k instead of cut-off numbers">
  <img src="docs/screens/11_building_sites.jpg" width="49%" alt="BuildingSites: the town's houses and what is being built, in the side panel">
  <img src="docs/screens/12_town_works.jpg" width="49%" alt="Town works: winter harbour, waterworks, great shipyard and university">
  <img src="docs/screens/13_university.jpg" width="49%" alt="The university's study commissions in the research window">
</p>

## Install

1. Download the zip of the [latest release](https://github.com/hutzi/patrician3-enhanced-2027/releases/latest)
   and unpack it.
2. In Steam: right click **Patrician III** > **Manage** > **Browse local files**.
3. Copy everything **inside** the folder `Patrician III` of the zip into the game folder (with sub-folders) - not
   the folder itself: `version.dll` and `ddraw.dll` must end up in the same folder as `Patrician3.exe`.
4. Start the game from Steam.

"Please run P2Setup.exe" at the start: add `/norescheck` to the launch options in Steam.

After the first start `p3mod\p3mod.log` lists every active part; "NOT" means that part was left out and the game
behaves as the original there. In the game, five small picture buttons below the side panel's buttons show it runs.

No log at all (or `%LOCALAPPDATA%\p3mod\p3mod.log`, see below):
- `Patrician3.exe` must not run in a compatibility mode: right click it > Properties > Compatibility, untick
  everything there (also under "Change settings for all users"). With a compatibility mode Windows gives the game
  its own `version.dll` instead of the mod's.
- `version.dll` and `ddraw.dll` must be in the same folder as `Patrician3.exe`, not in a sub-folder such as
  `Patrician III\Patrician III\`.
- The mod needs the original `Patrician3.exe` of Steam. An exe changed or added by another mod (for example for
  the resolution) does not work - the picture may change (that is DDrawCompat), but the mod stays out. Delete the
  exe and let Steam repair the game: Properties > Installed Files > Verify integrity of game files. The log then
  says "is not a game exe the mod knows" for any other exe.
- A virus scanner may have taken `version.dll` away.

The download for the German Patrizier II Gold has the same mod; its settings files only have German comments. The
log says which game it found and which download the settings come from.

| File | What it is |
|---|---|
| `version.dll` | the mod |
| `ddraw.dll` | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 by narzoul, unchanged (0BSD) - runs the game on current Windows and loads the mod |
| `DDrawCompat.ini` | settings of DDrawCompat |
| `p3mod\p3mod.ini` | all settings of the mod |
| `p3mod\karacke\...`, `images\...`, `iso\lcr\...`, `Videos\Karacke.sks` | pictures and video of the carrack |
| `images\module_stadtkarte\_X_...`, `iso\let\_X_...` | pictures of the great shipyard and the university |

If the game folder is not writable, the mod writes its files to `%LOCALAPPDATA%\p3mod\`.

## Settings

`p3mod\p3mod.ini`, section `[mods]`: one line per part, `1` = on, `0` = off; `All=0` switches the whole mod off.
Takes effect at the next start. The sections below hold the details; each key is explained in the file.

### Screen

- `[display] Width` / `Height` (default `auto` = the monitor's size) replace the game's two large screen modes;
  pick either of them in the options. Largest width **4636** (the town map's limit).
- 4K monitor with tiny text: set a smaller size (e.g. 1920x1080), it is scaled up.
- Above 2684 x 1842 the sea map is zoomed to fill the view (`SeaMapZoom`).
- The graphics engine no longer waits for the monitor's refresh before each frame (`VBlankWait=0`): smoother
  crowded scenes such as a siege.
- The graphics engine may keep up to 256 MB of unpacked pictures (`TextureCache`, the game allows 16 MB): no
  more stutter from unpacking the same pictures again and again (Steam, 2560x1080: 47 instead of 29 frames a second).
- Full screen: the size must be in `DDrawCompat.ini` under `SupportedResolutions`
  ([options](https://github.com/narzoul/DDrawCompat/wiki/Configuration)).
- Replaces the old resolution tools; their leftover files are adapted. Do not use an exe changed by such a tool.

### Window mode

- `[display] Window=1` (default) - a real window (Alt+Tab without black screen); `0` = the game's own full screen.
- `WindowFrame` - `0` (default) borderless on the whole monitor, looks like full screen; `1` with title bar.
- `WindowScale` - `0` whole factor (sharpest), `fit` largest factor that fits, or a number such as `1.5`.
- `WindowMouseLock` - keeps the mouse in the active window. `WindowX` / `WindowY` - position, `-1` = centred.

Example for 5120x2160: `Width=2560`, `Height=1080`, `Window=1`, `WindowFrame=0`, `WindowScale=0`.

## What the mod changes

Every part is shipped switched on; set its line in `[mods]` to `0` to switch it off.

Building
- **NoAutoStreets** - no automatic streets when placing buildings.
- **NoReservedPlots** - a new business no longer reserves the plot beside it.
- **NoOverflow** - very large groups of one business no longer lose their production.

Ships and sea
- **Pirates** - pirates no longer attack stronger targets. `[pirates] MaxTargetStrength`.
- **Karacke** - the carrack, a fifth ship type after the hulk (800-1000 cargo, own art). `[karacke]`.
- **AutoNames** - new ships are named without the naming window.
- **PirateBands** - number of pirate bands, `[pirates] Bands` (0-5).
- **PirateGrowth** - a pirate fleet that loses no ship for 30 days gets one more, up to 8 (the game: 3 at most).
  `[pirates] GrowDays`, `GrowMax`.
- **PirateRaids** - pirate fleets of 4 ships or more attack towns, any town, near ones more often (the game: only
  the first 16). Your office warns you by letter when a fleet sets course for its town. `[pirates] RaidShips`.
- **PirateLord** - a fleet at full size gets a leader with a name; the Hanse pays a bounty for each of his ships
  you beat, and the towns he attacked thank you. Needs PirateGrowth. `[pirates] Bounty`.
- **PiratePlunder** - pirates that break into a town take all wares of its market and the town treasury; the
  offices are spared. `[pirates] PlunderPct`.
- **Captains** - every tavern has a captain for you.
- **SeaMap** - all foreign ships in sight are shown; right click attacks.
- **HarbourShips** - town banners count up to 99 ships (was 9).
- **Weapons** - weaponsmiths work 3 times as fast: ship weapons, cutlasses and the hand weapons for the town guard
  (swords, bows, crossbows, carbines). `[weapons] Speed`.
- **WeaponPlaces** - other weapon places per ship type and level, `[battle]`. A convoy's leader then needs gun
  power 40 instead of 67 (`ConvoyPower`).
- **WeaponDamage** - weapons do 150 % damage. `[battle] DamagePercent`.

Trade routes
- **RepairEveryStop** - route ships below 90 % are repaired at every stop with a shipyard; a route with stops
  marked "repair" is repaired only there.
- **RepairDetour** - damaged ships call at a stop just for repair.
- **IceKeepRoutes** - ice no longer cancels trade routes.
- **FillShip / FillOffice** - "load N" = until N on board; "unload N" = until the office holds N (the game:
  N more on every visit).
- **RouteManager** - for ships named `+...` a daily supply plan in `p3mod\report.txt`; with `[routes] Apply=1`
  their load and fixed unload amounts are rewritten every day. Ship names take letters, digits, space, `-` and `+` only.
- **TripTime** - the route page shows the round trip time ("Route: 6.5 days").
- **FirePower** - above five red balls the ship panel shows gold balls (one gold = five red, five gold about
  11,000) and writes the convoy's gun power under them; the convoy list shows each of your ships' gun power next to
  its flag (0 = unarmed).

Towns, family and Hanse
- **FeedThePoor** - a generous feeding of the poor works for 30 days. `[church]`.
- **BuyFreeHint** - the siege's buy-freedom page rates your offer.
- **SpouseSteward** - the spouse runs the home office, no administrator wage.
- **SpouseFeeding** - the spouse repeats your feeding of the poor every 30 days.
- **DowryCarrack** - the dowry is always a carrack.
- **SpouseStanding** - married: more standing and weight in the mayor election.
- **SiegeWarning** - a letter before the sovereign besieges a town with your office.
- **CreditHint** - the goods credit letter names the expected repayment.
- **TownLimit** - towns can be founded up to 40 (was 26).
- **TownWareFix** - a new town gets the right businesses.
- **TownPicker** - choose a new town's wares and imports. `[towns]`.
- **NoRivalTowns** - other merchants no longer found towns.
- **AldermanEnvoy** - as Alderman of the Hanse you deal with the sovereign's envoy at every town gate (the game: only
  in your home town or as the town's mayor); the siege warning says where you can deal with him. Where you are not
  the mayor, "Presents" shows the sovereign's mood and you give out of your own pocket (the mayor gives out of the
  town's coffers).
- **TownUpgrade** - the Alderman's mission "bring a town back to prosperity" picks a Hanseatic trading station,
  else a trading office. Once you succeed, the Hanse raises it one step (station to office, office to Hanseatic town)
  and puts up what it lacks of shipyard, guild hall and bath house.
- **Canal** - the Stecknitz canal between Luebeck and the Elbe as a great work of the Hanse, see
  [Stecknitz canal](#stecknitz-canal). While it is open, Luebeck's name, banner and ware picture on the sea map
  stand to the lower right of the town, clear of the ships in the canal (`MoveLabels`). Pirates are not let
  through: their ships sail round (`NoPirates`). `[canal]`.
- **BuyRivals** - a competitor's business or house gets the gavel above its window: the competitor names a
  price and you buy or cancel. Price: `[rivalbuy] Percent` of its building costs (300). You need an office in that town.
- **AdminCopy** - two small round buttons at the end of each ware row of the office administrator: the barrel
  gives that row's amount, the coin its price to every other administrator of yours who trades the ware the same way
  (selling, buying, or for the amount also not trading it). Direction and the other value stay as they are.
- **NoAccusations** - no charges out of nowhere.
- **SameDayAuctions** - your auctions take place the same day. `[auctions] StartHours`.
- **AutoBid** - a box in the auction hall bids for you.
- **Workers** - businesses hire up to twice as fast. `[workers] HireFactor`.
- **TownWorks** - great works you pay for in a town with your office: winter harbour, waterworks, great shipyard
  and the university, see [Town works](#town-works). `[works]`.
- **YearlyFair** - once a year one town of the Hanse holds the great fair, another one every year: for 14 days it
  uses twice as much of every ware (its citizens with their guests; the businesses use what they always do). A
  letter comes 30 days before. While the fair runs, the market hall's "Weekly consumption" counts the guests in the
  citizens' column and says so in its title. The sea map marks the fair's town (blue, a tent): pale from the letter
  on, full while it runs; the pointer over it tells when it opens or how many days are left (`MapMark`). `[fair]`.
- **TownEvents** - a few towns at a time (1 to 5) live through a production crisis (their businesses yield 40-60 %)
  or a production boom (140-160 %) for 1 to 12 months - the town's businesses, yours and your rivals'. Your factor
  writes when it hits a town with your office; the tavern's informer tells of the others. On the sea map such a
  town carries a round mark right at its ring (red with an arrow down: crisis; green with an arrow up: boom), and the
  panel of a business there reads "Production crisis (43%)" instead of "Production is running (43%)". The town is
  drawn evenly from the free towns, and after its event a town has a year of rest (`RestDays`). A well supplied, happy
  town mostly gets booms (20 % crises), an annoyed one mostly crises (80 %) (`Mood`). After the mod
  [Real Events](https://github.com/Xapurri/P3---RealEvents) by Xapurri. Needs `Research=1` and `NoOverflow=1`.
  `[events]`.
- **Language** - the game in another language: Danish, Estonian, Finnish, German, Italian, Latvian, Lithuanian,
  Norwegian, Russian or Swedish. The main menu shows a flag at the top left; the arrows page through the languages
  and the check button under the flag applies the shown one and starts the game anew. Texts, missions, tutorial,
  fonts and tool tips change; with German and Italian the mod's own windows and letters change too, with the other languages they
  stay English. The language packs (`p3mod\lang\*.cpr`) and the method come from
  [patrician-mods](https://github.com/bmx666/patrician-mods) by Maksim Paimushkin. The Italian pack (`it.cpr`,
  `it.mod.tsv`, main menu included) is made for this mod: a machine translation, not yet checked by a native
  speaker. `[language]`.
- **RivalProgress** - the other merchants learn too: a level of the sea and battle researches every two years, more
  ships (your fleet no longer stands in their way), more of them armed and crewed, carracks later on, and a little
  gold for one who stays short of cash. `[rivals]`.
- **SchoolUpkeep** - every school you donated costs 2,000 gold a week, settled with the wages. `[school] Upkeep`.
- **PrinceBricks** - the sovereign's envoy at the town gate always buys bricks too, at the usual price of his
  purchases (about 80 to 100 a load), on top of the wares the game picks for him every month.

Letters and numbers
- **Messages** - boxes to stop letter kinds and event pictures; `p3mod\letters.log`. `[messages] Hide`.
- **JoinRichtfest** - one letter for all buildings completed in a day.
- **JoinLaunches** - one letter for all ships launched in a day.
- **WeekSummary** - the weekly cost letter ends with costs, income and balance.
- **ThousandsSep** - thousands separators in the balance and the weekly cost letter.
- **Overview** - five buttons below the side panel's buttons: what each of your offices stores (room, how full,
  biggest wares), the houses of each office town (half-timbered, gabled, merchant's: how many, how full, being
  built, how satisfied each class is) and your businesses (workers, a ware they lack, events such as a siege or
  plague), the wares of the whole Hanse (made, used, balance, how long the markets last), and your managed routes
  (how full the day's plan makes each convoy, its cargo now, round trip, what is wrong). Filters and a search.
- **BuildingSites** - in the town view a parchment fills the empty carved wood below the side panel's
  information box: the town's half-timbered, gabled and merchant's houses (how many, how full - orange from 90 %, red
  from 97 % - and "+N" being built) and every kind of building under construction, your own ones marked.

Controls and start
- **Display** - screen size and window mode, see above.
- **WASD** - W, A, S, D move the view like the arrow keys.
- **NoIntro** - no start-up videos.
- **AutoSaves** - the last three autosaves are kept. `[autosave] Slots`.

Bugs of the original game
- **FixArtillery** - every weapon place can be hit, and on the right side.
- **FixSiegeBeggars** - a beaten-off siege no longer raises beggar satisfaction for good.
- **FixRouteFiles** - unpacked route files load again.
- **FixBuildTime** - the remaining building time in a town is right even when only part of a building crew is left for a site.
- **FixWallTowers** - while a town builds its new wall, the old wall's gate towers no longer count against the six towers, so all
  of the new wall's towers can be built at once. Until the new wall is done only the old wall's towers fire.
- **FixPatrolLetter** - no more crash of the letters list after the patrol mission.
- **FixBathHouse** - bath house bribes work as meant.
- **FixMarketHall** - the market hall shows a week's production, not a day's.
- **FixMoneyOverflow** - no negative values above 2,147,483,647 gold; cash up to `[money] MaxCash`.
- **FixFishCost** - a whaling fisherman's costs are shared between fish and whale oil by their worth (game: 60 / 40).

Always on (no switch):
- Numbers that did not fit are shortened: the ship panel shows cargo of 10,000 or more in thousands (10,000 as "10k")
  and a convoy's name without "Convoy" in front; the trading window shows stocks of 100,000 or more in thousands
  (100,000 as "100k"); in the business window, with 1,000 workplaces or more, the workers read "1000 (max.)" when all
  places are taken and "900/1000" otherwise, amounts from 1,000 lose the decimal ("1000") and from 10,000 are shown in
  thousands (10,000 as "10.0k"); the dwelling window's numbers no longer run into their labels.
- The expedition chart no longer keeps the old marker and the pointer's trail after a click.
- An event picture switched off with the Messages box no longer leaves the screen blurred; in window mode the whole
  screen is drawn anew after a video.

## Research

Click a school you donated: 30 researches in four groups (31 with the canal), one at a time, more schools = faster. Esc or X closes
the window. With `[mods] Research=1` carracks, towns beyond 26, faster weaponsmiths and imports must be
researched first. Every research's levels, percent per level, gold and days can be set in `[research]`; the
window's texts and descriptions show the figures set there.

| Group | Researches |
|---|---|
| Seafaring | Gun founding, Gun drill, Sailing, Manoeuvres, Reinforced hull, Ballistics, Boarding, Lookout |
| Shipbuilding | Shipwrighting, Carpenters, Stowage, Seamanship, Carrack building, Sea insurance, Hiring office |
| Economy | Agriculture, Raw materials, Crafts, Bookkeeping, Architecture, Warehousing, Merchant training, Masons' lodge |
| Hanse | Weaponsmiths, Town planning, Hanse Day, Migration, Fortification, Medicine, Fire watch, Hydraulic engineering (with `Canal=1`) |

What the researches give at most: guns +25 % damage and 25 % shorter reloading, sailing +15 % speed, carpenters 30 %
less yard time, stowage +25 % cargo space, bookkeeping 5 % lower wages in your businesses, hiring office 5 % lower
pay on your ships, the three output researches +5 % each, masons' lodge +50 % building crews, migration +25 %
newcomers, fortification +50 % tower damage, medicine half the plague time, fire watch 25 % fewer buildings burnt,
sea insurance half a lost ship's value. The output researches need `NoOverflow=1`.

The state of a save is in `p3mod\research\` - take it along when you move saves.

## Town works

`[mods] TownWorks=1`, needs `Research=1`. Great works you pay for in a town with an office of yours: the gold first,
then working days, each taking building materials from your office there. A day without the materials is no working
day. They are ordered in the town hall - its room has the button "Town works" at the bottom left.

<p align="center">
  <img src="docs/screens/14_buildings.jpg" width="49%" alt="The university and the great shipyard as they stand in a town">
</p>

| Work | Gold | Days | A working day takes | What it gives |
|---|---|---|---|---|
| Winter harbour | 150,000 | 30 | 2 loads of timber, 2 barrels of iron goods, 2 barrels of pitch | the harbour never freezes again (only offered where it can freeze) |
| Waterworks | 250,000 | 60 | 3 loads of bricks, 2 loads of timber, 2 barrels of iron goods | a plague lasts half as long, a fire takes half as many buildings |
| Great shipyard | 500,000 | 60 | 4 loads of timber, 2 barrels of iron goods, 2 barrels of pitch | two of your ships are built at a time, repairs of your ships take 50 % less time |
| University | 1,000,000 | 90 | 3 loads of bricks, 2 loads of timber, 1 barrel of iron goods | research 50 % faster, and what is listed below |

Great shipyard and university need a town of 15,000 inhabitants. Both are also in the town's build menu among the
municipal buildings: the great shipyard is ordered there with a click and built on the yard, which goes on working;
for the university you pick the site there, 5 x 5 fields of free building land. Both have pictures of their own
and are built with a scaffold. The yard's window names both ships under construction and the day each is finished.

The university stands once in the game. Its upkeep is that of 3 schools (with `SchoolUpkeep`), and it gives:
- **Student town** - its town is more content (5 points, all classes) and gets 60 % more newcomers.
- **Teachers' seminary** - your own schools in every town bring 45 % more newcomers instead of the game's 30 %.
- **Study commissions** - a click on the university opens the tab "University" of the research window. For 500,000
  gold the scholars work a year for you; only one commission runs at a time, and if you wish it is given again every
  year. A running commission can be ended to give another one - its gold is lost then.

| Commission | For a year |
|---|---|
| Three-field farming | farms +10 % output |
| Mining lore | raw material businesses +10 % output |
| Guild statutes | crafts +10 % output |
| Plague doctors | no plague in your office towns |
| Recruiters abroad | 50 % more newcomers in your office towns |
| Geometry | building crews 50 % stronger in all towns |
| Astronomy | your ships sail 10 % faster |

## Stecknitz canal

`[mods] Canal=1`. The canal that Luebeck and Hamburg dug from 1390 to 1398, as a great work of the
Hanse: ships go from the Baltic to the North Sea without the long way round Jutland.

<p align="center">
  <img src="docs/screens/canal_research.jpg" width="49%" alt="The research Hydraulic engineering in the Hanse tab">
  <img src="docs/screens/canal_locks.jpg" width="49%" alt="The lock keeper's window: your ships through the canal or round Jutland">
  <img src="docs/screens/canal_work.jpg" width="98%" alt="The Hanse's contract and the building site: working days and materials">
</p>

1. **Research** - "Hydraulic engineering" in the Hanse tab, 5 levels. With `Canal=0` it is not shown.
2. **Contract** - with level 1 the Hanse offers you the building (a letter). The course is staked out on the sea map;
   a click on a building site opens the contract. Taking it costs 2,500,000 gold once (`[canal] StartCost`).
3. **Building** - 180 working days. Each working day the site takes 15 loads of bricks, 10 loads of timber, 5 barrels
   of iron goods and 5 barrels of pitch from your trading office in Luebeck (2,700 / 1,800 / 900 / 900 in all). If a
   ware is missing, the work rests that day and a letter tells you. The Hanse pays the wages. The canal grows on the
   sea map from the Elbe towards Luebeck; its window shows the days, what was delivered of each ware and what the
   office holds.
4. **Open** - every ship, those of other merchants too, takes the canal when it is the shorter way: Luebeck - Hamburg
   becomes about 13 times shorter. In the canal ships sail at 25 % of their speed (`[canal] SpeedPercent`); each
   further research level adds a quarter of that, up to 50 % at level 5.
5. **Lock keepers** - a click on one of the two lock keepers' houses chooses for your ships: "Through the canal" or
   "Round Jutland". It counts for every new course; ships at sea keep their way.

## Remove

Delete `version.dll`, `ddraw.dll`, `DDrawCompat.ini`, the `p3mod` folder, the "karacke" files under
`images`, `iso\lcr` and `Videos`, `images\frames_listen\p3mod_kugel_gold.tga`, and the `_X_` files with "Lastadie" or "Universitaet" in their name under
`images\module_stadtkarte` (also in its `FogMaps`) and `iso\let`. Saves stay loadable.

## Changes

**2026.12.42**
- The yearly fair's town gets a blue mark with a tent on the sea map (pale while announced, full while it runs), with
  a box telling when it opens or how many days are left (`[fair] MapMark`).
- Town events draw their town evenly from the free towns, and a town has a year of rest after its event
  (`[events] RestDays`); before, a town behind a row of towns with events came up far more often.
- Crisis or boom follows the town's satisfaction: 20 % crises in a very happy town, 60 % in a very satisfied one,
  80 % in an annoyed one (`[events] Mood`).
- The research Weaponsmiths (or `[weapons] Speed`) speeds up hand weapons (swords, bows, crossbows, carbines) too.

**2026.12.41**
- Fix: right after loading a save the canal was shut for a moment, and ships given a way then went round it; it is
  now open from the start of the load when the save has it built.
- Fix: the managed routes' measured round trips are kept with each save, so after loading the same save they no
  longer read "round trip not measured" until every route has sailed a full round.
- Fix: with the research Seamanship, a ship with the lowered smallest crew could not set sail from the sea map
  ("crew too small"); a new ship's first crew uses the lowered value too.
- Fix: pirates waiting off Luebeck or Hamburg counted as already in the canal and sailed through it.

**2026.12.40**
- Fix: since 2026.12.39 the sea map could leave trails of ships and marks, show blurred blocks, or load a wrong strip
  after scrolling; the town event marks and their box now have the map drawn anew only where they changed, as the
  game does for its own boxes.
- Fix (FixWallTowers): while a new town wall was being built, the old wall's gate towers counted against the six
  towers, so the rest could only be built after the old wall was gone.

**2026.12.39**
- New: the pointer over a town event's mark on the sea map shows a small box: the town, crisis or boom, about how much
  the businesses yield and for how many more days (`MapTip` in `[events]`).
- Fix: a town event's mark was sometimes missing after scrolling the sea map until the pointer passed over it; marks
  at the edge of the map are now drawn in part.
- Fix: research starts only with a finished school; a school still being built neither researches nor costs upkeep.
  A click on your school still being built shows its remaining construction time.
- Fix: in a new game (or a save without a single trade route) the Overview's offices, businesses and storage stayed
  empty and its route list kept a managed route of the save played before.

**2026.12.38**
- New: every research can be set in `p3mod.ini` (`[research]`): its levels (up to 10), the percent per level, the
  gold and the days of every level, plus the barrels of Warehousing, the towns of Hanse Day and the weaponsmiths'
  speed. The shipped values are the ones the mod had; the window shows the figures set.
- Fix (FixBuildTime): two buildings started together could show very different remaining times (e.g. 24 and 9
  days) - the original game counted a site's time with only the crew members left over. The days shown now follow
  the building crews' real daily work.
- Fix: in a great shipyard building two ships, a carrack on the second slip was named "Holk" in the yard's panel.

**2026.12.37**
- Fix: with the canal open, ships setting out from Luebeck or Hamburg sailed the whole trip at about 1 knot (the
  canal's share of their speed): both harbours lie at the canal's ends, and the game works out a trip's speed in
  the harbour. Ships in a town or near its harbour are no longer slowed by the canal.

**2026.12.36**
- New: gun power you can read (FirePower). Above five red balls the ship panel shows gold balls, each worth five red
  ones, and the convoy's gun power as a number; the convoy list shows each of your ships' gun power (0 = unarmed).
- Fix: the shipyard named 0 days for the repair of ships in a convoy, and the faster repairs of the carpenters
  research and the great shipyard went to the wrong ships (convoys were read with a wrong record size).
- Fix: with German as the game's language the carrack's page in the shipyard book showed figures of the Schnigge;
  it now has its own page in the wider style of that language pack.

**2026.12.35**
- New: Italian. The game's texts, missions, tutorial, main menu pictures and the mod's own windows and letters
  (`p3mod\lang\it.cpr`, `it.mod.tsv`). A machine translation, not yet checked by a native speaker; tested in the
  game for texts that do not fit.
- Numbers in the mod's windows use 1.000 in German and Italian; the dowry letter names the carrack in the game's
  language; the setting not to deliver building letters also works with a translated heading.

**2026.12.34**
- New: the game in another language (Language) - Danish, Estonian, Finnish, German, Latvian, Lithuanian,
  Norwegian, Russian or Swedish, chosen with a flag on the main menu. With German the mod's own windows and letters
  are German too. The language packs ship in the download (`p3mod\lang`); packs and method from
  [patrician-mods](https://github.com/bmx666/patrician-mods) by Maksim Paimushkin (MIT).
- A start with a language that ends before the main menu makes the next start English again, so a language can
  never lock you out of the game.

**2026.12.33**
- New: while the yearly fair runs in a town (YearlyFair), the market hall's "Weekly consumption" counts the guests
  in the citizens' column and says so in its title - before, the window showed the usual figures although the
  market emptied twice as fast. The fair's letters now say whose use rises: the citizens' with their guests, not
  the businesses'.
- New: pirates are not let through the Stecknitz canal any more - their ships sail round (`NoPirates` in
  `[canal]`).

**2026.12.32**
- New: as Alderman of the Hanse (AldermanEnvoy) the "Presents" button at the gate of a town where you are not the
  mayor is no longer grey: the page shows the sovereign's mood, and you give out of your own pocket. The town's
  coffers stay untouched; as mayor everything is as in the game.
- New: while the Stecknitz canal is open, Luebeck's name, ship banner and ware picture on the sea map stand to the
  lower right of the town - the row of ships crawling through the canal hid them (`MoveLabels` in `[canal]`).

**2026.12.31**
- New: a town in a production crisis or boom (TownEvents) carries a round mark right at its ring on the sea map -
  red with an arrow down for a crisis, green with an arrow up for a boom (`MapMark` in `[events]`).
- New: the panel of a business in such a town says why it yields less or more: "Production crisis (43%)" or
  "Production boom (152%)" instead of "Production is running", with the event's figure from the first day
  (`PanelHint` in `[events]`).

**2026.12.30**
- New: TownEvents - 1 to 5 towns at a time live through a production crisis (their businesses yield 40-60 %) or a
  production boom (140-160 %) for 1 to 12 months. Your factor writes when it hits a town with your office, the
  tavern's informer tells of the others; `[events]` sets the figures. After the mod
  [Real Events](https://github.com/Xapurri/P3---RealEvents) by Xapurri - thank you!

**2026.12.29**
- Every part of the mod is now shipped switched on (28 switches were off before); each can still be switched off.
- New: TownWorks - winter harbour, waterworks, great shipyard and university as great works of a town, the last two
  with buildings of their own. The university brings faster research, a student town, the teachers' seminary and
  seven study commissions. See [Town works](#town-works).
- New: PirateGrowth, PirateRaids, PirateLord, PiratePlunder - unbeaten pirate fleets grow up to 8 ships, attack any
  town from 4 ships on, the biggest get a leader with a bounty on his ships, and pirates that break into a town empty
  its market and treasury.
- New: RivalProgress - the other merchants gain research levels, order and arm more ships and build carracks.
- New: YearlyFair - one town a year holds the great fair and uses twice as much for 14 days.
- New: SchoolUpkeep - 2,000 gold a week for every school you donated.
- New: PrinceBricks - the sovereign's envoy always buys bricks.
- New researches: Fortification (harbour towers, sieges), Medicine (plague), Fire watch, Sea insurance and Hiring
  office (5 % lower pay on your ships).
- Research rebalanced: Gun founding and Gun drill 5 levels (25 %), Sailing 1.5 % a level (15 %), Carpenters 6 % a
  level (30 %), Stowage 5 % a level (25 %), Bookkeeping 1 % a level (5 %), Migration 5 % a level (25 %), Masons' lodge
  10 % a level (50 %). Levels above a new maximum are cut when a save is loaded; a ship with more cargo than its new
  space keeps the old space until it is unloaded.
- The canal's building contract costs 2,500,000 gold once (`[canal] StartCost`).
- Fix: a veil trailed behind carrack convoys on the sea map.

**2026.12.28**
- New: the Stecknitz canal (`Canal`, off) - research Hydraulic engineering, the Hanse's contract, 180 working days
  with materials from your office in Luebeck, then a short way from the Baltic to the North Sea. See
  [Stecknitz canal](#stecknitz-canal).
- New: TownUpgrade (off) - the Alderman's mission raises a Hanseatic trading station or office one step, with the
  missing shipyard, guild hall and bath house.
- New: BuildingSites (off) - a parchment in the side panel's empty wood shows the town's houses (count, how full,
  being built) and what is under construction.
- Fix (original game): numbers cut off in the ship panel, trading window, business window and dwelling window, and
  "Convoy" in front of every convoy name - large numbers now read "11k", "677k", "37.6k".
- Fix (original game): the expedition chart kept old markers and the pointer's trail.
- Fix: an event picture switched off with the Messages box left the screen blurred; in window mode the screen is
  drawn anew after a video.

**2026.12.27**
- Fix: on the sea map only a small part of a carrack could be clicked. The game tests the pixel under the pointer
  with the frame size of its own ship pictures built in (52 x 56); the carrack's are 64 x 64, so it looked at the
  wrong pixels. Now the whole ship can be clicked, like every other.

**2026.12.26**
- Fix: research window - longer descriptions were cut off after three lines. The parchment is taller now; every
  text fits in both languages.
- Fix: Overview, route list - "Plan out" / "Plan back" added up the full orders, also of wares your loading office
  does not have. Bricks and timber count in lasts (200 bricks = 2,000 barrels) and each cushion was counted with
  the whole room left, so nearly every route showed 200-360 % and "add ships". A ware now counts only as far as the
  loading office can give it, the cushion only as far as it still lacks in the goal office. In brackets: what the
  plan would load if your offices had every ware ("820 (2832)  24 %") - that is when more ships pay off.
- Research: Bookkeeping -2 % wages per level (-10 % at level 5, was -15 %), Merchant training 1 % per level (5 % at
  level 5, was 10 %).
- New research "Masons' lodge" (Economy): +20 % building crews in every town per level, double at level 5 - more
  buildings go up at the same time. The extra builders are hired from the town's beggars, like workers.
- Fix: an extra on the Overview's route page and the administrator's reserve in the goal office were added up -
  with pitch +100 and a reserve of 100 the route kept 200 more than the town needs and brought far too much (what
  did not fit in stayed on board). Both are the same cushion now: the larger one counts, so the goal office holds
  what the town needs plus your reserve (pitch 100: town's need + 100).
- Route plan: first what the towns need, then your cushions (extra or administrator's reserve) in the room that is
  left in the convoy - the smallest first, the biggest (bricks +200, timber) take the rest. A big extra so comes
  over several trips and no longer crowds the other wares out. A ware takes room only as far as your office where
  it is loaded holds it, so what is missing there (early in a game: much) leaves its room to the cushions.
  report.txt says how much of a cushion a trip brings.
- Overview, route page: a button "all" next to each ware's extra passes it to every managed route, the same way
  (away from the hub or to it) - pitch +100 and bricks +200 once for all towns. A ware that goes the other way on a
  route, or has orders of your own there, is left alone.
- Fix: with less in the office than the administrator's reserve, the gap up to the reserve was not brought (28 pitch,
  reserve 100: only the town's 9 were loaded, now 81).
- Fix: an extra was overlooked about half the time - which of a route's two towns came first changed while the ship
  sailed. The order is fixed now, and a ware with orders takes its extra whatever side it was set on.
- Fix: TripTime timed the first round trip after loading a game from the moment of loading, though the ship was
  already on its way - it came out far too short (Oslo: 4.5 instead of 9.5 days), and so did the route plan right
  after loading (Overview: about half the load). The first round trip now starts at the ship's next call.

**2026.12.25**
- Overview, Routes: each route starts with your hub - of its two towns the one with more of your routes
  ("Luebeck -> Oslo") - and the list is grouped by hub, the busiest first. The plan is shown for each way on its
  own - "Plan out" away from the hub, "Plan back" to it - since the convoy's room is free again after unloading (before, both ways were added up and
  your own orders were left out: 43 % planned while the ships came back 92 % full). Each way counts the route
  manager's amounts and your own loads: a fixed amount as it is, "max" from the office as what your workshops
  there make more than they use in one round trip (timber, bricks ...; shared by the routes that take it). `+` = a "max" order at the market,
  which cannot be told. The same in report.txt, one line per way.
- New state "almost full aboard": the convoy carries 90 % or more right now.

**2026.12.24**
- Window mode is the default now: `Window=1`, `WindowFrame=0` - a window without a frame that covers the whole
  monitor and looks like full screen, with Alt+Tab without a black screen. Updating: your p3mod.ini is replaced by
  the new one, so this applies to you too.
- Fix: in the game's full screen (`Window=0`) the mod's own windows (Overview, research, town founding) only
  flashed up when clicked: the game's next picture covered them. They are now drawn into every picture.

**2026.12.23**
- Fix: the researched storage counted for thieves as more than two warehouses. In the game, goods are stolen from
  an office only from two warehouses on; with the research every office holding goods was at risk, several thefts
  a week. The same went for burglaries a competitor hires. Thieves now see the
  storage without the research.
- Fix: with AutoSaves=1 the research state stayed with "AUTO" when the autosaves moved on (AUTO -> AUTO 2 ...):
  loading an older autosave started the research empty, and the next save kept it empty. The state now moves with
  its autosave.
- Fix (original game): the cargo of several of your ships added up (ship selection of the trade route and ship
  windows) crashed the game when all of them together held less than one barrel of a ware (a rest of 1-199 units).
  Such a rest now counts as one barrel for the average price.
- Fix (original game): a convoy kept the ship type and cargo space of a ship taken out of it. After removing a hulk,
  a convoy of crayers still counted as too big for the river, and its trade route to Cologne never sailed. Your
  convoys are now counted again from the ships really in them before each route decision.
- Supply routes: a town's own surplus of a ware no longer counts against what your workshops there use of it. The
  surplus goes to the market, not into your office, so the route brought too little and the workshops had to buy
  from the town (Stettin: the town makes 0.9 loads of timber a day more than it uses, your workshops use 2.1 - the
  route counted 1.1). Your workshops' use now gets the full trip and ReserveDays.
- New: a fifth Overview button (a cog) lists your managed routes: towns, ships, cargo space, the fixed loads of the
  day's plan in barrels and as a share of the convoy's room, its cargo on board now, the round trip and its state
  (at sea / in port, or what is wrong: too full - add ships, round trip not measured yet, no fixed amount, no office
  at a goal, a ship named for the route manager that sails no route of two towns). Filter: only from 80 % or with
  a problem. No need to click through the convoys any more.
- New: click a route there to see all 20 wares (goal town, need a day, in the office, order now, plan) and give
  each an extra with -10 / -1 / +1 / +10: the plan keeps that many loads or barrels more in the goal office (timber
  +50: the route brings what the town needs plus 50 in stock, then only what is missing). A ware the route does not
  carry yet gets its orders with the first extra (load from the office in one town, unload into it in the other;
  the arrow button picks which town is the goal) and loses them again at 0. Wares with an order of your own (buy,
  sell, "max") are left alone; with Apply=0 no order is changed. The plan is made again at once. Kept by the
  route's name in p3mod\routeplus.txt.
- Log: an exe the mod does not know is now always reported, whatever its name (before only under the game's own
  name), with what to do about it. At the start the log also says which game the mod found and whether p3mod.ini
  and DDrawCompat.ini come from the matching download.
- Fix: report.txt gave each convoy twice its cargo space, so "MORE THAN THE CONVOY CAN CARRY" came only at twice
  the load.

**2026.12.22**
- Faster: the graphics engine waited for the monitor's refresh before every frame (up to 8 ms at 120 Hz, about
  15 % of the game's time in a siege). New switch `[display] VBlankWait`, 0 = no longer wait (on by default).
- New switch `[display] TextureCache` (MB, 256 by default, 0 = the game's own limit): the graphics engine kept only
  16 MB of unpacked pictures (the Steam engine does not read gl.cfg's TextureCacheSize) and unpacked the same pictures
  again and again - the main cause of stutter in towns and when opening windows such as the shipyard.
- Fix: a Carrack being built was called "hulk" in the shipyard's side panel ("Currently under construction").
- Change: with RepairEveryStop a route that has stops marked "repair" is repaired only at those stops (before,
  every stop with a shipyard repaired, and a slow yard could keep a ship for weeks). Routes without a mark repair
  everywhere as before.

**2026.12.21**
- Fix: the AdminCopy buttons and their line showed on every page of the office; now only on "Trading office".

**2026.12.20**
- Change: the research **Town planning** has three levels: 1 import, 2 imports, then a fourth ware with high output
  when you found a town (instead of the usual three). It no longer unlocks wares with normal output. A game that had
  reached level 4 counts as level 3.
- New: **AdminCopy** (off by default) - set a ware once and pass it on: two small buttons at the end of each row of
  the administrator's page give the amount (barrel) or the price (coin) to all other administrators who sell, buy or
  (amount) do not trade that ware too. A line at the foot of the page says what a button does and how many took it.

**2026.12.19**
- Fix: the rare crash in `ddraw_Dll.dll` (Steam). The top bar is drawn 2276 pixels wide (Width - 284) from a picture of
  996; the engine read each row past the picture's end and crashed when that memory was not there. The mod now makes
  the picture as wide as the bar (repeated, it looks the same) and gives `textures.ini` the sizes it makes.
- New: **AldermanEnvoy** (off by default) - as Alderman of the Hanse you deal with the sovereign's envoy at every town
  gate (selling wares, delivery contracts; gifts stay the mayor's). His text there and the siege warning letter say so.
- New: **BuyRivals** (off by default) - click a competitor's business or house, then the gavel above its window: a
  small box tells you the owner is willing to sell and names the price (`[rivalbuy] Percent` of the building costs, 300 by
  default), with Buy and Cancel. Buying hands the building and the money over the way an auction does; a house that
  changes size while the box is open is sold at the price named. You need an office in that town; a building still
  being built or up for auction cannot be bought.
- Fix: **AldermanEnvoy** checks the real Alderman office (whom the Hanse elected), not a flag every merchant had.

**2026.12.18**
- New: **Overview** - four buttons in the empty row of the side panel open a list over all towns with your office:
  "Storage" (loads stored, room incl. warehouses being built, how full, the six biggest wares; sorted by what
  is stored, so you see where wares pile up) and "Housing" (half-timbered, gabled and merchant's houses per town,
  how full they are and how many are being built, and how satisfied each class is in the game's words; red =
  full, build more) and "Businesses" (your businesses per town and kind, workers of the most, being built; red = a
  ware the kind needs is missing in the office, e.g. a cattle farm without salt or timber; orange = below 90 %
  workers; "Situation" names an event of the town in red - siege, plague, famine, pirates, blockade, boycott,
  port frozen - else the least satisfied class). Click a column to sort. A box per page shows only what needs
  you (more than the room / from 80 % full or dissatisfied / an event, below 90 % or short of a ware); typing picks
  towns by name (Backspace, Esc clears). "Hanse" adds up every ware of all towns and all offices: what the
  businesses make and use a week, what the inhabitants eat (the game's own daily table per class), the balance,
  the stock in the markets and how many days it lasts; where it runs out first and where it is made most. Sorted
  by what runs out first, so you see what the Hanse lacks and which business would pay.
  The buttons light up under the mouse like the game's own and give way to the game's buttons for a ship or
  building.
- A right click closes the mod's windows (overview, research, town search) like the game's own: on the window or
  anywhere over the game; that click does not reach the game.

**2026.12.17**
- RouteManager also sets a fixed unload order at the receiving stop (with **FillOffice**: the stock to reach,
  else the amount loaded), so nothing stays on board and the office does not grow without end. "max" stays as it is.
- RouteManager times the round trip the same way as TripTime (its own timing could miss it) and plans at once
  when the first trip is known. With TripTime the route page heading tells: "Timing the trip" until then,
  "Not manageable" when a `+` route does not fit (two stops in two towns, office load at one, office unload at the other).
- RouteManager: what the office administrator keeps back (a ware he sells only above an amount) no longer counts as
  stock for the town; the office is filled up to the goal on top of it.

**2026.12.16**
- The research and town founding windows show the game's quill as the pointer instead of the Windows arrow.
- RouteManager: the ship name prefix is now `+` (`[routes] Prefix`); the game's name fields cannot take `#`.

**2026.12.15**
- New fix: **FixFishCost** - in the office, fish from a whaling fisherman no longer looks far too dear and whale oil
  far too cheap; the costs are shared by worth (about half and half).

**2026.12.14**
- Fix: with **WeaponPlaces** a crayer could not lead a convoy any more; the bar is now 40 (`[battle] ConvoyPower`).
- Fix: single-digit numbers in town banners stand evenly around the ship.

**2026.12.13**
- New: **ThousandsSep**, **WeekSummary**, **WASD** (off); boxes for the mod's own letters.
- Fix: the balance window above 2,147,483,647; an invisible window that blocked clicks; the mod's official letters;
  the research window's mouse.

**2026.12.12**
- New: **TripTime**, **PirateBands**, **AutoNames**, **JoinLaunches**, **AutoSaves**, **FeedThePoor**,
  **BuyFreeHint**, **SpouseSteward**, **AutoBid**, **SpouseFeeding**, **DowryCarrack**, **SpouseStanding**,
  **SiegeWarning**, **CreditHint**, letter boxes, `[money] MaxCash`, `Width/Height=auto`.
- Fixes of the original game: **FixArtillery**, **FixSiegeBeggars**, **FixRouteFiles**, **FixPatrolLetter**,
  **FixBathHouse**, **FixMarketHall**, **FixMoneyOverflow**.

**2026.12.7 - 2026.12.11**
- First Steam version; window mode, screen size, sea map zoom; English log; German CD version in its own repository.

## Credits

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) by narzoul (0BSD) - shipped unchanged as `ddraw.dll`.
- The causes of the fixed original bugs were found by the [P3Modding](https://github.com/P3Modding) community.
- The town events (production crisis and boom, the informer's rumour) are the idea of the mod
  [Real Events](https://github.com/Xapurri/P3---RealEvents) by Xapurri (Apache-2.0), built anew here for both games.
- The language packs in `p3mod\lang` and the way the game's language is changed are the work of
  [patrician-mods](https://github.com/bmx666/patrician-mods) by Maksim Paimushkin (MIT); their packs are shipped
  unchanged, the code is written anew inside this mod. The Italian pack is this mod's own; it uses the fonts and
  the character set of patrician-mods.
- Patrician III / Patrizier II is a game by Ascaron Entertainment. This is an unofficial fan mod. Apart from the
  language packs, which hold the game's texts in translation, it contains no files of the original game.

## License

[MIT License](LICENSE). DDrawCompat keeps its 0BSD licence; the game's logo and art in the pictures stay with
their owners - see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
