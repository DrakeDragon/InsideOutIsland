# Inside Out Island

**A one-thumb, hyper-addictive mobile arcade game.** Tap to flip the island inside out. Hazards on your lane hurt; flip to the other side to dodge. Fifteen islands, 480 stages, a full story, secrets, optional mini bosses and side quests, and a signature mechanic, **TURN**, that lets you flip the *world* instead of yourself.

The entire game is one self-contained file: `index.html`. No build step, no dependencies, no server, no internet connection required.

---

## Quick start

**Play locally:** open `index.html` in any modern mobile or desktop browser.

**Host on GitHub Pages:**
1. Create a repository and upload `index.html` (and the empty `.nojekyll` file) to the root.
2. In the repo go to **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
3. After a minute the game is live at `https://<your-username>.github.io/<repo-name>/`.
4. On a phone, open the link and use **Add to Home Screen** for a full-screen experience.

**Controls**

| Action | Touch | Keyboard |
|---|---|---|
| Flip to the other side | Tap anywhere | Space, Up Arrow, or W |
| TURN (flip the world ahead) | Tap the round TURN button (bottom right) | T or Left Shift |
| Pause | Pause button (top right) | Pause button |

Progress saves automatically on the device (browser localStorage). Clearing browser data erases it.

---

## The core idea

The island has two sides, **outside** (top lane) and **inside** (bottom lane). You run automatically. Spikes, blocks, pits, and saws appear on one side or the other. If one is on your lane, flip to the opposite side before you reach it. One tap, one decision, over and over, faster and denser as you go.

### Flip energy
Every flip costs **25** of your **100** flip energy (**35** on islands/stages with the Ink gimmick). Energy recharges over time. Spam-flipping drains you, so you have to flip *wisely*. Levels are generated with a feasibility simulation so every stage can always be cleared with the energy you have.

### Scoring touches
- **Close calls:** flipping at the last instant before a hazard scores bonus points, builds combo, charges Fever and TURN, and (with certain upgrades/relics) refunds flip energy.
- **PERFECT flips:** an even tighter close call. Bigger bonus and more combo.
- **Combo multiplier:** chain close calls and shards to raise your multiplier (up to x6 and beyond). It decays if you go too long without feeding it.
- **Fever:** a meter that fills as you play. When full, Fever triggers: you become briefly invulnerable and score big.
- **Shards ◆:** the currency. Collect them mid-run (they sit on both lanes, so flipping for shards is a risk/reward choice).

### Power-ups (found on the track)
Shield (absorbs one hit), Magnet (pulls shards), Refill (restores flip energy), Slow-Mo (slows the island).

### Hazards
Spikes, blocks, pits, and saws (swinging blades on saw islands). **Decoys** are fake hazards (see Gimmicks).

### Flip pads
Cyan pads on the track give you a **free flip** and charge TURN. Beware of **trap pads**: a pad that sets you up for a hazard on the other side.

### Hearts and Second Wind
You start each level with **3 hearts** (up to 5 with upgrades). Lose them all and the run ends, unless you own **Second Wind**, which revives you.

---

## The special mechanic: TURN

Flipping yourself is the base game. **TURN flips the world.**

When your TURN meter is full, tap the **TURN** button. Every object in the stretch of track ahead of you (hazards, shards, pads) instantly swaps lanes while *you stay where you are*. A wall of spikes on your side suddenly becomes safe ground; a shard cluster you couldn't reach lands on your lane. The world is drawn inside-out for a moment: the screen inverts, swapped objects show a dashed pink outline, and you get +8 Fever.

- **Cost:** 85 of the 100-point TURN meter.
- **Charging:** shards (+1 each), close calls (+10, or +18 for a PERFECT flip), flip pads (+6), and time spent on the **inside** lane (+2.5 per second). Rewarding you for living on the "wrong" side is intentional.
- **Seam-safe:** the swapped stretch always starts and ends at a clean gap in the track, so TURN can never create an unavoidable wall at its edges. (This was verified by automated testing with a bot that fires TURN as often as possible.)
- **Upgrade:** *Turn Core* makes TURN charge 12% faster per level (5 levels).
- **Tutorial:** the first time the meter fills, a "TURN READY" banner appears.
- **Trophies:** *Inside Out* (25 TURNs) and *Reality Bender* (250 TURNs).

