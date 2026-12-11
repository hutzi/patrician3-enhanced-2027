![Patrician III Enhanced 2027](docs/banner.png)

# Patrician III Enhanced 2027

> **German CD version *Patrizier II Gold*?** The same mod in German:
> [patrizier2-gold-enhanced-2027](https://github.com/hutzi/patrizier2-gold-enhanced-2027)

This mods & fixes compilation brings **Patrician III** (Steam version, known in German as *Patrizier II Gold*)
into 2026: modern screen sizes, a real window mode, research at the school, a fifth ship type, better trade
routes and many fixes. **Every single change can be switched off** in one settings file if you don't like it.

Version **2026.12.14**

- Works with Patrician III from Steam (app 33570, English, v1.1).
- The mod changes the running game in memory. The game's exe, its archives and your saves are never modified,
  and no game file is overwritten - it only adds files.

<p align="center">
  <img src="docs/screens/1_carrack.jpg" width="49%" alt="The carrack in the shipyard book">
  <img src="docs/screens/2_research.jpg" width="49%" alt="The research window">
  <img src="docs/screens/3_new_town.jpg" width="49%" alt="Choosing the wares of a new town">
  <img src="docs/screens/4_widescreen.jpg" width="49%" alt="The town view at 3840 pixels wide">
  <img src="docs/screens/5_seamap.jpg" width="49%" alt="The sea map filling a wide screen">
</p>

## Install

1. Download the zip of the [latest release](https://github.com/hutzi/patrician3-enhanced-2027/releases/latest)
   (`Patrician3-Enhanced-2027-v<version>.zip` under **Assets**) and unpack it.
2. Open the game folder: in Steam right click **Patrician III** > **Manage** > **Browse local files**.
3. Copy **everything inside the folder `Patrician III`** of the download into the game folder (keep the
   sub-folders; Windows asks nothing, because no file of the game is replaced).
4. Start the game from Steam as usual.

If the game shows "Please run P2Setup.exe to test your video card" at the start, add `/norescheck` to the
launch options in Steam (Properties > General > Launch options).

To check that it works: after the first start `p3mod\p3mod.log` exists, its first line reads "running in the
Steam Patrician III", and it lists every part that is switched on. A line with "NOT" means that part was left
out because the game's code was not as expected - the game then simply behaves as the original there. On any
other build of the game the mod stays completely passive.

| File | What it is |
|---|---|
| `version.dll` | the mod itself |
| `ddraw.dll` | [DDrawCompat](https://github.com/narzoul/DDrawCompat) 0.7.2 by narzoul, unchanged (free, 0BSD licence) - makes the old game run on current Windows, and it is what loads `version.dll`. **Without it the mod is not loaded.** |
| `DDrawCompat.ini` | settings of DDrawCompat |
| `p3mod\p3mod.ini` | all settings of the mod |
| `p3mod\karacke\lcr_files.lst`, `images\...`, `iso\lcr\...`, `Videos\Karacke.sks` | sprites, pictures and launch video of the carrack (new files only) |

The mod creates `p3mod\p3mod.log`, `p3mod\display\` (screen files for your size) and `p3mod\research\`
(research state per save) itself. If the game may not write into its folder, the mod puts these files into
`%LOCALAPPDATA%\p3mod\` (the log's first line says so); it always reads `p3mod.ini` in the game folder. If there
is no `p3mod.log` at all, the mod was not loaded: are `version.dll` and `ddraw.dll` next to `Patrician3.exe`?

## Settings

Open `p3mod\p3mod.ini`. The section `[mods]` at the top has one line per part: `1` = on, `0` = off. A part that
is off is not touched at all. `All=0` switches the whole mod off. Changes take effect at the next game start.
The sections further down hold the fine settings (numbers, limits, logging).

### Screen size (render resolution)

`[display] Width` and `Height` (default `auto`) replace both large screen modes of the game, 1024x768 and
1280x1024: choose either of them in the game's options. The mod makes the screen files for that size itself -
the top bar, the side panel and the full map fit the new size. `Width=0` / `Height=0` keeps the game's own
sizes.

`auto` takes the size your monitor is set to (read at every start). On a monitor wider than 4636 (e.g.
5120x1440) the mod takes the largest fitting size from `SupportedResolutions` in `DDrawCompat.ini`. On a 4K
monitor letters and windows come out small with `auto` - then set a fixed smaller size (e.g. `Width=1920`,
`Height=1080`), which is scaled up to the screen.

The engine sets the upper limit: the town map is 4352 pixels wide, and the town view (`Width` minus the 284
pixels of the side panel) must not be wider, or the game crashes in the town view. So the largest width is
**4636** (4608 works, 4672 and 5120 crash - tested); a larger `Width` is taken as 4636 (`p3mod.log` says so).
Heights up to 2160 are tested; in window mode the engine draws no higher than the monitor, so keep `Height`
at or below your monitor's height. Tested working (new game, town view of Luebeck): 2560x1080, 2560x1440,
3840x1600, 3840x2160, 4608x1944, and 3840x1620 with `WindowScale=fit`. Larger render sizes show more of the
map, with smaller buttons and text; for a larger monitor use the window mode's scaling (below).

**Sea map at high resolutions:** the sea map's picture is only 2400 x 1800 pixels. With a render resolution
higher than **2684 wide or 1842 high** (4K for example) the sea map must be zoomed - and it will be: the mod
enlarges it so that it fills the view (at 3840 wide by 1.48). Letters, windows and the side panel keep their
size; clicks and ship orders land where you click. Below that size nothing changes. This is a bugfix: the
original game showed a second copy of the map on the right and its lower rows could not be reached.
(`[display] SeaMapZoom=0` brings the old behaviour back.)

In full screen the size must also be listed in `DDrawCompat.ini` under `SupportedResolutions` (the file lists
the usual sizes; add yours if it is missing). With `DisplayResolution = desktop` the monitor keeps its own
resolution and DDrawCompat scales the game's picture onto it. For exact scaling by whole factors (e.g.
2560x1080 on a 5120x2160 monitor) use `DisplayFilter = integer`. All options:
https://github.com/narzoul/DDrawCompat/wiki/Configuration

This replaces the older resolution tools and guides for Patrician III. Files such a tool left in the game
folder (`scripts\accelMap.ini`, `screenGame.ini`, `textures.ini`, `images\...`) may stay: the mod adapts them
to its own size. Do not start a game exe changed by such a tool.

### Window mode and scaling

`[display] Window=1` runs the game in a real window instead of full screen. The game's graphics engine has a
hidden window mode of its own; the mod switches it on. It is meant for switching to other programs (Alt+Tab)
without a black screen.

- `WindowFrame=1` (default): a normal window with a title bar inside the desktop's work area.
  `WindowFrame=0`: no title bar, centred on the whole monitor - as large as the monitor it looks like full
  screen.
- `WindowMouseLock`: `1` (default) keeps the mouse on the game's window while it is the active one, which helps
  with more than one monitor; after Alt+Tab, minimising or closing the mouse is free again. `0` = off.
- `WindowScale`: the window is this many times the render resolution; the picture is enlarged into it and the
  mouse works as usual.
  - `0` (default) = automatic whole factor: without a frame the largest that fits on the monitor, with a frame 1.
    Sharpest picture.
  - `fit` = the largest factor that fits, decimals too, keeping the picture's shape (on the monitor without a
    frame, in the work area with one). A render size with the monitor's shape then fills it completely and you
    see more of the map; the picture is a little softer.
  - a number such as `1.5` = exactly that factor (0.25 to 8). `1` = no scaling.
- `WindowX` / `WindowY`: the window's top left corner, `-1` = centred. A window you moved stays where you put it.

Examples for a 5120x2160 monitor with `Window=1`, `WindowFrame=0`:
- `Width=2560`, `Height=1080`, `WindowScale=0` - drawn at 2560x1080 and shown at exactly twice the size: sharp,
  large text.
- `Width=3840`, `Height=1620`, `WindowScale=fit` - drawn at 3840x1620 and shown at 1.333 times: covers the
  monitor too and shows more of the map, smaller text.
Nothing in `DDrawCompat.ini` has to change for the window mode.

## What the mod changes

Building in towns
- **NoAutoStreets** - the game no longer builds streets on its own when a building is placed (no access roads,
  no cross streets at row ends). Only the layout's own roads exist.
- **NoReservedPlots** - a new business no longer reserves the plot beside it.
- **NoOverflow** - very large groups of one business in one town (about 158 sawmills, 211 hemp farms,
  237 vineyards) no longer lose their production and stock to an overflow.

Ships and sea
- **Pirates** - pirates do not attack a target that is stronger than they are (original: up to 43% stronger,
  and hired pirates attack anything). `[pirates] MaxTargetStrength`.
- **Karacke** (the carrack) - a fifth ship type after the hulk in the shipyard: 800-1000 cargo depending on
  the yard, own crew and upgrade figures, own pictures, sprites and launch video (made for this mod from a 3D
  model - no original art reused). Offered by yards that build good hulks, never in river towns. `[karacke]`.
- **AutoNames** (off) - new ships get the name the game offers ("Cog", "Cog 2", ...) without the naming window
  that stops the game after a launch. Renaming works as always.
- **PirateBands** (off) - at most as many pirate bands as `[pirates] Bands` says (0 to 5; the game has 1, 3 or 5,
  depending on its setting). Others break up in the next days. Pirates of missions and hired pirates still exist.
- **Captains** - every tavern always has one captain who waits for you.
- **SeaMap** - the sea map shows every foreign ship in sight of your ships (the original shows two "contacts"
  per ship), and a right click can attack them.
- **HarbourShips** - the sea map counts up to 99 ships at a town (the original stops at 9).
- **Weapons** - weaponsmiths make ship weapons and cutlasses 3 times as fast. `[weapons] Speed`. With research
  on they start at the game's own speed and the research "Weaponsmiths" raises it.
- **WeaponPlaces** - other numbers of weapon places per ship type and upgrade level (large+small: snaikka
  0 / 0+2 / 0+4, crayer 0 / 0+2 / 2+2, cog 2+2 / 4 / 6+2, hulk 4 / 6 / 8+2, carrack 6 / 8 / 12). `[battle]`.
  A convoy's leader then needs gun power 40 instead of 67, so a crayer can still lead one (`[battle] ConvoyPower`).
- **WeaponDamage** - all ship weapons do 150 % damage, so fights with fewer weapons do not last longer.
  `[battle] DamagePercent`.

Trade routes
- **RepairEveryStop** - a route ship below 90% hull is repaired at every stop with a shipyard.
- **RepairDetour** - a damaged ship also calls at a stop where it has nothing to trade, to be repaired.
- **IceKeepRoutes** - a frozen harbour no longer cancels trade routes; ships trade on in their town or wait
  for the thaw.
- **FillShip / FillOffice** (off by default) - "load N" means until N are on board; "unload N" means until
  the trading office holds N. They change how all routes behave, so switch them on deliberately.
- **RouteManager** - for supply routes from one central hub: on routes whose ship name starts with `#`, fixed
  load amounts are recomputed every game day from the receiving town's need. With `[routes] Apply=0` it only
  writes `p3mod\report.txt` and changes nothing.
- **TripTime** - a ship's route page shows how long a round trip takes: "Route: 6.5 days" instead of "Trade
  route". It is measured from loading on; the value appears once the ship has sailed its whole round (a round
  only counts when the ship called at another town on it).

Towns and Hanse
- **FeedThePoor** (off) - a very generous feeding of the poor in the church draws 50 % more beggars for 30 days
  (`[church] FeedDays`, `FeedFactor`; the game itself gives one push on the next day only). The church's
  "Feeding the poor" page shows how long it still works. With Research on it is kept through save and load.
- **BuyFreeHint** - in a siege the "buy freedom" page shows under the leader's words how good the chance of
  the typed offer is: none, low, fair, good or certain. It does not tell the exact price; the game asks between 10
  and 15 times the number of inhabitants (at most 10,000 inhabitants counted).
- **SpouseSteward** (off) - after the wedding the spouse runs the trading office in the home town: the
  administrator there costs no wage.
- **SpouseFeeding** (off) - when married, the church's "Feeding the poor" page in your home town has a box
  "Spouse gives the same every 30 days". Ticked, your spouse repeats your last feeding there every
  `[church] FeedDays` days, with the goods of your office and your ships in town. The box and the feeding are
  kept after loading.
- **DowryCarrack** (off) - the dowry of a wedding is always a carrack, instead of a smaller ship by the size of
  your fleet (needs `Karacke=1`).
- **SpouseStanding** (off) - when married you gain a little standing in your home town every day, and in its
  mayor election you count a tenth more.
- **SiegeWarning** (off) - when the sovereign's mood towards a town with your office falls into its last band
  (the siege comes next), your factor writes you a letter with a rough count of days. One letter per fall; after
  loading at most once more.
- **CreditHint** - the letter in which you accept a request of the sovereign (goods credit) names the expected
  repayment. The game pays on the due day and says nothing before.
- **WeekSummary** - the weekly letter of costs ends with a line of the total costs, the income and the balance of
  the week.
- **ThousandsSep** - the balance window and the weekly letter of costs show their numbers with thousands separators
  (2,011,756,416).
- **WASD** - W, A, S and D move the view of the town and of the sea map like the arrow keys (off by default). The
  letters still reach text fields; while you type them there the view behind may move.
- **TownLimit** - the alderman's "found a settlement" mission is offered up to 40 towns (original 26).
- **TownWareFix** - a new town gets the businesses for the wares the Hanse lacks (the original is one
  business off).
- **TownPicker** - when you accept the mission, a window in the game's style lets you choose the town's wares
  and its imports (skins, salt, wine, spices). Limits: `[towns] Effective`, `Normal`, `Imports`. The X keeps
  the game's own choice.
- **NoRivalTowns** - the other merchants no longer take the "found a settlement" mission (they never build
  such a town up).
- **NoAccusations** - no more charges out of nowhere (indecent behaviour, heresy). Charges you earn stay.
- **SameDayAuctions** - a ship or building you put up for auction in the guild is auctioned the same day,
  `[auctions] StartHours` game hours later (the game waits 14 to 20 days).
- **AutoBid** (off) - the guild's auction hall has a box "Bid automatically". Ticked, the mod bids the next step
  for you in every auction of a guild you belong to, whenever somebody else leads and your cash covers it. It
  stays ticked until you untick it, also after loading (`[auctions] AutoBidOn`).
- **Messages** - `p3mod\letters.log` lists every letter you receive with its kind as a number;
  `[messages] Hide=` takes the kinds you do not want delivered (e.g. 77 = "Captain has gained experience").
  In the game, a slip below a letter in the letter book has a box "Do not deliver letters of this kind" and the
  list of the kinds switched off, to switch them on again; the picture window of an event (e.g. "Cog finished")
  has a box "Do not show this message again" (`[messages] Box`, `HidePopups`). Letters and windows that ask
  for an answer have no box.
- **JoinRichtfest** - the "Completion" letters of one game day become one letter ("12 Half-timbered Houses
  and 3 Merchant's Houses were completed today in Luebeck.").
- **JoinLaunches** (off) - the same for the launch letters of a day ("3 Cogs and 1 Hulk were launched today in
  Luebeck.").
- **Workers** - businesses get their workers faster: up to 24 workers a day instead of 12
  (`[workers] HireFactor`).

Screen and start
- **Display** - the screen size and the window mode, see above.
- **NoIntro** - the start-up videos are skipped.
- **AutoSaves** - the last three autosaves are kept: the newest is called AUTO as always, the older ones AUTO 2
  and AUTO 3 (`[autosave] Slots`, 2 to 9).

Bugs of the original game
- **FixArtillery** - in a sea battle every weapon place of a ship can be hit, and a hit damages the weapons of
  the side that was hit (in the original some places were never hit, and hits often struck the weapons of the
  other side).
- **FixSiegeBeggars** - a beaten-off siege raises the satisfaction of the rich, wealthy and poor, but no longer
  that of the beggars for good.
- **FixRouteFiles** - trade route files stored unpacked load again.
- **FixPatrolLetter** - a letter of the patrol mission carries a nonsense town; once it was in the letters list,
  the game crashed every time the list was opened, also after loading. Now only its town name is missing there.
- **FixBathHouse** - in the bath house a failed bribe no longer counts for another merchant, an annoyed
  councillor no longer keeps silent in every town (his annoyance is forgotten on your next visit), and at most
  2 councillors of a town can be bribed - that limit was meant but never worked.
- **FixMarketHall** - the market hall's weekly production shows a week's production of the town (the original
  showed one day's under "weekly", a seventh).

- **FixMoneyOverflow** - a company value above 2,147,483,647 gold no longer turns negative, and a burglary of a
  very rich merchant no longer steals a negative sum. Cash may grow to `[money] MaxCash` (default 2,000,000,000;
  the game stopped at 999,999,999; more than 2,147,483,647 is not possible). The balance window shows its amounts
  above 2,147,483,647 without turning negative and adds up its sums and total itself.

## Research

A click on a school you donated opens the research window. There are 24 researches in four groups; each has
levels, costs gold when you start it and takes game days. One research runs at a time. More schools make it
faster: 1 school 100 %, 4 schools 200 %, 9 schools 300 %. When a level is finished, a letter "Research
completed" arrives. The game's own school window does not open after it; to see it, click the school again
within half a second after closing the research window. The game goes on while the window is open, like with
the game's own windows; Esc or X closes it. In a scaled window (`WindowScale`) the mod's windows are enlarged
like the game's picture.

| Group | Researches |
|---|---|
| Seafaring | Gun founding (damage), Gun drill (reload time), Sailing (speed on the sea map), Manoeuvres (turning and speed changes in sea battles), Reinforced hull (less damage taken), Ballistics (range), Boarding, Lookout (sight) |
| Shipbuilding | Shipwrighting (ship price), Carpenters (build and repair time), Stowage (cargo space), Seamanship (crew needed), Carrack building |
| Economy | Agriculture, Raw materials, Crafts (production), Bookkeeping (wages), Architecture (building costs), Warehousing (trading office storage), Merchant training (trade prices) |
| Hanse | Weaponsmiths (up to 3 times as fast), Town planning (imports and normal wares when you found a town), Hanse Day (up to 30 / 34 / 37 / 40 towns), Migration (more beggars where businesses look for workers) |

With research on (`[mods] Research=1`), every game starts with the original limits and research unlocks the
rest: carracks, towns beyond 26, the faster weaponsmiths, imports in the town picker.

Merchant training: you buy 2 % cheaper and sell 2 % dearer per level - but never beyond the middle between
the town's buying and selling price for the same goods.

The research state of a save is the file `p3mod\research\m<kind of game>_<save name>.txt`, written whenever
the game saves. If you move saves to another PC, take these files along.

## Remove

Delete `version.dll`, `ddraw.dll`, `DDrawCompat.ini`, the `p3mod` folder and the files with "karacke" in their
name under `images`, `iso\lcr` and `Videos`. Saves stay loadable; carracks already built remain as very large
hulks, founded towns stay.

## Changes

**2026.12.14**
- Fix: with **WeaponPlaces** a crayer could no longer reach the gun power a convoy's leader needs (67); the bar is
  now 40 (`[battle] ConvoyPower`).
- Fix: on the sea map a single-digit number pair in a town banner stands evenly around the ship (both 4 pixels further left).

**2026.12.13**
- New: **ThousandsSep** - thousands separators in the balance window and in the weekly letter of costs (2,011,756,416).
- New: **WeekSummary** - the weekly letter of costs ends with a line of the total costs, the income and the balance.
- New: **WASD** - W, A, S and D move the view of the town and of the sea map like the arrow keys (off by default).
- New: the mod's siege warning and research letters each get the box "Do not deliver letters of this kind".
- Fix (**FixMoneyOverflow**): the balance window showed amounts above 2,147,483,647 as negative numbers; the sums and
  the total are now added up right, also above 4 billion.
- Fix: a picture message of a kind switched off (`HidePopups`) could leave an empty, invisible window that caught
  every click and could crash the game.
- Fix: the mod's official letters (siege warning) are one longer scroll with a single roller at the bottom; their
  short headings ("Sovereign", "Research") fit into the letter book's list.
- Fix: on the sea map a single-digit number in a town banner stands next to the ship.
- Fix: the research window no longer loses the mouse pointer to the game.

**2026.12.12**
- New: **TripTime** - the route page shows how long a round trip takes ("Route: 6.5 days").
- New: **PirateBands** - the number of pirate bands can be set (`[pirates] Bands`, off by default).
- New: **AutoNames** - new ships are named without the naming window (off by default).
- New: **JoinLaunches** - the launch letters of a day become one letter (off by default).
- New: **AutoSaves** - the last three autosaves are kept (AUTO, AUTO 2, AUTO 3).
- New: `[display] Width=auto` / `Height=auto` (now the default) - the monitor's resolution is detected.
- New: **FeedThePoor** - a large feeding of the poor works for weeks, the church shows it (off by default).
- New: **BuyFreeHint** - the buy-freedom page of a siege shows the chance of the offer.
- New: **SpouseSteward** - the spouse runs the home town's office, its administrator costs nothing (off by default).
- New: **AutoBid** - a box in the auction hall bids for you (off by default).
- New: **SpouseFeeding** - the spouse repeats your feeding of the poor every 30 days (off by default).
- New: **DowryCarrack** - the dowry of a wedding is always a carrack (off by default).
- New: **SpouseStanding** - married, more standing and weight in the mayor election (off by default).
- New: **SiegeWarning** - a letter before the sovereign besieges a town with your office (off by default).
- New: **CreditHint** - the goods credit letter names the expected repayment.
- New: a box in the letter book switches a kind of letter off ("Do not deliver letters of this kind"), a list on
  the same slip switches it on again; the picture windows of events get a box "Do not show this message again"
  (`[messages] Box`, `HidePopups`).
- New: `[money] MaxCash` - cash may grow to 2,000,000,000 (game: 999,999,999).
- New: in the options the row "Game resolution" shows the size from `[display]` (e.g. 2560 x 1080) and its buttons
  are greyed out - the mod turns both game sizes into that one anyway.
- Fix: with **SameDayAuctions** the auction hall said the auction was over for your own auctions instead of showing
  the running one.
- Fix: in window mode (`Window=1`) a click into the game window did not bring the game back after Alt+Tab (the
  game holds the mouse, so Windows does not activate it); now the click brings it to the front and the mouse is
  kept on the window again.
- Bugs of the original game fixed: weapon places in sea battles (**FixArtillery**), beggars after a siege
  (**FixSiegeBeggars**), unpacked route files (**FixRouteFiles**), the letters list crash after the patrol
  mission (**FixPatrolLetter**), bath house bribes (**FixBathHouse**), the market hall's weekly production
  (**FixMarketHall**), a negative company value and negative thefts with very large fortunes
  (**FixMoneyOverflow**).
- If the game cannot write into its folder, the mod writes its log, research states and screen files to
  `%LOCALAPPDATA%\p3mod\`; an unknown build of the game is named in the log instead of the mod staying silent.
- Fix: "1 kinds are not delivered to you" now reads "1 kind is ...".

**2026.12.11**
- `p3mod.log` has no German words any more (hulk, catapult, Completion letters, Migration ...); the German
  CD version writes it in German.

**2026.12.10**
- Bugfix: a `Width` above 4636 no longer crashes the town view; it is taken as 4636 (the town map's limit).
- Bugfix: layout files a resolution tool left in the game folder (`scripts\accelMap.ini`, `screenGame.ini`,
  `textures.ini`) no longer override `[display] Width/Height`; the mod adapts them too.
- The same `version.dll` now also runs the German CD version *Patrizier II Gold* again (in German, with window
  mode, screen size and sea map zoom), in its own repository; in the Steam game nothing else changes.

**2026.12.9**
- Bugfix: with the sea map zoom on (`SeaMapZoom=1`), the town view at large resolutions (for example
  3840 wide) stayed black or kept showing the sea map. 2026.12.8 had this fault; please update.

**2026.12.8**
- Bugfix: at render resolutions above 2684 wide or 1842 high (4K included) the sea map is zoomed to fill the
  view instead of repeating on the right with unreachable lower rows (`[display] SeaMapZoom`, on); letters and
  windows on top keep their size.

**2026.12.7** - first version for the Steam Patrician III
- Runs with the Steam Patrician III (English). No exe is shipped or changed.
- Screen size (switch `Display`): the large screen modes become `[display] Width x Height`; top bar, side
  panel and full map are made for that size by the mod. No resolution tool is needed any more.
- Window mode (`[display] Window=1`), with or without a frame, scaled by whole or decimal factors (`WindowScale`, `fit`);
  scaled windows no longer leave old picture pieces in the town view and keep their size after the game's menu.
- No intro (switch `NoIntro`): the start-up videos are skipped.
- All texts of the mod in English.

Earlier versions (German Patrizier II Gold only)
- 2026.12.6 - Research "Migration", faster hiring of workers, the "Research completed" letter, one letter
  for all buildings completed in a day.
- 2026.12.5 - Your auctions take place the same day.
- 2026.12.4 - Research "Manoeuvres"; the sea map counts up to 99 ships at a town; clicks next to the mod's
  windows no longer reach the game behind them.
- 2026.12.3 - Research "Merchant training"; the shipyard shows cargo space with the Stowage bonus.
- 2026.12.2 - Research at the school; weapon places and 150 % damage; rivals no longer take the "found a
  settlement" mission; the letter log and hidden letter kinds.
- 2026.12.1 - First version: building, the carrack, pirates, captains, sea map, weaponsmiths, trade routes,
  towns.

## Credits

- [DDrawCompat](https://github.com/narzoul/DDrawCompat) by narzoul (0BSD) - shipped unchanged as `ddraw.dll`.
- The causes of the fixed bugs of the original game were found and described by the
  [P3Modding](https://github.com/P3Modding) community.
- Patrician III / Patrizier II is a game by Ascaron Entertainment. This is an unofficial fan mod; it contains
  no files of the original game.

## License

The mod is released under the [MIT License](LICENSE). DDrawCompat keeps its own 0BSD licence, and the game's
logo and art shown in the pictures stay with their owners - see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
