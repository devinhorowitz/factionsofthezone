# Design

Factions of the Zone makes the Zone's factions living powers. They hold ground, grow or bleed,
make war and truces, and talk about it on the PDA. The player can stand with one, broker between
them, or stay out of it. It is built for G.A.M.M.A. (Anomaly 1.5.3 with Modded Exes, LuaJIT
2.0.4), next to Seasons of the Zone and Arsenal.

**Why.** Today the player is a loner tied to one faction and bound to whatever alliances that
faction has. Factions of the Zone fills that gap: make a faction of your own, with a Homestead
settlement as its base; recruit settlers who may, as their loyalty grows, join it; build your own
alliances; and face rival factions that compete with the Zone's own. That also gives warfare
mods, Warfare mode or Capture the Zone, a reason to fight.

**Where it started.** On the G.A.M.M.A. Discord on 2026-10-26, Pikapika asked how close G.A.M.M.A.
was to a mod that lets you start your own faction: in Fallout 4 he ran a mercenary company,
recruiting everyone he could, giving them jobs, helping one faction and hurting another, and
"homestead is like first step of making your own faction". The idea went to Homestead's author the
same hour, and this mod is its faction half.

**The rule every feature answers to** (the user, 2026-11-07): Factions is a synergistic loop. It
doesn't break the game, doesn't let you cheat it, and doesn't turn it upside down with chaos; it
makes the Zone more responsive to your decisions and to how you progress, and rewards choice,
precision and care with a deeper, reasoned world that works more like a simulation than random
squads spawning with a chance to meet. The world gradually reflects your choices. So every effect
is small, earned and gradual; every benefit has a cost in the same currency (perks bring your
footprint, section 9); and everything comes from the game's own systems, nudged, never replaced.

This is the design, not a manual (that's the [README](../README.md)). "Your faction" and the
numbered sections 1 to 4 and 7 to 9 describe what's built, with the version it came in, except
where they say it's a plan or still to come. Section 5 mixes what's built with ideas for each
partner, and "Later" is all ideas.

## Decisions (2026-10-31)

- **1.0 covers politics and territory.** Relations, dated wars and truces, news, and a light
  steer of squads toward the ground a faction is winning.
- **Saves: its own keys, rebuilt on load.** Faction-to-faction relations come from a short history
  the mod saves under its own key and reapplies on every load. Uninstalled, the factions return to
  the configured relations at the next load. The player's goodwill, which the engine saves itself,
  changes only through the player's deeds, and those changes stay.
- **Homestead is an optional partner.** Everything works without it. With it, Factions reads its
  outposts and settlers, and changes Homestead only through public hooks.
- **Faithful caps.** The base game's fixed factions and lore pairs stay fixed, every other pair
  has caps, set in the config (`[caps]` in `plugins\fotz_politics.ltx`).
- **The player's own faction came next,** ahead of the territory steer: it's why the mod exists.
  It is one faction among many, of the player's making, competing for members. A prototype
  settled that it's a declared engine community, not a script-only allegiance (see "Your faction").

## Engine facts it rests on

Seen on this install, or read in source and marked so.

- **The relation matrix isn't saved.** `set_community_relation` changes a cached table that every
  level load resets from the configs (source: Anomaly Development Reference, FAC-02). The base
  game's dynamic relations reapply theirs from pstor in `on_game_load`. So relations that follow
  from history must be reapplied after every load and level change.
- **Goodwill is saved.** Each character's goodwill toward a community is in the engine's own
  save (FAC-02).
- **A community must be declared.** `set_character_community` with a community the configs don't
  list reaches assertions (source: FAC-03), and the setter changes neither goodwill, the matrix,
  squad membership nor smart assignment. Communities are the matrix in
  `configs/creatures/game_relations.ltx`, which G.A.M.M.A. Economy ships as a whole file here.
- **A new faction can be declared by DLTX, and it works** (seen 2026-10-31, a prototype):
  - append the faction and its `actor_` twin to `[game_relations] communities`, and give each a
    row in `[communities_relations]` and `[communities_sympathy]`. Every community needs a row,
    but a short row is padded with 0 (neutral), so no other mod's rows need touching and two
    faction mods can coexist;
  - an NPC moved into it stays a member through a save and load, and the player can join it as
    its `actor_` twin;
  - team numbers must stay under 64 (the engine's `max_team_count`, checked only in debug
    builds). Stalker factions use 0-31 and mutants 39-68, so 32-38 are free; another faction mod
    already uses 32 and 33.
- **Removing a declared faction bricks saves that hold members.** Loading such a save without the
  declaration is a fatal error ("item by index not found in section game_relations"; seen
  2026-10-31).
- **But membership can be kept out of every save** (seen 2026-10-31). `save_state` runs before the
  engine writes objects, and a server object's saved faction is 4 bytes in its state packet: after
  the 2-byte header come money (u32), specific character (stringZ), trader flags (s32) and profile
  (stringZ), then the community index (s32). Editing only those bytes, for online, offline and dead
  members alike, puts every member back in their old faction in the save without touching the
  live NPC. A save made that way loads with the declaration removed.
- **Never set a dead NPC's faction.** `set_character_community` on a corpse corrupted the heap; pass
  an NPC's own `squad()` and `group()`, not 0 and 0.
- **No script changes an offline NPC's faction**: the server object only has a getter. The state
  packet edit is the only way.
- **Squads leave without dying.** Homestead, ZCP and others remove squads with `alife_release`, so
  no death callback fires. Strength is counted by census, not by deaths.
- **A smart's `faction` field is set only while it is online.** Offline, who holds a smart has to
  come from the squads there.
- **A squad's `current_action` isn't saved.** After a load it is nil until the squad's next
  update, and offline squads update rarely, so "has it arrived" comes from the smart's arrival
  test (game vertex or distance), not from the squad's action. Seen on the first in-game census:
  read by `current_action`, 6 smarts were held 30 s after a load.
- **Squads can't target squads.** Steer by a smart's name.
- **ZCP owns the squad scripts.** In G.A.M.M.A., `sim_board`, `sim_squad_scripted`,
  `smart_terrain` and `faction_expansions` come from G.A.M.M.A. ZCP 1.4 Balanced Spawns. Factions
  wraps functions there; it never ships those files.
- **The base game's dynamic relations are off** here and by default
  (`alife/general/dynamic_relations`).

## 1. The census (0.1.0)

Once a game day, and once after each load, it counts what the alife holds and writes one JSON
line to `fotz_census.jsonl` in the game's appdata folder. It only reads. At 5 MB (`MAX_BYTES`) the
log is put aside as `fotz_census.old.jsonl`, over the one before, and a new one is started.

- Each faction's squads and fighters, by tier (the squad section's novice/advanced/veteran), by
  rank and by level, and its story squads.
- Who holds each smart: the faction with the most fighters in squads assigned to the smart that
  have arrived, by the smart's own arrival test (`am_i_reached`). A smart is contested while two
  hostile factions are there at once. Mutants hold nothing.
- The full relation matrix of the 12 player factions, their goodwill toward the player, and their
  relation to the player's community.
- How long it took.

`_tools/census_report.py` prints the latest census and each day's changes: squads and fighters
gained or lost, smarts that changed hands, relations that moved. The point is to learn what
G.A.M.M.A.'s world does on its own before anything changes it. The census is also the politics
engine's input: strength and territory are its counts.

## Your faction (0.3.0, first part)

`fotz_faction.script`, declared in `configs/mod_system_fotz_faction.ltx` (`fotz_own`, team 36, and
its player twin `actor_fotz_own`, team 37).

- **Founding** (MCM, per save): it starts with every relation of the faction you came from (both
  directions, for the faction and its player twin), and it and its twin are friends (2000). You
  lead it from your old faction, keeping its traders, tasks and dialogs. "You join it" (MCM, off
  unless chosen) puts you in the player twin instead, so your own relations follow your
  faction's as politics moves them. G.A.M.M.A. doesn't know that faction (see "Compatibility to
  watch"), which is why it isn't the default. While you're disguised in another faction's suit,
  you're left alone. "Your old faction" is the game's own record of it
  (`get_actor_true_community()`), so the game's faction change (joining Freedom, say) moves it:
  "You join it" then switches you from the new one, and a save or disbanding puts you back in it
  (0.5.0; before, it kept to the faction you founded from). After that change your members treat
  you as at founding: the player row you're on gets your old faction's own row's values, a row you
  leave gets its founding values back, the founding record is untouched, and politics never moves
  these cells (before, they took your old faction's view of your new one and could turn hostile).
- **In politics** (`fotz_politics`): your faction is a side like any other. It and every faction
  whose relations change make a pair, starting from its founding relations rather than the
  config's; the cells moved are its own rows and its player twin's, never its members' relation to
  you. Its members' kills count for it, and so do yours while you lead it (at the player's half
  weight), instead of for your old faction. Wars, truces and alliances follow as for any pair, in
  its own name, with the default news icon. Two factions both at war with yours grow closer. A
  disbanded faction's drift, pressure and events are dropped, and a new one (each faction has an
  id) starts from its own founding.
