![Patrician III Enhanced 2027](docs/banner.png)

# Patrician III Enhanced 2027

> **German CD version *Patrizier II Gold*?** The same mod in German:
> [patrizier2-gold-enhanced-2027](https://github.com/hutzi/patrizier2-gold-enhanced-2027)

Mods & fixes for **Patrician III** (Steam): modern screen sizes, a real window mode, research at the school, a
fifth ship type, the Stecknitz canal, better trade routes and many fixes. **Every change can be switched off** in `p3mod\p3mod.ini`.

Version **2026.12.28**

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
  <img src="docs/screens/11_building_sites.jpg" width="49%" alt="BuildingSites: the town's houses and what is being built, in the side panel (German version shown)">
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

(off) = shipped switched off.

Building
- **NoAutoStreets** - no automatic streets when placing buildings.
- **NoReservedPlots** - a new business no longer reserves the plot beside it.
- **NoOverflow** - very large groups of one business no longer lose their production.

Ships and sea
- **Pirates** - pirates no longer attack stronger targets. `[pirates] MaxTargetStrength`.
- **Karacke** - the carrack, a fifth ship type after the hulk (800-1000 cargo, own art). `[karacke]`.
- **AutoNames** (off) - new ships are named without the naming window.
- **PirateBands** (off) - number of pirate bands, `[pirates] Bands` (0-5).
- **Captains** - every tavern has a captain for you.
- **SeaMap** - all foreign ships in sight are shown; right click attacks.
- **HarbourShips** - town banners count up to 99 ships (was 9).
- **Weapons** - weaponsmiths work 3 times as fast. `[weapons] Speed`.
- **WeaponPlaces** - other weapon places per ship type and level, `[battle]`. A convoy's leader then needs gun
  power 40 instead of 67 (`ConvoyPower`).
- **WeaponDamage** - weapons do 150 % damage. `[battle] DamagePercent`.

Trade routes
- **RepairEveryStop** - route ships below 90 % are repaired at every stop with a shipyard; a route with stops
  marked "repair" is repaired only there.
- **RepairDetour** - damaged ships call at a stop just for repair.
- **IceKeepRoutes** - ice no longer cancels trade routes.
- **FillShip / FillOffice** (off) - "load N" = until N on board; "unload N" = until the office holds N (the game:
  N more on every visit).
- **RouteManager** - for ships named `+...` a daily supply plan in `p3mod\report.txt`; with `[routes] Apply=1`
  their load and fixed unload amounts are rewritten every day. Ship names take letters, digits, space, `-` and `+` only.
- **TripTime** - the route page shows the round trip time ("Route: 6.5 days").

Towns, family and Hanse
- **FeedThePoor** (off) - a generous feeding of the poor works for 30 days. `[church]`.
- **BuyFreeHint** - the siege's buy-freedom page rates your offer.
- **SpouseSteward** (off) - the spouse runs the home office, no administrator wage.
- **SpouseFeeding** (off) - the spouse repeats your feeding of the poor every 30 days.
- **DowryCarrack** (off) - the dowry is always a carrack.
- **SpouseStanding** (off) - married: more standing and weight in the mayor election.
- **SiegeWarning** (off) - a letter before the sovereign besieges a town with your office.
- **CreditHint** - the goods credit letter names the expected repayment.
- **TownLimit** - towns can be founded up to 40 (was 26).
- **TownWareFix** - a new town gets the right businesses.
- **TownPicker** - choose a new town's wares and imports. `[towns]`.
- **NoRivalTowns** - other merchants no longer found towns.
- **AldermanEnvoy** - as Alderman of the Hanse you deal with the sovereign's envoy at every town gate (the game: only
  in your home town or as the town's mayor); the siege warning says where you can deal with him.
- **TownUpgrade** (off) - the Alderman's mission "bring a town back to prosperity" picks a Hanseatic trading station,
  else a trading office. Once you succeed, the Hanse raises it one step (station to office, office to Hanseatic town)
  and puts up what it lacks of shipyard, guild hall and bath house.
- **Canal** (off) - the Stecknitz canal between Luebeck and the Elbe as a great work of the Hanse, see
  [Stecknitz canal](#stecknitz-canal). `[canal]`.
- **BuyRivals** (off) - a competitor's business or house gets the gavel above its window: the competitor names a
  price and you buy or cancel. Price: `[rivalbuy] Percent` of its building costs (300). You need an office in that town.
- **AdminCopy** (off) - two small round buttons at the end of each ware row of the office administrator: the barrel
  gives that row's amount, the coin its price to every other administrator of yours who trades the ware the same way
  (selling, buying, or for the amount also not trading it). Direction and the other value stay as they are.
- **NoAccusations** - no charges out of nowhere.
- **SameDayAuctions** - your auctions take place the same day. `[auctions] StartHours`.
- **AutoBid** (off) - a box in the auction hall bids for you.
- **Workers** - businesses hire up to twice as fast. `[workers] HireFactor`.

Letters and numbers
- **Messages** - boxes to stop letter kinds and event pictures; `p3mod\letters.log`. `[messages] Hide`.
- **JoinRichtfest** - one letter for all buildings completed in a day.
- **JoinLaunches** (off) - one letter for all ships launched in a day.
- **WeekSummary** - the weekly cost letter ends with costs, income and balance.
- **ThousandsSep** - thousands separators in the balance and the weekly cost letter.
- **Overview** - five buttons below the side panel's buttons: what each of your offices stores (room, how full,
  biggest wares), the houses of each office town (half-timbered, gabled, merchant's: how many, how full, being
  built, how satisfied each class is) and your businesses (workers, a ware they lack, events such as a siege or
  plague), the wares of the whole Hanse (made, used, balance, how long the markets last), and your managed routes
  (how full the day's plan makes each convoy, its cargo now, round trip, what is wrong). Filters and a search.
- **BuildingSites** (off) - in the town view a parchment fills the empty carved wood below the side panel's
  information box: the town's half-timbered, gabled and merchant's houses (how many, how full - orange from 90 %, red
  from 97 % - and "+N" being built) and every kind of building under construction, your own ones marked.

Controls and start
- **Display** - screen size and window mode, see above.
- **WASD** (off) - W, A, S, D move the view like the arrow keys.
- **NoIntro** - no start-up videos.
- **AutoSaves** - the last three autosaves are kept. `[autosave] Slots`.

Bugs of the original game
- **FixArtillery** - every weapon place can be hit, and on the right side.
- **FixSiegeBeggars** - a beaten-off siege no longer raises beggar satisfaction for good.
- **FixRouteFiles** - unpacked route files load again.
- **FixPatrolLetter** - no more crash of the letters list after the patrol mission.
- **FixBathHouse** - bath house bribes work as meant.
- **FixMarketHall** - the market hall shows a week's production, not a day's.
- **FixMoneyOverflow** - no negative values above 2,147,483,647 gold; cash up to `[money] MaxCash`.
- **FixFishCost** - a whaling fisherman's costs are shared between fish and whale oil by their worth (game: 60 / 40).

Always on (no switch):
- Numbers that did not fit: the ship panel shows cargo from 10,000 as "11k" and a convoy's name without "Convoy" in
  front; the trading window shows stocks from 100,000 as "677k"; the business window shows workers from 1,000 as
  "4110 (max.)" or "4110/4890" and amounts from 10,000 as "37.6k"; the dwelling window's numbers no longer run into
  their labels.
- The expedition chart no longer keeps the old marker and the pointer's trail after a click.
- An event picture switched off with the Messages box no longer leaves the screen blurred; in window mode the whole
  screen is drawn anew after a video.

## Research

Click a school you donated: 25 researches in four groups (26 with the canal), one at a time, more schools = faster. Esc or X closes
the window. With `[mods] Research=1` carracks, towns beyond 26, faster weaponsmiths and imports must be
researched first.

| Group | Researches |
|---|---|
| Seafaring | Gun founding, Gun drill, Sailing, Manoeuvres, Reinforced hull, Ballistics, Boarding, Lookout |
| Shipbuilding | Shipwrighting, Carpenters, Stowage, Seamanship, Carrack building |
| Economy | Agriculture, Raw materials, Crafts, Bookkeeping, Architecture, Warehousing, Merchant training, Masons' lodge |
| Hanse | Weaponsmiths, Town planning, Hanse Day, Migration, Hydraulic engineering (with `Canal=1`) |

The state of a save is in `p3mod\research\` - take it along when you move saves.

## Stecknitz canal

`[mods] Canal=1` (shipped off). The canal that Luebeck and Hamburg dug from 1390 to 1398, as a great work of the
Hanse: ships go from the Baltic to the North Sea without the long way round Jutland.

<p align="center">
  <img src="docs/screens/canal_research.jpg" width="49%" alt="The research Hydraulic engineering in the Hanse tab">
  <img src="docs/screens/canal_locks.jpg" width="49%" alt="The lock keeper's window: your ships through the canal or round Jutland">
  <img src="docs/screens/canal_work.jpg" width="98%" alt="The Hanse's contract and the building site: working days and materials">
</p>

1. **Research** - "Hydraulic engineering" in the Hanse tab, 5 levels. With `Canal=0` it is not shown.
2. **Contract** - with level 1 the Hanse offers you the building (a letter). The course is staked out on the sea map;
   a click on a building site opens the contract.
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

Delete `version.dll`, `ddraw.dll`, `DDrawCompat.ini`, the `p3mod` folder and the "karacke" files under
`images`, `iso\lcr` and `Videos`. Saves stay loadable.

## Changes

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
- Patrician III / Patrizier II is a game by Ascaron Entertainment. This is an unofficial fan mod; it contains
  no files of the original game.

## License

[MIT License](LICENSE). DDrawCompat keeps its 0BSD licence; the game's logo and art in the pictures stay with
their owners - see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
