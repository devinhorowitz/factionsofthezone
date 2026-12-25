# Factions of the Zone

**The Zone's factions as living powers.** They hold ground, grow or bleed, make war and truces,
and talk about it on the PDA. You can stand with one, broker between them, or stay out of it.

A mod for the S.T.A.L.K.E.R. Anomaly modpack G.A.M.M.A. (Anomaly 1.5.3 with Modded Exes), a
sibling to [Seasons of the Zone](https://github.com/devinhorowitz/seasonsofthezone) and
[Arsenal](https://github.com/devinhorowitz/GAMMA-Arsenal-App). A Warfare lite for the story game:
the factions fight over the Zone around your story, not instead of it.

![The Factions page in the PDA](media/page.jpg)

## Status

1.2.0 is the latest release, and work goes on. The plan is in [docs/DESIGN.md](docs/DESIGN.md).

## How it plays

**Watch the Zone shift.** Once a game day the factions' fights move their relations: kills, ground
taken, the fronts they share, a common enemy. Wars, truces and alliances come out of it, each one
news on your PDA in the faction's own voice. The Factions page says where the fighting is and who
is winning, and the PDA map marks each fight.

![A fight on the PDA map](media/map.jpg)

**Take a side.** Your kills count like anyone's. Fight beside a faction and its enemies remember
it; help a side win a front and its squads lean toward that front.

**Found your own faction.** Name it in MCM. It starts with your old faction's friends and enemies,
your companions join it, and from then on it goes to war, makes truces and finds allies in its own
name, moved by your kills and your members'. What never changes for your old faction never changes
for yours: found it from the Loners and the Bandits and the Military stay what they were to you.

![Your faction on the Factions page](media/your-faction.jpg)

**Fly your colors.** Sidorovich and every faction's own traders have your faction's patches sewn
to order, so whatever faction you came from, someone will sell you them. Your members wear them
and leave one behind when they fall, and with Wearable Devices you wear one on your bracer. The
art is a placeholder, there to be replaced: your own image makes the faction yours.

![Your patch on the bracer](media/patch-bracer.jpg)

**Bring your settlers in** (with Homestead). While you lead a faction, the residents of your
camps grow loyal to it: a home, work, a comfortable camp, promotions, raids beaten off. At 70 one
asks to join, and you accept or decline on the Factions page. Let a member's loyalty fall under 30
and they go back to their own faction. A Master who holds full loyalty for two weeks as a member
is sworn for life, and lifts everyone in their camp. When a camp falls, its sworn members and the
loyal among the rest head for another of your camps.

**Make them give up** (with Homestead). Beat a rival outpost of a faction at war with you and its
last fighters may give up. The greener they are, the likelier they are to come over to your
faction and head for one of your camps, or to surrender: a ceasefire of a few days before they
turn on you again. Veterans fight to the end.

**Earn their faction's favor.** A member who came from another faction brings a small perk of theirs
while you're not at war with it:

- Loners, Ecologists, Freedom, Duty and Clear Sky: a discount on one kind of goods at their traders
  (food and drink, medicine, mutant meat, repair kits and tools, detectors and devices)
- Military: cheaper airlifts
- Mercenaries: mercs likelier to take your contract
- Renegades: beaten outposts likelier to come over
- Bandits: their squads on your map
- Monolith, Sin and ISG: their radio chatter

A perk grows faster with each member from that faction, more for higher ranks, until a full
settlement of them reaches the cap. It's strongest near them: a Rostok settlement of Duty men sways
Rostok's traders, and settlements all over the Zone pay. It's light on purpose: only when you buy,
never when you sell, and nothing free. MCM's sliders set how far the perks can grow.

Members from a faction also make your relations with it move more, for better or worse: do Duty a
favor with Duty men in your ranks and it counts for more, and so does crossing them.

**Mind your footprint.** Members draw their enemies. Squads hostile to your faction, or to the
factions your members came from, come to where your members are, from that level and the ones next
to it, and more of them the bigger your faction is there. Stay small and light and you slip by;
grow big in a busy place and your enemies answer like an immune response. A mix of members spreads
that attention; twenty men from Duty bring Freedom down on you. Spread out to keep the peace, or
gather to start a war.

Mind whose ground it is, too. Settling your people where another faction holds the land strains your
relation with it day by day. Members who came from that faction and your companions don't count, and
an ally, or a faction whose relation with yours never changes, doesn't mind. And a stalker you kill on
another faction's ground costs you some of its goodwill, unless it's at war with the victim's faction.

### Coming next

- **Invasions:** factions pushing into each other's ground, not only leaning toward it.
- **Other custom factions**, beside your own.

## Features

**Your own faction.** In MCM you can found a faction of your own and name it. It's a real faction to
the game: it starts with the friends and enemies of the faction you came from, you lead it from your
old faction (keeping its traders and tasks; you can choose to join it instead), and your companions
join it. Disband it and everyone goes back to their old faction.

**Your faction's patch.** Traders have patches sewn for the faction you lead: ask, and buy as many
as you like, 650 RU apiece. Sidorovich does, and so do each faction's own traders at the bases its
players start from, so a trader will deal with you whatever faction you came from:

| Faction | Traders |
|---|---|
| Loners | Sidorovich (Cordon), Owl (Zaton) |
| Military | Sergeant Spooner (Agroprom), Major Zhurov (Cordon) |
| Bandits | Olivius (Dark Valley), Klenov (Jupiter), the trader at the Truck Cemetery |
| Clear Sky | Spore (Great Swamps) |
| Duty | Colonel Petrenko (Rostok) |
| Ecologists | Professor Sakharov (Yantar), Professor Hermann (Jupiter) |
| Freedom | Skinflint (Army Warehouses), Ashot (Jupiter) |
| Mercenaries | Dushman (Dead City), Vector (Zaton), Meeker (Pripyat) |
| Monolith | Krolik and Olivar (Pripyat), the trader at the Jupiter depot |
| Sin | Stribog (Red Forest) |
| ISG | Major Hernandez (Jupiter) |

The Renegades have no trader; the Bandits', who are friendly to them, take their orders. Your
members wear the patch and leave one behind when they fall, and it's your faction's emblem on the
Factions page. The art is a placeholder, an oval patch with this mod's banner, there to be
replaced: [docs/CUSTOM-PATCH.md](docs/CUSTOM-PATCH.md) shows how to put your own emblem on the
patch, the page and Wearable Devices' bracer, with a tool that makes the files from one picture.

![Asking Sidorovich](media/sidorovich.jpg)

**Settlers who earn their place** (with Homestead). While you lead a faction, each resident of your
Homestead camps has a loyalty to it, 0 to 100.

- **It starts** at 30, plus 10 if they came from the faction you did and 10 if they were your
  companion, and 15 more or less if their faction is a friend or an enemy of yours.
- **Once a game day** it rises with living and working in the camp and the camp's comfort, and falls
  when your faction and theirs are enemies (higher tiers feel it more), when you're at war with two
  factions or more, or when the camp is miserable.
- **Events** move it too: a promotion, a weapon bought with their savings, a raid beaten off (more for
  its guards) and an expedition back raise it; a campmate killed lowers it.
- **At 70** a resident asks to join: Accept or Decline on the Factions page, where the residents
  nearest to asking show too. Decline costs them 10 and three days before they ask again. MCM can
  accept every request as it's made.
- **A member** fights for your faction. Under 30 they go back to their own and stay on as a resident.
- **A Master at 100** after 14 days as a member is sworn for life: they never leave over loyalty, and
  each adds 1 a day to everyone else in their camp, up to 3.
- **When a camp falls,** its sworn members stay in your faction, and each of the others stays at a roll
  of their loyalty: at 70, seven times in ten. Those who stay head for another of your camps with
  room, by way of a smart near it that no enemy of yours holds, and move in when they get there; a camp
  that turns them away sends them on to the next. With nowhere to go, the sworn wait in the Zone and
  look again each day, and the others go back to their own faction. A sworn member an unhappy camp
  lets go looks for another camp the same way.

Every number is in the `[loyalty]` section of `fotz_politics.ltx`.

**Outposts that give up** (with Homestead). Homestead's rival outposts each hold up to five fighters
of one faction. Beat one that's at war with you, while you're there, and once it's down to 40% of
the most it had (two of five, or the last one standing), its survivors roll once, by their average
rank:

- **They come over to your faction** (30 in 100 for novices, 4 less a rank, 2 for legends). They join
  as settler members at loyalty 50 and head for a camp of yours with room, and the outpost is lost to
  their faction as if you'd wiped it out. Without a faction of yours, "Residents can join" on, and
  room in a camp, they surrender instead.
- **They surrender** (50 in 100 for novices, 7 less a rank, 1 for legends): a ceasefire with you and
  your companions for one to three game days, then they're hostile again. Hitting one of them, even
  with a silent knife, ends it at once.
- **They fight on.**

Every number is in the `[outposts]` section of `fotz_politics.ltx`.

**Politics.** Kills between two factions, ground one takes from the other, fronts where both are
fighting, and a common enemy push each pair's relation. Once a game day the push moves it, within a
daily limit, and old grudges fade. When a pair crosses into enmity, they go to war; after quiet
days, a truce; when a common enemy brings two factions close, an alliance. Each is news on your
PDA in the faction's own voice. Monolith, Sin, ISG, Renegades and the base game's lore pairs (Duty
and Freedom, the Military and the Loners, and others) never change, and every other pair has
limits. The faction you lead is a side too: its members' kills and yours move its relations, and
it goes to war and makes peace in its own name. It steps aside while the base game's dynamic
relations, Fluid Relations, Dynamic Faction Relations Customizer, or Warfare mode handle relations.

**Territory.** Factions at war lean toward the fronts they're winning. When a squad picks where to
go next, ground held by an enemy weighs more where its faction outnumbers that enemy on the level,
and less where it's outnumbered. It's only a bias in the game's own choice: nothing is ordered or
spawned, and story squads, squads on a scripted errand, your companions and Homestead's garrisons
are left alone.

The Factions page says where the fighting is and who is winning, a level a line. A side that takes the
upper hand on a front says so on your PDA (with PDA news on Everything). The PDA map marks each fight
with its two sides' names, red where it's your side's, amber elsewhere: hover a marker for who is
winning there and which factions there are hostile to you.

**The Factions page.** Four subpages, each listing everything and scrolling when it runs long.
Relations: your side (the faction you lead, or your own) and, in words, how each faction whose
relation with it can change stands with you, what holds it there (a war, a truce, an alliance),
whether it's getting better or worse, and its leader; the factions that never change, a line for
each standing ("Permanent enemies: ..."); and your perks, footprint and strain where you are.
Fighting: every level where factions fight. Members (while you lead a faction): every member, and
every resident asking to join, with Accept and Decline. War log: all of it. The footer has a
button to the PDA's own Relations tab, which has the numbers.

**Reset relations** is a one-time switch in MCM: every relation goes back to a new game's (your
faction's to its founding), and every war, truce and alliance ends. It can't be undone.

Open it your way: from a PDA tab of its own, from its tile in Mod App Creator's launcher, or with a
key that opens it in a window of its own (sharper than the 3D PDA). Mod App Creator is optional:
without it the page has its tab; with it, the tile, or the tab if you choose it in MCM. The key
works either way.

![The Factions tile in Mod App Creator's launcher](media/launcher.jpg)

**Options.** In MCM, under Factions of the Zone:

- **Your faction:** found or disband it (off by default), its name, whether you join it yourself (off
  by default), and whether companions join.
- **With Homestead:** whether residents can join, whether their requests are accepted as they're made
  (off by default), and whether beaten outposts can give up.
- **Faction perks:** on or off, and a slider for each cap.
- **Politics and territory:** politics, the territory steer, and sliders for how much your footprint
  draws, how much settling on others' ground strains relations and what a kill there costs.
- **What you see:** the fighting on the PDA map, and PDA news: off, wars, truces and alliances (the
  default), or everything.
- **The census log.**
- **Two switches that act once:** Reset relations, and removing your faction's patches (before you
  remove the mod).
- **The Factions page's key** (unbound by default) and, with Mod App Creator, the page's own PDA tab
  (off by default).

**Your faction's name, your members' kills, and Homestead.** While you lead a faction, its name
stands in for "Your faction" wherever the game names a faction from a script, the inventory's card
among them. With G.A.M.M.A.'s NPC Loot Claim, a member's kill is yours to loot, as a companion's
is. With Homestead 1.3.4 or later, Homestead takes your faction for yours: raids on your
settlements come from its enemies, Homestead saves a member's old faction and never yours, and a
member never moves on from your camp. TALKER, the AI dialogue mod, names your members' faction too.

**What it saves, and removing it.** Three keys in your save: each pair's change from where the game
started it, with the war log; your faction's roster, with your residents' loyalty; and the ceasefires
with beaten outposts. No character in a save is ever in your faction: just before each save,
everyone is put back in their old faction in the save itself, and gets your faction back as you play
on. Anyone another mod put in your faction is saved in your old one too, and Homestead's camp records
get your old faction in place of it.

So removing the mod is safe: a save loads with every faction's relations as the game had them and
everyone in their old faction. The one step first is for your faction's patches, which are items: a
save that holds one can't load without the mod, so set MCM's "Remove your faction's patches" and save
before you remove it.

**Census.** Once a game day, and once after each load, it counts every faction's squads and
fighters by tier, rank and level, which faction holds each smart terrain and which are contested,
and the relations between the factions and toward you. With its log on, each census is one line
in `fotz_census.jsonl` in the game's appdata folder (`<Anomaly>\appdata`). At 5 MB the log becomes
`fotz_census.old.jsonl`, in the place of the one before, and a new one is started, so the two take
about 10 MB at most. `_tools/census_report.py` reads both and prints the latest census and each day's changes:

```
python _tools/census_report.py "<Anomaly>\appdata\fotz_census.jsonl"
```

## For other mods

The territory steer only weighs squads the game routes itself, so squads a mod directs (by a
scripted target or its own `get_script_target`) are never touched. A mod that holds squads without
one, such as a garrison kept at its post by its stay time, can claim them, and the steer leaves them
alone:

```lua
if fotz_territory and fotz_territory.add_owner then
    fotz_territory.add_owner("my_mod", function(squad) return my_mod.holds(squad.id) end)
end
```

Squads claimed in AlifePlus's owner registry (`ap_api.register_owner`), the squads Homestead
holds, and Capture the Zone's campaign squads are left alone too.

**Hooks.** `fotz_api.script` lets a mod hear what the factions do and weigh in: callbacks when
ground changes hands, a front tips or a war, truce or alliance starts or ends; reads of who holds
what, the fronts and where each pair stands; grievances between factions; and places of interest
that count for more. [docs/HOOKS.md](docs/HOOKS.md) has all of it.

## Install

With Claude Code, see [INSTALL-WITH-CLAUDE.md](INSTALL-WITH-CLAUDE.md). By hand: put the `gamedata`
folder in a new MO2 mod and enable it anywhere in the list. It ships only files of its own (each
has `fotz` in its name), so its position doesn't matter. Uninstall by disabling it, after taking
your faction's patches out of the game (above).

It's in English, Russian and Brazilian Portuguese, and follows the game's language: Portuguese
comes with GAMMA's Brazilian Portuguese pack.

## Development

- `_tools/build.py` writes the translated string tables, compiles every script under LuaJIT 2.0, runs
  the tests, and installs into an MO2 mods folder (`--check` only checks).
- The tests run each script under LuaJIT 2.0 against stand-ins for the game and the other mods:

  | Test | What it runs |
  |---|---|
  | `test_census.py` | the census, against a made-up alife |
  | `test_politics.py` | the politics engine: wars, truces, alliances, saves and stand-downs |
  | `test_faction.py` | your faction: founding, saves (byte-level packets), loads, disguise and disbanding |
  | `test_tab.py` | what the Factions page shows, on top of the real politics engine, and the ways in |
  | `test_territory.py` | the territory steer, your footprint and what others' ground costs |
  | `test_map.py` | the fighting on the PDA map |
  | `test_patch.py` | your faction's patch and the traders' dialog |
  | `test_loyalty.py` | settler loyalty, against Homestead's camps |
  | `test_outposts.py` | beaten outposts, against Homestead's garrisons |
  | `test_perks.py` | the faction perks |
  | `test_bridges.py` | your faction's name, members' kills, Homestead's hooks, Tagged Patches and TALKER |
  | `test_api.py` | the hooks for other mods |
  | `test_text.py` | the translated tables' build |

- `_tools/mutants.py` runs each test against broken copies of what it tests (691 so far); every
  one must fail.
- `_tools/make_tile.py` and `_tools/make_art.py` draw the mod's own art: the launcher tile, the
  page's lines, your faction's placeholder patch, and the templates in `docs/custom-patch/`.
  `_tools/make_patch.py` makes a player's own patch from one picture
  ([docs/CUSTOM-PATCH.md](docs/CUSTOM-PATCH.md)).
- `_tools/release.py` packages a release: `build/FactionsOfTheZone-<version>.zip`, after
  `build.py --check` passes and only once CHANGELOG.md has a section for the version.
- Translations live in `_tools/lang/`, keyed by string id: `ru.po` (Russian, `text/rus/`) and
  `pt.po` (Brazilian Portuguese, `text/ptb/`, the language GAMMA's Portuguese pack sets). A
  Portuguese string not yet translated shows in English; a Russian one stops the build.

## Credits

- Capture the Zone, by Queen Jadwiga: its design shaped Factions' territory, and Factions leaves
  its campaign squads alone. Any code taken from it is used with her blessing and credited where
  it's used.
- cuph0332: the Brazilian Portuguese translation.

## License

MIT. By Devin Horowitz.