---

## Game modes

### Campaign: the Archipelago
15 islands, **32 nodes each = 480 nodes**, **1,440 stars** in total.

Each island contains:

| Nodes | What |
|---|---|
| 1–24 | **24 main levels**, each uniquely generated, ramping in difficulty |
| 25 | **Guardian** (boss fight) |
| 26 | **Secret level** (unlocked by finding the island's Memory Fragments) |
| 27 | **Bonus stage** (unlocked after the Guardian; a special mode, see below) |
| 28–29 | **2 Mini Bosses** (optional route) |
| 30–32 | **3 Side Quests** (optional route) |

**Stars per level**
- ★ Clear the level
- ★★ Also collect at least 70% of the shards
- ★★★ Also take no damage

**Unlocking**
- Level N unlocks when level N-1 has at least 1 star.
- The Guardian unlocks after level 24 is cleared.
- Bonus stage unlocks after the Guardian falls.
- The next island unlocks when you defeat the previous Guardian.
- The Secret level unlocks once you've found all 3 Memory Fragments on that island.

**Hard Mode:** toggle on any island's level screen. Faster, denser, **x2 shards**, and awards a crown ♛ on clear.

### Optional route: Mini Bosses and Side Quests
Every island has an optional, harder route that is *extra levels* with a special reward.

- **2 Mini Bosses** unlock after main levels 10 and 20. Each is a short boss fight against a named creature, with a bit more speed and density than the main path.
- **3 Side Quests** unlock after levels 6, 14, and 22. Each has a special rule. Fail the rule and the run doesn't count:
  - **Flawless (F):** one heart, no revives, no shield. Don't take a single hit.
  - **Greed (G):** collect at least 65% of the shards or the quest is incomplete.
  - **Sprint (S):** the island runs about 17% faster.
  - **Ink (I):** every flip costs 35 energy instead of 25.
- **Mastery bonus:** clear the Secret level, both Mini Bosses, and all three Side Quests on an island and you **master** it: **+300 shards** and that island's relic perk is applied **twice**. Master all 15 for the *Grand Master* trophy.

### Bonus stages
One per island, each with a distinct format:
- **Rush:** a dense shard-and-pad sprint.
- **Gauntlet:** saws only, no shards. Pure survival.
- **Rhythm:** hazards arrive on a beat with free flips. Find the groove.
- **Phantom:** decoys and fog; trust what you see twice.

### Endless
One infinite run on a randomly generated island. Your best distance is tracked. Perks are offered every couple thousand meters.

### Daily Dash
A single seeded run that's the same for everyone on a given day. Track your best score for today and earn the *Daily Dasher* trophy.

---

## The islands

Each island has its own palette, landmarks, enemy, music, keeper (an NPC with a story), Guardian, relic, secret level, and bonus stage.

| # | Island | Gimmick(s) | Keeper | Guardian | Relic (perk) |
|---|---|---|---|---|---|
| 1 | **Meadowmere** | None (learn the basics) | Granny Burrow | The Hedge Warden | Granny's Teacup: combos last twice as long |
| 2 | **Cinder Dunes** | Surge | Saffi the Trader | The Sandglass Wyrm | Saffi's Compass: +70 shard pickup reach |
| 3 | **Frostline Reef** | Drain, Fog | Captain Brine | The Frozen Tide | Brine's Lantern: +30% flip recharge speed |
| 4 | **Neon Metro** | Pads | DJ Halo | The Last Train | Halo's Headphones: PERFECT flips add +3 combo |
| 5 | **Sunken Gears** | Saws | Clockwright Dorrin | The Great Cog | Dorrin's Mainspring: every 8th flip is free |
| 6 | **Mushroom Deep** | Dark | Sporelle | Mother Mycelium | Sporelle's Lens: shards 12% chance worth 5 |
| 7 | **Storm Spire** | Surge, Saws, Storm | Zephyr | The Thunderhead | Zephyr's Kite: 0.15s invulnerability after each flip |
| 8 | **Gloom Marsh** | Decoys, Fog | Old Willow | The Drowned Lantern | Willow's Acorn: gain a shield right now |
| 9 | **Prism Vault** | Pads, Saws, Decoys, Drain | Facet | The Refraction King | Facet's Prism: Fever fills 40% faster |
| 10 | **Paperlight Archive** | Pads, Ink | Quill | The Unsent Letter | Quill's Pen: close calls refund 15 flip energy |
| 11 | **Hollow Crown** | Surge, Saws, Decoys, Ink | Sir Gallow | The Hollow Crown | Gallow's Crest: +30 flip energy capacity |
| 12 | **Dawnstep Terraces** | Surge, Pads | Marigold | The Sleeping Sun | Marigold's Seed: +1 heart, fully healed |
| 13 | **Echo Canyon** | Decoys, Storm, Saws | Cairn | The Last Echo | Cairn's Horn: an extra Second Wind |
| 14 | **Heartlight Harbor** | Pads, Drain, Fog | Tuck | The Tide That Took | Tuck's Lamp: +25 shards at the end of the run |
| 15 | **Void Core** | Every gimmick at once | Odile | The Seam | Odile's Needle: shards give double score |

### Gimmicks explained
- **Surge:** zones where the island speeds up sharply.
- **Drain:** flip energy recharges more slowly.
- **Fog:** the other side is hard to see.
- **Pads:** free-flip pads (and trap pads) appear on the track.
- **Saws:** swinging saw blades.
- **Dark:** darkness closes in around you.
- **Decoys:** ghost hazards on the opposite lane that look like real ones but aren't. Trust what you see twice.
- **Storm:** lightning and gusts.
- **Ink:** flipping costs 35 energy instead of 25.

### Per-island content
Every island also has a unique enemy type, a named secret level, 2 mini bosses, and 3 themed side quests:

| Island | Enemy | Secret level | Mini Bosses | Side Quests (type) |
|---|---|---|---|---|
| Meadowmere | Thornling | The Orchard Inside | Mulch Golem, The Scarebeast | Tobbin's Letters (F), The Orchard Count (G), Tea Before It Cools (S) |
| Cinder Dunes | Cinder Scarab | The Glass Market | Dust Djinn, Obsidian Scorpion | Saffi's Debt (F), Glass Market Haul (G), Caravan Rush (S) |
| Frostline Reef | Icicle Imp | The Bell Garden | Ice Warden, The Brine Knot | Thin Ice (F), Ferry Fares (G), Frozen Flips (I) |
| Neon Metro | Glitchbox | The Unfinished Song | Bass Drop, Glitchlord | Clean Mix (F), Crowd Surf (G), Double Time (S) |
| Sunken Gears | Cog Crab | The Songbird's Workshop | Rustjaw, The Spare Wheel | Perfect Tolerance (F), Spare Parts (G), Overwound (I) |
| Mushroom Deep | Puffcap | The Whispering Library | Spore Queen, The Page Eater | Whisper Walk (F), Spore Harvest (G), Overgrowth (S) |
| Storm Spire | Zapwisp | The Quiet Eye | Bolt Roc, Cloud Tyrant | Eye of the Storm (F), Feather Count (G), Tailwind (S) |
| Gloom Marsh | Reedgrim | The Lantern Orchard | Lantern Leech, Bog Willow | Light Footed (F), Counting Lanterns (G), Heavy Fog (I) |
| Prism Vault | Shardling | The One True Room | Mirror Twin, The Hundredth Facet | One True Path (F), Splinters (G), Faster Refraction (S) |
| Paperlight Archive | Inkblot | The Dead Letter Office | Ink Wraith, The Red Seal | Clean Copy (F), Dead Letters (G), Heavy Ink (I) |
| Hollow Crown | Hollow Knight | The Throne Room | Hollow Captain, The Empty Helm | Standing Guard (F), Royal Tribute (G), Forced March (S) |
| Dawnstep Terraces | Wiltwasp | The First Morning | Dawn Hornet, The Wilted Queen | Gentle Hands (F), Pollen Run (G), First Light (S) |
| Echo Canyon | Echoling | The Quiet Ledge | Rockslide, Canyon Wraith | Soft Landing (F), Say It Again (G), Heavy Voice (I) |
| Heartlight Harbor | Gullgrim | The Lamp Room | Kraken Pup, The Foghorn | Calm Waters (F), Thank-You Bells (G), Beat the Tide (S) |
| Void Core | Voidmaw | The First Stitch | Needle Wasp, The Thimble King | Stitch in Time (F), Loose Threads (G), Tight Seam (I) |

Bonus stage type by island: Meadowmere, Sunken Gears, Paperlight Archive, Dawnstep Terraces are **Rush**; Cinder Dunes, Mushroom Deep, Prism Vault, Hollow Crown are **Gauntlet**; Frostline Reef, Storm Spire, Heartlight Harbor are **Rhythm**; Neon Metro, Gloom Marsh, Echo Canyon, Void Core are **Phantom**.

---

## The story

You are **Pip**, a small Turner: someone who can turn islands inside out. A small talking light named **Mote** travels with you and does most of the narrating. Since the **Unraveling**, the archipelago's islands have been closed up and numbed. Every island's keeper carries a grief they have never been able to say out loud, and every Guardian is a sorrow grown big enough to guard them.

As you turn each island inside out, its keeper finally speaks, its Guardian falls, and you take its relic. Along the way you collect **45 Memory Fragments** (3 per island, hidden in levels 8, 15, and 22 of each island, marked with a ◈), small objects belonging to a missing child named **Wren**: a red kite, a mitten, a bottle-cap crown, a thank-you note. The fragments and the secret levels slowly assemble what happened. A trail of clues now runs across the late islands (Dawnstep, Echo Canyon, Heartlight Harbor) and leads you into the Void Core, where **Odile the Seamstress** stitched the world shut so nothing could hurt again.

Scenes play with a typewriter effect, character portraits, and screen effects (the "invert" flash on a Guardian's defeat). Every island has an intro, a mid-island beat, a pre-boss and post-boss scene, and a secret-level scene.

### Two endings
At the Seam you choose:
- **Close the Seam:** the islands sleep; something small still glows.
- **Leave It Open:** the seam opens and everyone comes home. This is the "true" ending (Wren's Letter trophy).

You can return and see the other one. Your **first** ending pays **+500 shards**. See both for the *Both Sides Now* trophy.

---

## Progression and economy

### Shards ◆
Earned from runs (collected shards, a run-end bonus, first-clear and star bonuses, mastery, endings, daily rewards). Spend them on upgrades and skins.

### Player level and XP
Every run earns XP. Levels grow progressively harder to reach. Level 8 unlocks a **third relic slot**.

### Upgrades (15)
Permanent, bought with shards. Most have 5 levels.

| Upgrade | Effect |
|---|---|
| Flip Core | Larger flip-energy capacity |
| Quick Charge | Faster energy recharge |
| Shard Magnet | Bigger pickup reach |
| Guardian Shell | Start with a shield; it returns periodically at higher levels |
| Lucky Shards | Chance of double shards |
| Phase Flip | Brief invulnerability after every flip |
| Siphon | Close calls refund flip energy |
| Fever Fuel | Fever fills faster |
| Fever Time | Fever lasts longer |
| Second Wind | Revive during a run (more revives at higher levels) |
| Extra Hearts | Up to 5 hearts (2 levels) |
| Power-Up Pro | Magnet and slow-mo last longer |
| Shard Bank | Bonus shards at run end |
| **Turn Core** | **TURN charges faster** |
| Perk Slots | Start each run with 1–3 random perks (3 levels) |

### In-run perks (16)
During longer runs you are offered a choice of perks: Overcharge, Siphon, Magnet Soul, Second Skin, Greedy Hands, Phase Walker, Echo Flip, Calm Waters, Combo Keeper, Heart of the Island, Overclock, Perfectionist, Fever Dreams, Bounty Hunter, Midas Touch, and Nine Lives. Perks are only for the current run.

### Relics
Defeating a Guardian gives you its **relic**, a permanent perk (the same effect as the matching in-run perk) that you equip before runs. You have **2 slots**, **3** at player level 8. Mastering an island **doubles** that relic's effect.

### Skins (25)
- **10 shop skins:** Pip (free), Ember, Frost, Neon, Moss, Goldie, Shade, Rose, Ghost, Prism, each with a small gameplay perk.
- **15 secret skins**, one per island, unlocked by clearing that island's secret level: Orchard, Mirage, Glacier, Static, Brass, Glowcap, Voltaic, Willow, Facet, Inkwell, Regal, Dawn, Echo, Harbor, and finally **Wren**, "the best of everything".

### Daily systems
- **Daily login streak:** a shard bonus each day you play, growing with your streak (up to a 7-day streak).
- **Daily missions:** 3 random missions each day (e.g. collect shards, land PERFECT flips, trigger Fever, reach a combo) with rising rewards, plus a bonus for finishing all three.
- **Prize Wheel:** one free spin per day with prizes from 25 up to 750 shards.
- **Daily Dash:** the shared seeded run described above.

### Trophies (50)
Covering first steps, star totals, Guardians, secrets, bonus stages, mastery, mini bosses, side quests, TURN usage, Endless distance, close calls, combos, Fever, upgrades, skins, player level, Hard Mode, fragments, and both endings.

### Journal
A codex of everything you have found: Memory Fragments, keepers, Guardians, and relics.

---

## Presentation

- **Visuals:** a fully procedural canvas renderer. Each island has its own sky, parallax hills, ground tiles, ambient particles (glints, ash, snow, fireflies, void motes), landmarks (windmill, terraces, canyon arches, lighthouse and more), enemy sprites, and a boss renderer with a health bar for Guardians and Mini Bosses.
- **Audio:** procedurally generated music and sound effects using the Web Audio API, no audio files. Music varies by island (different scales and tempo). Sound and music toggle separately.
- **Haptics:** vibration feedback on supported phones (toggle in Settings).
- **Menus:** the title and menu screens use one fixed dark background so buttons and text stay readable.

### Settings
Sound effects, Music, Vibration, Screen shake & flashes, **Text size** (three sizes; scales all menus and the in-game HUD), and Reset Progress (requires a second tap to confirm).

---

## Saves and compatibility

- Saves live in the browser (`localStorage`) under the key `inside-out-island-v3`.
- Saves from the older V1/V2 builds import automatically: **shards, upgrades, skins, and XP carry over**, while stars, fragments, mastery, and endings reset because the stage layout changed from 13 to 32 nodes per island.
- Works offline once loaded. Targets modern mobile Chrome and Safari; works on desktop browsers with keyboard controls.

---

## Testing and quality notes

The game was tested headlessly (Chrome via Playwright) with scripted bots:

- A survival bot cleared **all 480 nodes** (levels, Guardians, secrets, bonus stages, mini bosses, side quests) with no errors.
- A shard-chasing bot reached the 70% shard target (65% for Greed quests) on **every non-boss node**.
- A bot that fires TURN at every opportunity took no damage on any node, which exposed and fixed a seam bug during development.
- Level generation is deterministic per stage, and the minimum time between lane-flip hazards is about 0.44 seconds (median 0.71 seconds).
- Save migration, unlock gating, Mastery, scene playback and all three text sizes were verified.

**Honest caveats:** the bots are good at dodging and not good judges of feel. Difficulty tuning, TURN balance, and the rate at which the optional route should ramp up are best-guess values that need human play to refine. The story text for the three newest islands is a strong first draft. Numbers such as upgrade costs and shard rewards are untuned for long-term pacing.

---

## Technical overview (for developers)

- Single-file HTML5: inline CSS, JavaScript, a `<canvas>` for the world, and a DOM overlay for menus. No external assets or libraries.
- Levels come from a **seeded procedural generator** with a flip-energy feasibility simulation, so each stage is unique but guaranteed clearable. The seed is derived from the node ID.
- Level difficulty scales with a per-node index; mini bosses, side quests, secrets, and Guardians add speed, density, and time modifiers.
- For automated testing, the page exposes `window.__game` with hooks (`startRun`, `startNode`, `act`, `input`, `step`, `turnNow`, `buildLevel`, `nodeInfo`, `nodeUnlocked`, `save`, and others).

## Credits

Design and direction: Tim. Built with Claude. Game, story, art code, music code, and all text are original.