- **Members:** your companions join, with their own squad and group, and leave when they stop
  being companions. A member who comes online is given the faction on the next update, never
  inside net spawn, and only if their id still names them: profile and name (ids are reused after
  release; a name Homestead changes is taken up, unless the id named no one or someone else in
  between). Each update and before each save, each member's server object is looked at: a death no
  callback brought (an anomaly, a fall, a blast) marks them dead, as the server's squad callback
  (`squad_on_npc_death`) does for offline combat. A member whose object is gone isn't marked dead,
  so Homestead's re-created settler can still be relinked; the perks and the footprint skip them.
- **No save holds it.** Before each save every member, online, offline or dead, is set back to
  their old faction in their state packet, and you to yours; the dead are then dropped from the
  roster. You, the online members and every member's server object (which the game reads for
  A-Life, offline combat and kill credit) are back in it on the next update, and on the first
  update after each load or level change (before, offline members stayed in their old faction until
  they came online). A fallen member's body still drops your patch after a save: the save keeps the
  fallen (`F.fallen`) until their bodies are searched or gone, and `fotz_patch` wraps
  `death_manager.create_release_item` so that body's old patch becomes yours for that one call.
  Removing the mod needs no step: tested by founding, saving and loading with Factions disabled. A
  save with a faction, loaded where the faction isn't declared (a broken install), keeps it aside
  as saved, and politics keeps its state for it: nothing names an undeclared community, which the
  engine asserts on.
- **Others in it.** Other mods can spread the faction: Homestead caches each settler's faction
  when it recruits them and gives its camp traders the camp's dominant one, so a companion who
  joined and was then recruited would put `fotz_own` in Homestead's save and onto its traders,
  and Homestead would set it again after Factions is gone (a crash: the faction is undeclared). So
  anyone in the faction who isn't a member is saved in your old faction too (their live faction is
  left alone), and the tables other mods save (`PARTNERS`: Homestead's camps, rival camps,
  expeditions, convoys and retaliation timers) get the old faction in place of ours: a settler's
  own faction where it's known, on each update, at the save and at load. Only a game that has had
  a faction pays for this; the save's sweep reads every object once.
- **Disbanding** (MCM) returns everyone at once: the living and online live, the rest in their
  state packet.
- **Settlers** of your Homestead camps who join as their loyalty grows, and leave when it falls:
  section 7 (0.5.0).

## 2. The politics engine (0.2.0)

`fotz_politics.script`, tuned by `configs/plugins/fotz_politics.ltx`.

- **Pressure per pair.** Kills between two factions (online through `npc_on_death_callback`,
  offline by listening in on `game_relations.offline_npc_on_death`), weighted by the victim's rank;
  the player's kills count half, for the player's own faction, or for the one they lead (see "Your
  faction"). From each day's census: smarts one
  faction took from the other since the day before, and fronts, the smarts both are fighting
  over. And a third faction both are at war with pushes two factions together.
- **Paced, not per death** (after Warfare Alife Overhaul 1.6): pressure waits per pair and moves
  the relation once a game day, within a daily budget, and what has built up fades back toward the
  start by a tenth a day, except in a war, which only a truce ends. Changed relations stay inside
  ±4750, since the base game's `change_faction_relations` resets a pair at ±5000 to 0 half the
  time.
- **Events.** A war when a pair crosses -1000, an alliance at 1000; each is dated. A war has a
  cause, the biggest of recent kills, ground, fronts, your members' settling (section 9) and other
  mods' grievances (section 5), with where it happened, and a voice, the side that bled most (for
  settling, the side whose ground it is). A war ends in a truce once the pair has two quiet days,
  or after two weeks; the truce holds the line above -1000 for five days and halves new grievances
  (after DFRC's ceasefires that wait for the fighting to stop). An alliance lapses when nothing
  holds it up.
- **What's saved:** `m_data.fotz`, keyed by faction and smart names: each pair's drift from where
  the game started it, the pressure waiting, the events in force, recent grievances and a history
  of the last 50 events, and each cell's last value and the drift it carried. Relations are rebuilt
  from the drift on every load (see the save, below).
- **Pairs that start at war stay at war.** In G.A.M.M.A., 7 of the 16 changeable pairs start at
  -2000 (among them Duty–Mercenaries and Clear Sky–Military); they can be pushed further but a
  peace between them is later work. Wars can be declared among the other 9, which start neutral.
- **Lore guardrails:**
  - Monolith, Sin, ISG, Renegades, traders, mutants and Zombified never change, as in the base
    game's dynamic relations.
  - The base game's 12 fixed lore pairs stay fixed, among them Duty–Freedom, Army–Loners and
    Bandits–Duty.
  - Your faction keeps your old faction's fixed relations (0.5.1, `fotz_politics.fixed_for_own`):
    no pair of its own with a faction your old one has a fixed pair with, and none at all when your
    old faction is one that never changes. Before, a Loner's faction had a pair with the Bandits,
    and two days without fighting ended their war in a truce at -600; with "You join it" on, the
    Bandits then held fire at you (Blazko, Discord, 2026-11-02). What a 0.5.0 save kept for such a
    pair is dropped at the load, so it's back at its founding value.
  - Every other pair moves at most -3000 to +2500 from its start; a pair can have its own caps.
  - Story characters and quest factions are left alone: nothing here touches a character.
  - **Open: hubs.** A war with a hub's faction (the Loners at the Skadovsk, Duty at the Bar) brings
    fights there: vanilla targeting lets enemies go for a base between 3 and 6 am, and AlifePlus
    once sent hostile squads to the Skadovsk to trade and heal (its #17). Watch hub smarts in the
    census before deciding whether a declared war should spare them.
- **One system changes relations.** While the base game's dynamic relations, Fluid Relations
  (which replaces `game_relations.script`), Dynamic Faction Relations Customizer, or Warfare mode
  (with Warfare Alife Overhaul's relation pacing) run, Factions writes the game's relations back
  and stops counting. Each of them saves and reapplies relations itself. Killing Friends Reduces
  Goodwill changes the player's goodwill, not the matrix, and can run beside it.
- **A cell's start, and others' changes** (fixed in the 2026-10-31 sweep).
  - The base game keeps the relations other scripts save (`game_relations.save_relation`, in the
    actor's pstor) and puts them back at every load. Banjaji's disguise saves copies of live cells,
    Factions' drift and all; reading the start live after a load counted that drift twice, more on
    every load, and the copy outlived the mod.
  - So each cell's last value and the drift it carried are saved. At a load, a cell that holds that
    value (the base game put back a copy) has its start from the save; any other value is the start
    (the engine's reset, or a value another script saved).
  - What else sets a cell is noticed at each apply and before each save. On the pair's own rows (A
    to B, B to A, as a story ceasefire writes them): the pair starts over from the values it has
    now, its drift, pressure and event ended (a war ended so goes in the war log, without news), so
    Factions never fights the change or drifts the pair past it. On a player row only (a disguise):
    the row's start moves with the change, so the other script's value holds; when the script puts
    back what Factions had there (the disguise taken off), the row is Factions' again.
  - Before each save, a value in that store that is Factions' own (what it wrote, or what a script
    put back on a row it had held) goes back to the cell's start, so removing the mod leaves the
    game's values. Seen in game (run 13): a disguise put on and off across a drift change, a save, a
    load with and without Factions.
- **Later:** strength and supply per faction, emissions, the season, the player's deeds beyond
  kills, and the rest of the event deck (after Zone Frontline): a coalition against the strongest,
  incidents, trade, betrayal, ultimatums, prisoner exchanges.

## 3. Territory

**Built (0.4.0): `fotz_territory.script`.**

- **The hook:** `simulation_board:get_squad_target` asks each target for its score
  (`se:evaluate_prior`), which a smart resolves at call time to
  `simulation_objects.evaluate_prior`. G.A.M.M.A. Economy's `target_prior.script` replaces both
  as it loads. `axr_main` loads every script before it calls any `on_game_start`, so Factions
  wraps G.A.M.M.A.'s version from its own `on_game_start`.
- **The weight:** for a smart held by a faction the squad's own is at war with (the game's
  enmity, -1000 or below, read live at each census), its score is
  multiplied by `1 + k * (2 * share - 1)`, where `share` is the squad's faction's share of the
  two factions' fighters on that level (the census's per-level counts). It's kept within `lo` and
  `hi` (`[territory]` in `plugins\fotz_politics.ltx`: 0.5, 0.6, 1.5; three to one gives 1.25,
  one to three 0.75). A score of 0 stays 0. A truce lifts a pair out of enmity, so it doesn't
  steer; your own faction has no squads to steer.
- **Your faction's footprint** (0.6.0, section 9): on top of the weight, squads hostile to your
  members are drawn to the levels where your members are (`FOOT`, by faction and level).
- **Fronts only:** a level both sides have fighters on. Deep in enemy country, with none of its
  own on the level, a faction's squads choose as the game would. Seen in game: weighing every
  level put most entries at the 0.6 floor (Duty toward Limansk, the Swamp base, the CNPP) and
  lowered 8% of all scores; fronts only weighs 349 smarts and changes 3.7% (422 raised, 756
  lowered in a minute of play, of 31,493).
- **Cost, measured in game:** 2.55 us a score unwrapped, 2.75 us wrapped, on a real smart and
  squad; about 525 scores a second in play, so about 0.1 ms a second.
- **Why enmity, not politics' wars:** G.A.M.M.A. starts 7 of the 16 changeable pairs at -2000
  (Duty and the Mercenaries among them). They never cross -1000, so politics never declares a war
  between them, though they are at war. Seen in game: Duty and the Mercenaries reached -1084 with
  no war event, and a steer on events weighed nothing. A war politics declares holds its pair
  below the line, so enmity covers it.
- **The table** (faction, then smart id, then weight) is rebuilt from each census and the
  relations then in force. A score looks up two tables; a squad with nothing weighed for it costs
  no more than that.
- **Left alone:** story squads, squads with a scripted target, the player's companions, and
  Homestead's outpost garrisons (`stalker_camp_builder.rival_camps[*].squad_id`).
- **Other mods' squads.** The steer only sees a squad the game routes itself: `sim_squad_scripted`
  (G.A.M.M.A.'s is ZCP 1.4 Balanced Spawns') asks the board for targets only in `generic_update`,
  when the squad has no script target (a scripted target, `random_targets`, a target condlist, a
  hostage, a companion, or a mod's own `get_script_target`) and isn't locked (`__lock`). So:
  - AlifePlus directs its squads by `scripted_target` or, for chases, its `get_script_target`
    hook, and never calls the board's scoring; a squad it releases goes back to the game.
  - ZHOPA directs its managed squads through its `get_script_target` hook. It calls
    `evaluate_prior` only to test a score above 0, which the steer never changes.
  - A mod can hold squads without a script target: a garrison kept at its post by
    `current_action` and `stay_time`, which asks the board again once its stay runs out. For
    these, `fotz_territory.add_owner(name, fn)` (and `remove_owner`) lets the mod claim them; so
    does AlifePlus's owner registry (`ap_api.get_owner`). Homestead's `is_held_squad` (its
    camps' garrisons, reinforcements and convoys) and Capture the Zone's `ctz_campaign_owned`
    mark are read directly. A claim that fails counts as a claim, logged once.
- **The switch:** MCM's "Squads lean toward winning fronts", and Warfare mode, which runs the
  squads itself (politics' own switch doesn't matter: enmity exists without it). Off, the
  original is put back if Factions' wrapper is still the one in place. If another mod wrapped
  over it, it stays and passes everything through, and turning the steer back on doesn't wrap
  again (that would weigh twice, or recurse). Nothing is saved.
- **Each census logs** its fronts, how many smarts are weighed for how many factions, and how
  many scores it raised and lowered since the last.
- **The fronts** (`fotz_territory.FRONTS`, from each census): every level two census factions at
  war (enmity either way) both have fighters on, each pair once, the biggest first. A side with
  two thirds of the fighters on one has the upper hand (`leader`). The Factions page and the
  map say from them where the fighting is (`fotz_tab.fights`).
- **Upper-hand news:** where a side has newly taken the upper hand on a front (from the other
  side, or from close) since the last census, it says so, at news level "all": only a front that
  was there at the last census (fronts come and go as squads move), with at least `FRONT_MIN`
  (10) fighters, and at most `NEWS_PER_DAY` (2), the biggest first. Who had the upper hand where
  is kept in memory only, so the first census after a load sets it and says nothing. An error
  there is logged and the steer is rebuilt anyway.
- **The fronts on the PDA map** (`fotz_map.script`, spot types from `modxml_fotz_map.script`,
  label layout `ui_fotz_map.xml`; MCM "Fronts on the PDA map", on by default):
  - One marker per level the page names a fight on (`fotz_tab.fights`: fronts of `FRONT_MIN`
    fighters or more and `SIDE_MIN` (3) a side; seen in game, many fronts were a big force and
    one or two stragglers, "Monolith 37, Freedom 1", which aren't fights). The game's attack-base
    ring (`ui_pda2_attack_base2`), red where the fight is your side's, amber elsewhere. A label
    under it names the fight's two main sides ("Bandits vs Ecologists"); hovering it gives the
    page's sentence for the level and the factions there hostile to you (-1000 or below), the most
    fighters first, every one of them. No counts: the 2026-11-01 play test found them
    hard to read, a list of numbers to compare.
  - It sits at a smart where the fight's two main sides meet: one either side holds that the
    census found contested, else one the side behind holds (where an attack would go), else one
    the side ahead holds. A level where neither holds a smart gets no marker.
  - Rebuilt at each census, from territory's `on_census`. A marker that hasn't changed is left
    alone; one that changed, or that another mod removed, is taken off and put back, so a label
    is only ever made on a marker just added and no stale widget is touched.
  - Never saved: `map_add_object_spot`, not `_ser`. Capture the Zone's notes record that its
    custom spot types, saved, were its strongest load-crash suspect: a save holding a spot whose
    type is gone can't load. Factions' markers come off as a game unloads and with the switch.
  - The label needs Modded Exes' `map_get_object_spot_static`; without it, or without a widget,
    the marker and its hint still show. mmmint's PDA Map Location Labels has no hook to feed, so
    Factions draws its own, on its own spot types, beside that mod's labels.

**The plan it came from:**

- **Control per level** comes from the census: smarts held per faction, contested smarts, and
  fighters on the level.
- **A light steer, a bias and not a command:** squads of a faction at war lean toward contested
  and enemy smarts on fronts it is winning, and away from fronts it is losing. The hook is the
  smart's score in the target choice (`evaluate_prior`, which `simulation_board:get_squad_target`
  ranks), with a bounded multiplier (ZHOPA clamps its own to 0.35-1.5). Factions never sets a
  squad's `scripted_target`; AlifePlus, ZHOPA, P.O.L.I.C.Y and Pathfinder all do, and two
  commanders fight. It never touches story squads, squads with a script target, squads another
  mod owns (AlifePlus's `ap_api.get_owner`, ZHOPA's managed squads, a mod's own mark), or
  Homestead's garrisons.
- **No spawn rows.** AlifePlus writes `respawn_params` and `last_respawn_update` on smarts,
  AlifeBalance and ZCP gate on the latter; Factions leaves them alone.
- **Uninstall-safe wrappers** (after ZHOPA): one switch unwinds every callback and wrapper, and
  a wrapper is put back only if it is still ours.
- **Fronts** show up as news, on the Factions tab and on the map (built: its own markers, since
  mmmint's PDA Map Location Labels has no hook).
- **Spawns** follow later and carefully: ZCP and Squad Filler own them in G.A.M.M.A.

## 4. PDA and news

- **The Factions tab (0.3.0):** `fotz_tab.script` registers it a second into play (Modded Exes'
  `pda_dynamic_tabs`); `ui_fotz_tab.script` and `configs/ui/ui_fotz_tab.xml` draw it.
  - **Three ways in, the player's choice:** its own PDA tab, Mod App Creator's tile
    (`z_fotz_mac`, with a parked section `eptFactions` added by DXML in `modxml_fotz_tab`, which
    MAC routes to the page; Back on the page returns to the launcher), or an MCM key that opens
    it flat, sharp in the 3D PDA, closing on Escape, the key, or a load. MAC is optional: without
    it the page has its tab; with it, the tile, unless MCM's "Its own PDA tab" (there only with
    MAC) asks for the tab (`fotz_tab.wants_tab`, `sync`, as Arsenal and Seasons do). The key works
    either way.

  What it shows, all built as text by `fotz_tab.page()`, in words. The numbers are the PDA's
  own Relations tab's, and a button on the page goes there (`fotz_tab.to_relations`; from the
  PDA only: flat, there's no PDA to switch). The 2026-11-01 play test found the page's numbers
  repeated that tab, and the unchangeable ones crowded the list.
  - your side: the faction you lead (its name, founding, old faction, members) or, without one,
    your own, with that faction's icon; and whether politics is in charge or why not;
  - a row for each faction whose relation with your side can change: its standing in words and
    colors (an event in force first, then the game's lines at -1000 and 1000), the war, truce or
    alliance holding it, with its date, which way politics' last day moved it (the game's small
    arrows, green up, red down, and "getting better" or "getting worse"; politics keeps each
    pair's last move in `S.trend`), and its leader (the game's `faction_profile.ltx` through
    `faction_expansions`, marked dead once he is or is gone; a trader's server object has no
    `alive()` and counts as living);
  - the factions that never change with your side (fixed pairs and factions), a line for each
    standing, permanent enemies first: "Permanent enemies: Monolith, Renegades, Sin and UNISG.";
  - four subpages under the header (`fotz_tab.SUBPAGES`), the last one chosen kept until the next
    load. Each lists everything it has, in a scroll view when it runs past the page, and no list
    ends in "and N more", on the page or in the map's hints (the user's direction, 2026-11-07):
    - Relations: the rows and the fixed lines above, then the perks, the footprint and the strain
      where you are, each a sentence of its own placed by its real height;
    - Fighting: where the fighting is (`fotz_tab.fights`, from territory's fronts at the last
      census), a sentence a level, about your side when it fights there, else the level's
      strongest side, against every enemy it faces there, with a verdict from the share the
      stronger has of it and its biggest enemy (in control from 0.8, winning from two thirds, ahead
      from 0.55, else evenly matched, which names only those two), your side named as yours ("your
      Duty"), your side's levels first, then the most fighters;
    - Members (only while you lead a faction; its button says how many are asking): every join
      request with Accept and Decline, every member, near, away or dead, then the residents
      nearest to asking;
    - War log: all of politics' history, newest first.
  - While politics stands down, the rows band by the relation alone, with no event or trend.
  - Laid out as Seasons' and Arsenal's pages are (`ui_fotz_tab.xml`): a chamfered frame with its
    corners open, a header with a rule under it (your side's icon, name and line; Back at its
    right), the subpage buttons, the subpage's scroll view, and a footer under a rule (politics'
    state, the button to the PDA's Relations tab, the credit). The lines are one white pixel of
    this mod's, stretched and tinted, as Seasons draws its own; amber headings in letterica18.
  - Reset relations is a one-time switch in MCM, "Reset relations to a new game's" (`fotz_tab`,
    `fotz_politics.restore`), under a warning on MCM's page: every pair back where it started (a
    new game's relations unless a story event or another mod moved a cell; your faction's founding
    ones), events ended, a line in the log, and it can't be undone. It acts only in a loaded game;
    set from the main menu, the next load clears it without resetting. It left the page on the
    user's word (2026-11-07).

  Still to come: Clear Sky's per-side strength as a bar. The vanilla Relations tab stays.
- **Your faction's patch** (`fotz_patch.script`, `mod_system_fotz_patch.ltx`): `fotz_own_patch`,
  a child of the game's `csky_patch`, named for your faction's community so the base game's
  `death_manager` drops one from a fallen member. Its art is one file,
  `textures\ui\fotz_your_faction.dds` (`_tools/make_art.py`), 100x100: the icon is 2x2 cells of
  the 50 px grid at scale 2, as the HD faction patches have theirs, and the same square is the
  page's emblem for your faction (`fotz_your_faction`). A player replaces that file to make the
  faction theirs. Wearable Devices' bracer draws a patch put on it from the item's `wd_bracer_patch`
  (Clear Sky's, inherited from `csky_patch`, until this names its own): `fotz\fotz_bracer_patch`,
  the same patch at 512x512 with mipmaps, placed and tilted as WD's own patch textures are.
  Sidorovich and each faction's own traders at the bases its players start from sell them in a
  dialog, so a player from any faction can buy them (the Renegades, who have no trader, from the
  Bandits'). `modxml_fotz_patch` puts it in the game's dialogs and in those traders' talk alone,
  as their dialog lists are built: one, five, ten or twenty at the
  item's cost each, offered only when you can pay, as often as you like. An item stays in a save,
  unlike the faction, so MCM's "Remove your faction's patches" releases every one in the alife
  before the mod goes.
- **The plan it came from:** relations with trend arrows, territory, the war log, leaders, and the
  player's standing.
  - The model is Clear Sky's faction-war page: each side's members, strength and leader.
  - Register it from an actor callback, never during a load (a registration during a load
    crashed in testing).
  - The war log keeps strategic events only (wars, truces, alliances, ground lost and taken), not
    every message.
  - A way back mid-save (MCM's "Reset relations to a new game's" since 2026-11-07): clearing the
    drift puts every pair back where the game started it. Six players asked for a way back without
    a new game.
- **Art by reference only.** The tab points at textures the game already has: the faction icon
  atlas (`ui_mm_faction_<faction>`, 64 px, with inactive variants), leader portraits and the news
  icons. HD packs that replace them (HD Faction Patches, BBFI) show through, and Factions ships no
  art of others: almost no art addon on ModDB grants reuse. The pictures it ships are its own,
  drawn in code: the MAC tile, a banner (`_tools/make_tile.py`), and your faction's placeholder
  patch and the page's lines (`_tools/make_art.py`). A tile borrowing the faction icon
  atlas would break under HD Faction Patches, which moves every icon in it.
- **News in the factions' own voices,** signed with the faction's name and its news icon, on the
  PDA only; the player plays nearly HUD-less. MCM sets how much. Never an internal id ("dolg",
  "killer") in a message.
- English and Russian, and Brazilian Portuguese by cuph0332. Russian is kept whole with every
  release; a Portuguese string not yet translated shows in English.

## 5. Partners

- **Homestead** (optional): rival outposts drawn from real strength and territory instead of fixed
  level lists, couriers and turf wars feeding the politics engine, and raids that follow the war.
  What a moving world breaks there (campmates forced friendly every 10 s, cached settler factions,
  turrets that follow the player's relations) is fixed through hooks we ask Homestead's author for,
  not by wrapping its file-local tables. Issue #378's follow-up asks for three: callbacks for
  settler events (built since: #391, below), a supported way to change a settler's community, and
  the prosperity data on the settler record. Since 501f2fe its outposts change hands on their own
  (with a 6-hour cooldown), and wiping a hostile garrison brings a retaliation camp 2 to 4 hours
  later; the census sees both as ground taken.
- **Homestead's custom factions.** Its author has said a coming update brings custom factions with
  an emblem-making GUI (Discord, 2026-10-28), starting from your current relations: the same idea
  as this mod's, from the same conversation. They should be one faction, not two (two declared
  player factions would fight over team ids, the player's faction and save safety): Factions
  keeps the declaration, the relations, the members and the save safety; Homestead keeps the
  flag, the emblem and the settlement, and reads the faction through a hook. Built that way:
  Homestead's #389 (1.3.4) is a `faction_provider` it asks for the player's faction
  (`get_player_faction`) and for the faction to keep in its save (`save_safe_faction`), and from
  1.4.0 its Settlement Flag shows your faction's patch art (`fotz_own_patch`'s
  `wd_bracer_patch`) while `fotz_faction.F` is set.
- **Bridges** (`fotz_bridges.script`, 0.5.1). Homestead's provider is set on the first update:
  your faction (`fotz_own`) while you lead one, so its raids pick your faction's enemies, and
  `fotz_faction.saved_faction` for its saves (a member's old faction; yours for you). Its #391
  callbacks: `homestead_on_before_settler_leave` keeps a member from moving on (`flags.keep`);
  registered only when Homestead has `send_settler_callback`, since registering a callback that
  doesn't exist logs an error. G.A.M.M.A.'s NPC Loot Claim (`grok_loot_claim`) claims a body an
  NPC killed unless a companion or a zombie did; a member's claim is dropped on the next update,
  after theirs is made, from the table as it is then (load and level changes replace it). Your
  faction's name stands in for the `fotz_own` and `actor_fotz_own` strings through a wrapper on
  `game.translate_string`, so every Lua page that names a community shows it
  (`ui_inventory.script` sets the card's faction that way); the engine's own pages don't.
- **Tagged Patches** (Utjan, 1.22; checked in run 26). It writes who a fallen stalker was and how
  they died on the patch they drop, for the factions in its `valid_community`, a file local. Your
  faction's patch joins that table on the first update, found through `is_patch`'s upvalues (and
  any wrapper's, three deep), so a fallen member's patch is tagged, and with "You join it" yours is
  your own.
- **TALKER** (danclave's AI dialogue mod; checked against its source, not in game). Its
  `infra/STALKER/factions.lua`, loaded by `require`, makes `get_faction_name` a global of `_G`
  that names only the factions in its own table and gives nil for the rest; its `game_adapter.lua`
  then concatenates the nil into a log line and stops on every member of ours (kam, TALKER's
  thread, 2026-12-01). On the first update, after TALKER's scripts have loaded, it's wrapped once:
  `fotz_own` and `actor_fotz_own` get `game.translate_string`'s answer (your faction's name, or
  "Your faction"), anything else goes to TALKER's. TALKER-Live passes the technical name on in that
  case and never stopped.
- **Hooks for other mods** (`fotz_api.script`, after 1.0.0): the one script other mods can rely on,
  versioned, its callbacks declared as it loads and each send in its own `pcall`. Callbacks for
  ground taken (every faction's, not only politics' pairs), front shifts, politics events and
  their reasons for ending, and each census; reads that hand out copies; grievances that wait in a
  pair's pressure as cause "incident" (kept in the save until the tick), and places of interest
  (`[places]`, weights 1 to 3) that weigh ground and fronts, lean the steer within its bounds and
  always make the news. Built first for charlies' Zone Civil War, whose all-war matrix leaves
  politics' events quiet: the reference is docs/HOOKS.md.
- **Seasons of the Zone:** winter shortages and quiet fronts, spring offensives, autumn supply
  runs, truces through emissions, ceasefires on the marked days (Apr 26, Dec 14). Its scheduler
  can switch Factions' options by date.
- **Arsenal:** a faction's supply could thin its traders' stock and its squads' gear.
- **Immersive Identification:** identifications could log "last seen" squads for the tab.
- **Candidates to ask:** PDA Map Location Labels and Faction Icons (mmmint) for a hook to show
  holders and fronts on the map; KUD Tactical Net (NPCs radio sightings, with an API) for front
  reports; Word of Mouth (NPCs say what they and the area are up to) for gossip about the war.

## 6. Capture the Zone

Queen-Jadwiga's Capture the Zone (CtZ) is a strategic campaign for Anomaly. Its repository is no
longer public (404 on 2026-10-31), and a search that day found no fork, mirror, archive snapshot
or ModDB page, and no player reports. What is known comes from the Anomaly Development Reference,
which studied Alpha 0.0.5j (commit `eba6660`, a Rostok/Army Warehouses prototype scenario). Its
author has since shared a newer build with us, and is glad for Factions to use its code, with
credit. The points below are about 0.0.5j.

- **What it does:** faction-owned forts at named smarts, campaign squads ("detachments") it marks
  with its own fields and pins to forts or sends on assaults, field and fort battles, a rouble
  economy per faction, and a War PDA with a War Ledger. Its state is one table,
  `m_data.ctz_state`.
- **What we take:**
  - Strength by snapshot, not by death callbacks. CtZ tells a squad that is gone (MISSING) from
    one with no one left (LOST), and waits a while before calling a missing squad lost.
  - Its own ownership model, kept apart from Warfare's.
  - Forts as named anchors, the war ledger, and per-faction stocks, for the politics engine and
    the tab.
- **What we avoid:**
  - Saved state keyed by object ids. CtZ rebinds detachments by numeric id with no check that the
    id still names the same squad, and ids are reused after release. Factions keys its state by
    faction and smart names.
  - World changes on load. CtZ's reconciliation absorbs ambient squads and suppresses others when
    a save loads. Factions' load only reapplies relations.
  - A schema nobody checks. CtZ stamps a save version but never reads it. Factions' key carries a
    version that the load migrates or refuses.
- **Living with it:** the territory steer leaves squads with CtZ's `ctz_campaign_owned` mark
  alone (0.4.0; its garrisons are held by stay time, not a script target), and its forts could
  feed the territory score.

Homestead, CtZ and Factions would all move squads; only one should steer a given squad, and a
squad another mod pinned is never steered.

## 7. Settler loyalty (0.5.0)

`fotz_loyalty.script`, tuned by the `[loyalty]` section of `configs/plugins/fotz_politics.ltx`.
With Homestead only, while you lead a faction, unless MCM's "Residents can join" is off.

- **The book.** Each resident of your camps has an entry in the faction's own record
  (`F.loyalty`), keyed by NPC id. It holds their loyalty, the tier, purchase and expedition last
  seen, a request waiting, a wait after Decline, and the oath. Residents are Homestead's
  `stalker_camp_builder.active_camps[hub].survivors`, re-read on each look, since load replaces
  the table. Disbanding drops the book with the faction. The record keeps its version, so an
  older save starts its book on its next census and an older build still loads a newer save.
- **Start:** 30, +10 from the faction you came from, +10 if your companion before, and +15 or -15
  as their faction stands with yours (friends at 1000, enemies at -1000).
- **The day** (the census's daily tick): +5 living there, +3 working (not idle, not following you),
  the camp's comfort (Homestead's `get_camp_morale`: +3 at 90, +2 at 70, -2 at 45 or less), -6
  enemies or +2 friends times (1 + tier / 3), -2 at two wars or more (the politics engine's own
  wars), +1 per sworn member in the camp, up to 3.
- **Events,** on each look (every 10 s): +10 a promotion step; +3 a weapon bought (`bought_tier`
  rising: Homestead clears it on re-creation, and it rises again with the next purchase); +2 an
  expedition back; -4 a campmate killed (a traveller between camps has no campmates). A raid beaten
  off is +6, +10 for its guards, when the raid's squad is gone or empty. Homestead also drops a
  raid, raiders alive, when you leave the level: that one doesn't count.
- **Homestead's callbacks** (#391, 1.3.4 and later): `homestead_on_settler_promoted`,
  `homestead_on_expedition_returned` and `homestead_on_raid_defended` count as Homestead sends
  them, so a raid begun and beaten between two looks counts too. Each brings the entry up to the
  record (the tier, the expedition, the look's raid watch), so the look counts nothing twice and
  still catches what a callback missed. A promotion can come with no NPC id (Homestead's lookup
  holds only settlers online): the entry is found by its record. Registered on the first update,
  only when Homestead has `send_settler_callback`. `homestead_on_settler_killed`: a death Homestead
  handles itself (a raider job gone wrong, Invincible off: no engine death, the record goes, the
  object is released) is a death, not a leave, and marks the member dead; with the engine's own
  death too, the first one counts.
- **Requests:** at 70 a resident asks (news), and the request waits; it's withdrawn under 60.
  Accept joins them (`fotz_faction.join_settler`: live, or offline by their saved faction).
  Decline costs 10 and three days. "Accept join requests" accepts each as it's made.
- **Members:** a settler member under 30 goes back to their own faction and stays a resident. A
  companion member who settles in your camp stays a member, as a settler; a settler member who
  leaves the camp but follows you stays, as a companion. Sworn for life: a Master (tier 3) at 100
  after 14 days as a member; their loyalty stays at 100.
- **Re-created settlers** (`restore_missing_settler`, the Invincible respawn) come back under a new
  id with the same record, sometimes another section. An entry whose id is gone is linked to a
  record of the same camp with the same name, and the membership follows (`fotz_faction.relink`).
  A member a save dropped meanwhile (their object was gone) joins again, oath and all; if they
  can't, the oath goes too.
- **A camp that falls** (its hub gone from `active_camps`; Homestead frees its residents with a
  squad each): residents are forgotten; sworn members stay; other members stay at a roll of their
  loyalty out of 100. A member who stays heads for a camp of yours with room, from Homestead's own
  `get_recruitable_camps` for our faction, with its territory and campmate checks: their squad
  gets as its scripted target, which the territory steer leaves alone, the smart nearest that
  camp's flag with no enemy of ours there (a mutant squad, or a faction at war with ours) up to
  300 m away, else the nearest. In run 20 a camp at a Renegade post had both members heading
  there shot on arrival. Online and within 25 m of the flag or 50 m of that smart, they move
  in through `recruit_npc_to_camp`, with no roll and no fee, and the squad is let go. A camp
  that turns them away, or falls meanwhile, is crossed off for the next. With none left, a
  sworn member waits in the Zone, still a member, and looks again each day; the others go back
  to their own faction. A sworn member an unhappy camp lets go (Homestead's desertion stamps
  `_last_abandon_time`; banishing doesn't) sets out the same way, that camp crossed off. However a
  trip ends (moving in or recruited by hand, leaving, waiting, turned away, disbanding, MCM off),
  the squad is let go of our smart, and only ours. An entry away from any camp whose member left,
  died or is someone else now (name and profile) is dropped. A member who moves in arrives as
  Homestead's new recruit: the fallen camp's record went with it, so a sworn Master arrives a
  novice, still sworn; keeping the rank needs a Homestead transfer hook (#380). Wars don't weigh on
  loyalty while politics stands down.

## 8. Rival outposts beaten (0.5.0)

`fotz_outposts.script`, tuned by the `[outposts]` section of `configs/plugins/fotz_politics.ltx`.
With Homestead only, unless MCM's "Beaten outposts can give up" is off. The user's idea
(2026-11-01): beating an opposing settlement runs a chance of defection or surrender, defection
less likely the higher the enemy's skill and surrender more likely the lower, and a surrender is
likely only a ceasefire until they turn hostile again.

- **Outposts** are Homestead's `stalker_camp_builder.rival_camps`, keyed `rival_camp_<chest id>`:
  a faction's garrison of up to five (`squad_id` and `extra_squad_ids`), held there; `status` is
  nil while it's held, "unoccupied" once no one is left. Read, never written.
- **Beaten:** every 5 s, each outpost of a faction at war with you (-1000 or worse toward you;
  never mutants or the Zombied) on your level and within 150 m of you counts its garrison alive.
  The most it has had while you're there is the fight's top; go farther than that and the fight
  is forgotten. Once someone has fallen, at 40% of the top or fewer (two of five), the last one
  standing always, the survivors roll once, by their average rank (novice 0 to legend 7).
- **The roll:** defection 30% for novices and 4 points less a rank (2% for legends); surrender
  50% and 7 less a rank (1%); otherwise they fight on, with no second roll in that fight.
- **Defection** needs your faction, settler loyalty on, and a camp of yours with room (Homestead's
  `get_recruitable_camps` for our faction); without them it's a surrender. Each survivor leaves
  the garrison's squad (Homestead's `release_npc_from_squad_and_smart`), joins your faction as a
  settler member (`fotz_faction.join_settler`), gets a squad of their own
  (`reassign_freed_settler_to_smart`) and starts the trip members take between camps
  (`fotz_loyalty.take_in`) at loyalty 50: their old faction pulls them 6 a day, so one who works
  in your camp holds on and an idle one drifts back. With no one left in the garrison, Homestead
  counts the outpost lost, and a hostile faction's retaliation camp follows, as when you wipe
  it.
- **Surrender** is a ceasefire, not a peace. Each survivor at war with you is set to the game's own
  neutral, as `sim_squad_scripted:set_squad_relation("neutral")` does: `force_set_goodwill(0)`,
  which takes the two community terms (their faction's goodwill toward you and its relation with
  yours) off the value it's given, so their personal goodwill and those terms come to 0 and only
  rank and reputation are left; the same between them and the companions following you, both ways.
  Run 21b set `old - attitude` instead, which counted the community terms twice and made a fighter
  a friend (+2412). It lasts 1 to 3 game days, then each personal goodwill goes back (given to
  `force_set_goodwill` with the community terms added, by the server objects' communities, which
  it reads: a companion member's is their old faction after the save's packet edit) and they're
  hostile again. Hitting one of them (you, or a weapon you hold: a silent knife kill) ends it at
  once for the outpost. The truce keeps each NPC's name and profile: one who dies, or whose id
  someone else holds, is dropped, never held or given the old goodwill; a companion pair goes when
  either side does, the other side's goodwill put back. Like Factions' other relation changes it lives only
  while you play: the truces are in `m_data.fotz_outposts` (by outpost key, each NPC's old
  goodwill, and the pairs with your companions), every save gets the old goodwill back, and the
  next update applies the ceasefire again. An outpost that falls or changes hands meanwhile ends
  its truce quietly.
- **News:** the surrender, the defection (and each defector's trip, from loyalty), the
  ceasefire's end, a ceasefire you broke.

## 9. Faction perks (0.6.0)

`fotz_perks.script`, tuned by the `[perks]` section of `configs/plugins/fotz_politics.ltx`, MCM
"Faction perks" (on). Pikapika's idea (the thread, 11-03), on the user's terms (2026-11-07): very
conservative, a light perk, never a way to cut away at a core game loop; growing with the members
from that faction and with their ranks, so recruiting more of a faction, and better fighters, pays
more than collecting one of each; with positive returns up to a full Homestead settlement; and
strongest near the members, so settlements all over the Zone pay (the user, the same day).

- **Earned:** faction X's perk is on while your faction has a living member who came from X (a
  settler, a defector, a companion) and isn't at war with X (a war politics declared; a faction
  whose relation with yours never changes is never at war in that sense, so a Monolith defector
  still brings their perk). It goes with the last such member, or when the war starts. No war
  counts while politics stands down (`fotz_politics.standing_down()`), and a member whose server
  object is gone or dead counts for nothing, even before the faction marks the death. Worked out
  from your members every 2 s at most; nothing saved.
- **Steps:** each member counts the steps of their rank, `rank_weights` novice to legend (0.5,
  0.6, 0.75, 1, 1.25, 1.5, 1.75, 2; a rank that can't be read counts 1), from the live NPC or their
  server object. Homestead's promotions add to a settler's game rank (1,500, 3,000 and 6,000 points
  at Skilled, Expert and Master), so a settler who grows in your camp brings more.
- **Nearness:** a member's steps count in full on your level and less the farther away they are:
  1 / (1 + d / 300), d the distance between the two levels' centers on the PDA's global map
  (game.ltx's `global_rect`; the map is 1024 x 2634). A member a level over counts about half, one
  across the Zone a sixth or less; an online member is on your level; a level the map doesn't
  place counts half. The user's example: a settlement in Rostok full of members from Duty sways
  Rostok's Duty traders with all of them, while from Cordon each counts about 0.31, so the same
  settlement gives 15% off at Rostok and about 2.5% at Cordon. Settlements near you make the perks
  there; settlements all over make them everywhere.
- **Its size, with positive returns:** cap x (steps / full) ^ 1.5, full being a settlement's worth
  of steps, Homestead's cap on a player camp's residents (`max_survivors_player_camp`, 15 unless
  its MCM says otherwise; else `full_steps`). Each member adds more than the one before, and a full
  settlement of one faction's members, near you, reaches the cap. Since a camp's residents are a
  mix of factions, more camps are how a faction's perk grows. With members of a professional's
  rank on your level, the share of a cap: 1 member 1.7%, 3 9%, 5 19%, 8 39%, 10 54%, 12 72%, 15
  100%. The caps are MCM sliders (the user: "the cap can be slightly higher, with MCM sliders").
  With MCM installed the sliders always win (a slider never moved answers with MCM's own default),
  so the config's `*_max` apply only without MCM; `curve` and `full_steps` are config only.
- **Trade** (Loners food and drink, Ecologists medicine, Freedom cooked mutant meat, Duty repair
  kits and tools, Clear Sky detectors and devices): up to 15% off (slider 0 to 25), when you buy that
  faction's goods from its traders. One listener on the game's `on_get_item_cost`, while a trade window is
  open (`ActorMenu_on_trade_started` and `_closed`): `profile.mode` 2 only, so selling never pays
  more and nothing is bought to sell back; it multiplies `ret.new_cost`, so the Dynamic Economy
  Engine's change and ours stack in either order. `utils_item.get_item_cost` isn't wrapped: three
  mods already replace it. The trader's faction is Factions' table of each faction's traders (so
  Sidorovich trades for the Loners), else their own, else their squad's. The goods are item kinds
  or section prefixes (`goods_*`), checked in game (run 26): goods each faction's traders stock at
  every supplies level in G.A.M.M.A., and no item in two lists. The 2026-11-07 sweep checked them
  against the resolved trade configs: Freedom's traders stock no raw mutant parts (0.6.0's goods)
  and Spore no parts, so those two changed. Duty's Petrenko matches only camping kits (`i_kit`);
  its repair goods are at Duty's mechanic.
- **Military:** up to 30% off its airlifts (slider 0 to 40; Fair Fast Travel's guides at the Cordon
  and Agroprom army traders); a wrapper on `game_guide_travel.get_guidespot_fare`,
  which the route list and the payment both read.
- **Mercenaries:** an advanced or veteran merc squad the game's own roll turned down
  (`txr_paid_companions.is_squad_competent`) takes your contract after all, at a chance up to 100
  in 100 (slider). Each squad's roll is kept while you play, so the dialog's two
  preconditions agree (they're asked one after the other). Novices never; the price is the game's.
- **Renegades:** a beaten outpost is up to 15 points likelier to come over (section 8; slider 0 to
  25), only where a defection could happen at all, so veterans still fight to the
  end.
- **Bandits:** their squads on your PDA map, as allies' are (Milspec PDA's
  `actor_pda_can_see_mapspot`; a PDA that shows allies, and not a faction you blacklisted).
- **Monolith, Sin, ISG:** their radio chatter (Dialogues Expanded's `channel_status`, which opens
  them only to their own players), from 40 s after a load, when its radio is up; a channel the game
  opened is never closed. The map and the radio are on or off: one member is enough.
- **Relations, for better or worse** (the user: "the quantity of members should function to
  amplify the result"): members from a faction make your relations with it move more, at war or
  not. Every second the faction's goodwill toward you is read; a change since the last read (a
  task, a kill, help: whatever moved it, where you are) is followed by up to +100% more of it
  (slider 0 to 200), on the same curve and nearness. The extra is read back at once, so it never compounds; the first read after a load
  only reads, and a jump over 500 (a story setting it) is left alone. Politics' daily pressure on
  your faction's pair with that faction grows the same way, by every member wherever they are
  (`amp_all`; the pair is the whole faction's, not a place's; `fotz_politics` step, `own_amp`), its
  causes for the war log as they were.
- **The counterweight, your footprint** (the user: "a faction, and its member composition, has an
  effect that could be positive and negative to the surrounding area"): where your members are,
  the factions hostile to them come. In the territory steer (`fotz_territory`), a squad of faction
  E weighs every smart on a level where E has fighters, or next to one (nearness 0.4 or more, about
  a level over, so neighbors send squads too), by 1 + 0.5 x share(draw) (slider 0 to 100%),
  draw being the steps of your members hostile to E, each by nearness: all of them if E is at war
  with your faction, else those who came from a faction E is at war with. So a Rostok settlement
  full of men from Duty brings Freedom's and the Mercenaries' squads to Rostok, a bigger faction
  draws more than a small one, and a player can spread out to keep any one spot quiet or gather to
  start a war. The more fighting there feeds politics like any other (members' kills count).
  The user's reading of it: a small, light faction avoids attention; a giant one in a populated
  area draws an "immune response", its enemies putting more into cutting it down; and a variety of
  members is a choice, since each hostile faction answers only to the members it has a grudge
  against: a few of one faction and twenty from Duty bring a focused response from Freedom and
  little from anyone else. The curve's positive returns are what make size matter that much. The
  same squads are left alone as by the steer (story, scripted, companions, garrisons, other mods'),
  it's off with the steer and in Warfare mode, and it's worked out at each census and every 30 s
  as members come and go. The page says it under the perks, in the steer's warning color: "Your
  footprint here draws Freedom and the Mercenaries."
- **Consequences on others' ground** (the user: "factions rewards you for making choices, but
  unintended results can happen; instigation within another faction's area of influence can result
  in conflict, or loss of goodwill"). A faction's area of influence is its share of a level's
  smarts at the last census (`c.levels[lv].held`; mutants don't count). Both only while you lead
  a faction.
  - **Settling (encroachment):** your members on a level strain your faction's pair with each
    faction holding ground there that your faction has a changeable pair with (not the Monolith,
    Sin, the ISG or the Renegades, nor a faction your old faction's relation with is fixed), once a
    day in politics, as a grievance of its own (`settled`): up to 40 a day (slider 0 to
    100) x share(the members' steps) x its share of the level, summed over its levels and capped.
    Members who came from that faction don't count (Duty tolerates Duty men in Rostok; Freedom
    men there strain it), and an ally (1000 or more toward your faction) doesn't mind. Against
    the daily recovery of 10% it settles near ten days' strain, so a settlement on another's
    ground sours that relation unless something holds it up, and on top of other grievances it
    can tip into war: that war is announced by the faction whose ground it is ("Wolves settled on
    our ground and stayed"). Companions aren't settled: they don't strain, though they count for
    the footprint.
  - **Fighting (instigation):** a faction's stalker (one of the census's factions: not an arena
    fighter, a zombie or your member) you kill on another faction's ground costs you up to 15 of its
    goodwill (slider 0 to 50) x its share of the level (the game itself takes about 140 from the
    victim's own faction for a Loner, run 26g), unless it's at war with the victim's
    faction (killing its enemies on its ground is no offense) or the victim is its own (the game
    already counts that). Silent kills (a grenade, a trap) are yours too. With members from that
    faction near you, the relations amplifier makes the loss bigger, as it makes any change.
    Before the first census after a load or level change, a kill counts the level's ground there
    and then (`fotz_census.level_ground`).
  - **Seen:** the page's amber line adds "Settling here strains Duty." where you are; nothing while
    politics stands down.
  - With MCM installed its sliders set `footprint`, `encroach` and `instigate`; the config's values
    count only without MCM.
- **Left out, on purpose:** the Bandits' daily stash (every stash tip in this install rolls fresh
  loot), psy resistance (a survival loop and a story gate), a free companion, any selling bonus,
  and the enemy side's raids with captives (content, not perks).
- **The page:** on the Relations subpage, under the factions that never change, the perks where you
  are, every one: "Perks here: 4% off mutant meat (Freedom) and their radio chatter (Monolith)." A
  perk at 0% isn't listed, one under 1% shows "<1%", and the Bandits' map only with a PDA that
  shows them. Run 26 showed the line in game with eight perks on.

## The save

- **The census writes nothing to the save.** Its file is outside it.
- **0.2.0 adds one key, `m_data.fotz`,** with a version (a save of another version is set aside
  and the engine starts over), each pair's drift, the pressure waiting, the events in force,
  recent grievances, the last census's holders, and a history of past events. Keys are faction and
  smart names, never object ids.
- **Every load** reads each managed cell of the matrix as the game has it after the base game's
  own reapply (at the first update), and sets it to that start plus the pair's drift: the faction
  rows and the player's `actor_` rows, as the base game's dynamic relations do. Turned off in MCM,
  or standing down, it sets the starts back.
- **0.3.0 adds `m_data.fotz_faction`:** your faction's name, the faction you came from, its
  founding relations, and its members (id, old faction, name, profile). No object in the save is
  ever in your faction (see "Your faction"). Since 0.5.0 the record also holds your residents'
  loyalty (section 7).
- **0.5.0 adds `m_data.fotz_outposts`:** the ceasefires with beaten outposts (section 8).
- **Uninstalling:** the keys are ignored, relations return to the configs at the next load, every
  member and you are in your old factions, and goodwill the player earned stays. Squads the steer
  moved (from 0.4.0) stay where they went. Your faction's patches are items, so MCM's "Remove your
  faction's patches" has to take them out first (section 4). Nothing else in the alife is changed.
- The base game's `drx_df_*` pstor keys are its own store of saved relations. Factions writes to
  one only before a save, to put back the start of a cell whose copy holds Factions' own value
  (section 2).

## Compatibility to watch

- **Relations:** the base dynamic relations, Fluid Relations, Dynamic Faction Relations
  Customizer, Warfare Alife Overhaul's pacing, Zone Frontline, Killing Friends Reduces Goodwill,
  Sin and Mutants are Allies, GhenTuong's Rostok peace zone, and ZCP's civil war option (it sets
  Monolith's relation to itself; off here).
- **Squads and spawns:** ZCP (owns the squad scripts), Squad Filler, AlifePlus and Xlib (in
  G.A.M.M.A., off in this profile), AlifeBalance, ZHOPA, P.O.L.I.C.Y, Pathfinder, Warfare mode
  (unstable in G.A.M.M.A.), Homestead's garrisons (re-pinned every 10 s).
- **Mods that assume relations stand still.** When Warfare flipped relations, AlifePlus sent ISG
  squads to restock at a now-hostile Clear Sky base (its #7, reported by Warfare Alife Overhaul's
  author; fixed in 357d5e3 along with three more causes). Factions' wars do the same, so test them
  with AlifePlus on.
- **PDA:** Show All Faction Relations patches the Relations tab; DFRC and DNM Fixes (on in
  G.A.M.M.A.) patch `dynamic_news_manager`, PDA Message Core reorders news, and AlifePlus holds
  lines. News goes through the helpers, rate-limited.
- **Other:** disguise, faction tasks (dominance tasks target a faction's squads), Faction Story
  Safeguard and Immersive Faction Swap.
- These come from a survey of 23 Anomaly mods on 2026-10-31, as the ones to stay compatible
  with.
- **Your faction, as G.A.M.M.A. sees it** (an audit of every enabled script that reads a faction,
  2026-10-31, about 180 sites in 70 files). When you join it, you're in a faction nothing else
  knows:
  - **Disguise** (Banjaji's, as G.A.M.M.A. patches it) takes any faction other than your home one
    for a disguise. On every load and every armor change it "undisguises" you (a message, NPCs
    forgetting you) and rewrites your faction's relation with your old one from its own saved
    value. Factions puts you back a second later.
  - **Faction-bound content goes quiet:** dialogs gated on your faction, the Mysteries of the Zone
    task, credit for clearing a smart, faction fast travel, PDA v2's squads of your faction, and
    the Chain artefact's bonus.
  - **Latent:** G.A.M.M.A. UI's faction prices script would ask the engine about a faction named
    "fotz" on every trade (a fatal error), but it doesn't load today (its `faction_stocks` is
    missing).
  - Leading from your old faction ("You join it" off, the default since 2026-10-31) avoids all of
    these. A story change of your
    faction (`set_actor_true_community`) keeps your members' attitude to you as at founding.
- **Your members, as G.A.M.M.A. sees them:** their bodies get no faction loot or PDA, the patch
  they drop is this mod's own, and the news names them with this mod's own strings. Mods that save
  a member's faction get the old one in its place (`PARTNERS`): Homestead's camps, and Fair
  Autocomplete's kill records (it checks a death's faction against relations, a fatal error once
  ours is undeclared). Nothing else in G.A.M.M.A. copies the player's faction onto an NPC, and
  nothing writes the disguise system's `default_faction` from the player's current faction.
- **Performance:** daily work only, nothing per frame. The census reports its own cost.

## What players ask for

From the newest comments on 27 faction addons and 12 forum threads on ModDB (2026-10-31), counted
by how many different people raised each. They shape the plan:

- **A war that keeps moving (about 15).** The top complaint about every faction mod is a Zone where
  nothing happens: factions take ground and stop, relations barely move in two weeks. The census
  should count days with no change on each front, and a front stalled for days gets a nudge.
- **Lore first (about 13).** Players argue pair by pair, and peace mid-firefight or Duty friendly
  with the Military breaks the game for them. This backs the fixed pairs and caps; per-pair caps
  might belong in MCM.
- **No runaway winner (about 9).** Monolith or the Ecologists ending up with the whole map. The
  census should track each faction's share of held smarts; expansion should cost something.
  These two pull against the first, so pacing, caps and fading stay central.
- **A faction or base of one's own (about 9)** and **ground you can see change hands, bases
  included (about 8):** the player's faction (0.3.0) and the territory steer (0.4.0).
- **Neutral hubs and peace zones (about 8):** the Bar, the Skadovsk, Yanov. This leans the open
  question about hubs toward sparing them.
- **Deeds, not only kills, move politics (about 8):** tasks done for a faction, rescues. DFRC's
  rule that unseen kills don't count was praised.
- **A way back mid-save (about 6):** MCM's "Reset relations to a new game's" (the page's button
  until 2026-11-07).
- **News the player controls (about 5),** with no internal names: already the MCM news level.

From the Homestead thread on Discord (June to October 2026), asks that land on Factions:

- **A base for your faction:** base pieces built over days with money, resources and manpower; the
  Palace of Culture taken from Monolith; forward bases.
- **Factions with their own style:** camp types, bonuses and broadcasts by faction.
- **Fixed points to fight over:** places factions claim and build their own structures on, raided
  at night.
- **Camps that make sense:** settlers of hostile factions fought each other until Homestead
  checked residents' relations at recruiting. Those checks don't rerun when a war turns two
  residents' factions hostile; Homestead's periodic "campmates friendly" refresh is what holds a
  camp together, and the territory table it checks (`TERRITORY_RULING_FACTIONS`) is fixed, a place
  for the territory steer to feed through a hook.
- **Show each settler's faction** in the UI: the Factions tab's roster.

**What failed in other faction mods, and Factions' answer:**

- Spawn bloat (hundreds of squads stacked on one smart): Factions spawns nothing.
- Saves bricked during play or after removal: versioned keys, relations rebuilt on load, and
  an uninstall leaves only the keys behind.
- Chaos (peace mid-firefight, mutant kills souring relations, everything at war): kills count only
  between two human factions, changes are paced, and the lore pairs never move.
- Story breakage (leaders and traders gone, quest targets killed): Factions never removes or kills
  anyone.
- A whole-file `pda.script` stripping looted PDAs, and Relations-tab patches breaking each other:
  Factions keeps its own tab and ships none of those files.
- Constant polling (a map-labels mod checks every location): daily work only.

## Milestones

The first nine are built.

1. **0.1.0, the census.** Read-only; learn the world.
2. **0.2.0, the politics engine.** Events, relations rebuilt on load, news.
3. **0.3.0, your faction.** Founding it, companions as members, disbanding, and no save ever
   holding it; its relations moved by the politics engine like any other's. The Factions tab came
   with it: your faction's roster, every faction's relations, the war log, your standing.
4. **0.4.0, territory.** The light steer, fronts in the news and on the map.
5. **0.5.0, settler loyalty** (section 7): loyalty, join requests, sworn members, and
   members moving to another of your camps when theirs falls; rival outposts you beat may
   surrender or come over to you (section 8).
6. **0.6.0, faction perks** (section 9): a small perk from each faction your members came from,
   growing with them, their ranks and their nearness, and the footprint that draws their enemies.
7. **1.0.0** (2026-11-07): a deep bug check of everything above, and the Factions page rebuilt
   into subpages that list everything; Reset relations moved to MCM.
8. **1.1.0** (2026-11-08): hooks for other mods (`fotz_api`, docs/HOOKS.md), first for Zone Civil
   War, and every place in the news named.
9. **1.2.0** (2026-12-25): Brazilian Portuguese, and TALKER names your faction's members.
10. **Partners.** Seasons, Homestead's hooks, Capture the Zone.

## Later

- **More pull on your members.** Loyalty (section 7) already rises with work, comfort and raids
  beaten off, and falls with losses and wars. Still ideas: hunger and the player's absence lower it,
  a rival faction's pull grows with rank and war, residents who prosper outside your faction drift
  back to their mother faction, and members defect from a faction that is losing ground.
- **Diplomacy work** that moves relations: carry terms, broker a ceasefire, escort a convoy,
  sabotage a depot.
- **Standing beyond goodwill:** trust tiers that unlock services, favors, debts, bounties.
- Leaders with temperaments, faction economies that move prices, prisoners and exchanges.
- **Factions with a state of mind** that moves with history: expansion, consolidation, recovery,
  desperation. A defeat makes one faction dig in and another lash out. Holding ground takes
  surviving strength, a faction may raid instead of occupy, and expansion costs exposed fronts, so
  no one snowballs.
- **Not every faction expands** (an idea from CoC Warfare's author): Ecologists go after anomalies
  and data, traders after trade.
- **A Monolith threat from the north** that pushes south now and then (four players asked).
- **Ideas from Clear Sky's Faction War mods:** a squad in trouble radios for help and its faction
  pays you in cash and standing; a front-line informant who sells who holds what; a front that
  falls back a phase when a camp is lost.
- **A base's stock changes hands** when the base does (CoC's Faction Stash Raid).
- **Shared factions ("invasions").** Players share the factions they make, and others let them
  into their own single-player games as rivals, a little like invasions in Dark Souls: turn it on,
  and a faction someone real built competes in your Zone.
  - The game can't go online from Lua. A launcher tool would fetch shared factions before the game
    starts, the way Seasons of the Zone's `play.bat` fetches the weather, and the mod reads them.
  - A shared faction is data only (name, emblem, members, temperament, strength), never code,
    checked on import, names filtered.
  - Each one needs a declared community slot, so the mod would ship a few spare slots beside the
    player's own.
  - Open: the file format, where they're hosted, and how strong an imported faction may start.
- Players have asked AlifePlus for some of the same: NPCs who rise in rank and switch factions
  (#24), leaders, mechanics, medics and traders replaced when killed, with the old bodies cleared
  (#25), a squad member who betrays the rest for loot and turns renegade (#31), and payback for
  wiping squads (#15).
