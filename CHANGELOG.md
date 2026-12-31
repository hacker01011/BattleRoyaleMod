# Changelog

## 2.3.5: Bots 3 and brick looks

**Bots 3**
- **One enemy at a time:** a bot sticks with the same enemy for up to 8 seconds after losing sight. It pushes to where it last saw them and shoots down the builds they hide behind, and only switches if someone else hits it from close range.
- **Peeks:** Average and Strong bots step out from behind their own wall to shoot, then step back. Strong bots are quicker, usually peek right, and prefer the revolver or AR at range.
- **Edit peeks:** Strong bots sometimes cut a window in their own wall, shoot through it, then close it.
- **Faster swaps** for better bots, and Strong bots follow a close shotgun shot with their SMG.
- **Fighting in the storm:** bots only rush to rotate when they're in the storm, the circle is closing, or under 30 seconds are left. The rest of the time they fight normally, and while rotating they shoot as they run.
- **Smarter rotations:** bots pick a spot inside both the next circle and the current safe zone, instead of waiting out in the storm.
- **Radar:** bots show on the vault radar screens.

**Building**
- **Rainbow bricks with holes:** pieces with see-through holes keep a rainbow look, and go back to the game's own rainbow once they're whole.
- **Blue blueprint:** bricks still to come (while a piece charges up, or while you repair it) show as see-through blue.
- **Edited pieces** show the same bricks as the rest of the piece, with holes, cracks and all.
- **Collapse:** unsupported pieces fall one every 0.5 seconds.

**Controls and guns**
- **Slot keys 1-5** in build mode leave build mode and hold that slot.
- **Shotgun:** aiming in doesn't change its spread, and the spread is 30% tighter.

## 2.3.4: edits, peeks and bot fixes

**Building and editing**
- **Edit max HP:** windows and doors 250, corners (3-tile L or 2x2) and the diagonal 200, and anything cut across a full row (half wall, low wall, arch) 150. Floors, stairs and plain walls stay at 300.
- **Edits don't cost health any more.** A piece remembers its health: a full wall edited to a window shows 250/250, and resetting it shows 300/300 again. Damage taken while edited comes off what you see.
- **Peanut butter edits:** the 3-tile corner edits (like bottom-left, left, bottom) now work and cut out just those 3 tiles.
- **See-through holes:** missing bricks are real holes you can see through, not black patches.
- If an edit is refused, the game log says which tiles were picked.

**Aiming**
- **Aim fix:** with a wall close behind you, the camera moves in, and aiming now goes from where you actually see. Edit tile highlights, the build HP bar, the pickaxe and shots all follow your crosshair.
- **Right-hand peeks:** if your crosshair is past a wall's edge, your shot hits what it's on.
- **The build HP bar** shows the piece under your crosshair, not one behind you.

**Movement**
- **Steep rock and hills:** ground too steep to walk on slides you down, so you can't climb it and get wedged.
- **Unstuck:** if you're wedged and can't move for over a second, you're nudged out to open space.

**Bots**
- **Bots build now:** their building was failing every time.
- **Better storm rotations:**
  - bots no longer stand still while choosing between a zipline and the safe zone;
  - they give up on a zipline they can't reach;
  - they walk straight to safety if they stop getting closer;
  - they head for the merge spot as soon as a split is about to merge.
- **The storm comes first:** bots in the storm only stop to fight an enemy who is right next to them, and only when they're healthy.
- The game log now shows each bot's tier on eliminations, and what a bot was doing when the storm got it.

## 2.3.3: smarter bots, better lobby

**Bots**
- **No gun, no fight:** a bot without a usable gun ignores enemies and goes looting instead.
- **Out of range:** bots walk or run straight at an enemy beyond their gun's range instead of strafing.
- **In range:** calmer sidesteps, and sometimes they stand still to shoot.
- **Lobby bots** have 1000 energy and plenty of ammo, and build ramps, walls and boxes for fun.

**Lobby**
- **Throwables work:** Storm Flips, launch pads and grenades can be thrown, and ziplines work.
- **Infinite ammo:** your reserve ammo stays full.
- **More loot:** about 200 items on the ground, topped up every 2 seconds.

## 2.3.2: lobby playground

- **Fixed:** with bots on, the match could end with "Better luck next time" while you were still picking your landing spot.
- **The pre-game lobby is a playground:**
  - guns, building, editing, the pickaxe, grenades, launch pads, Storm Flips, potions, ziplines and campfires all work while you wait;
  - everyone has 1000 energy, kept topped up;
  - lots of loot lies around and keeps coming back.
- **Lobby damage is on.** When you're eliminated, you're back 3 s later somewhere random with everything you had. Kills show in the kill feed.
- **Lobby bots:** bots join the lobby when you host and loot, fight and build there. The same bots (names and tiers) then drop into the match.
- **When the match starts,** nothing from the lobby carries over: loot, energy and builds stay behind.

## 2.3.1: bots, building and island update

Everything since 2.0.2 (2.0.3 to 2.3.0 were never released on their own).

**Bots**
- **Matches fill up to 20 players with bots** when you host. Settings > Other > Bots: Off, Chill (all Casual), Balanced (50% Casual, 35% Average, 15% Strong) or Sweaty (20/40/40).
- **Three skill tiers:** Casual (+35% bloom, 0.55 s reactions, up to 5% headshots), Average (+20%, 0.40 s, 8%) and Strong (+10%, 0.30 s, 12%).
- **Fairness rules:** bots only target what they can see and give up 1.5 s after losing sight. Their first shot at someone they just spotted goes at the body, and their aim is never perfect.
- **What bots do:**
  - drop toward chests, loot guns, ammo, potions and launch pads, and pick the right gun for the range;
  - rotate with the storm and the split;
  - fight players and each other, and heal when safe.
- **Building and the island:** bots gather energy from props and build to defend: a wall and ramp when shot, and Average or Strong bots box up under 45 HP and repair their builds. They also open landed supply drops, buy from vending machines, light campfires, use launch pads and ziplines, and hunt during a Storm Surge.
- Bots show in the kill feed, count as eliminations and drop their loot. You win once the bots are gone too.

**Building**
- **New building:** tiles are 4.2 m wide by 3.4 m tall.
- **Build health:** pieces start at 100 HP and charge to 300, with bricks that fill in and see-through holes as they take damage. Each gun does its own structure damage.
- **Edits:** door, window, half wall, low wall, corner peek and diagonal.
- **Structure support:** pieces with nothing under them collapse.
- **Repair:** press J on your own build to repair it to full. The prompt only shows when it's actually missing health.
- **Pickaxe (F):** works even from build mode. It does 75 damage to builds and 10 to players, and gives 10 energy per hit on props. Eliminations give +100 energy and +25 HP.

**Island**
- **Supply drops** in phase 3 (one in each circle during a split). Shoot the balloon to make it fall fast. Each has a gold weapon and a half or full potion.
- **Campfires:** light one for 30 energy; it heals 4 HP/s nearby for 15 s, and standing in it burns.
- **Vending machines** sell guns, heals and utility for 100-350 energy. There are also 17 ziplines.
- **Storm:** the dumbbell corridor is bigger and more visible and closes behind you. Phases 4 and later lean outside the current circle, and the last circle lands fully outside. The storm music is back.

**Combat and HUD**
- **Aim down sights** with right click.
- **Hit feedback:** the damage number above whoever you hit is the hitmarker, and headshots crunch. Red ticks show where damage came from, and white ticks show nearby footsteps.
- **Victory recap:** slow motion and a stat card at the end of the match.

## 2.0.2: longer storm split

- **Longer storm split:** 45 s telegraph (the two circles show as dotted outlines), 60 s forming at 1 damage, 90 s pinch at 1 damage, 60 s merge at 2 damage. Phases 4-7 then run as normal.
- **The merge lands somewhere new:** the 150 m circle is a random spot fully inside the 400 m circle, at least 40 m from the middle of the gap, so camping the midpoint doesn't pay off.
- **One zone where they meet:** when the two circles overlap, the edges inside the other circle disappear from the map, minimap, storm cave hologram and storm walls.

## 2.0.1: storm update

- **Storm split** in half of all matches: phases 2-3 become two 130 m circles 60-80 m apart (35 s warning, 45 s close, 45 s pinch), then they merge into the normal 150 m circle over 40 s. Damage 1, then 2 during the merge. Both circles show on the map, minimap and storm cave hologram, and each gets its own storm wall.
- **Off-centre zones** from phase 5: the next circle can slide partly outside the current one.
- **Storm Flip upgrade:** air bubbles last 15 s and show on the map. Within 20 m of the safe zone, a 5 m safe corridor joins the bubble to the zone for its last 6 s; otherwise it implodes and launches everyone inside about 8 m up and 15 m toward the zone. Storm Flips no longer stack.
- **Storm Surge:** after a shrink, if more players are alive than the cap (16 after phases 2-3, then 12, 8, 5), players below the cut-off by net damage take 12 damage every 5 s after a 20 s warning. On-screen meter. Off in solo; the host can turn it off in Settings > Other.

## 2.0.0: loot update

- **New weapons:** SMG and Revolver, alongside the AR and Pump Shotgun. Each has 5 rarities: +5% damage per tier, faster reload from Rare, tighter bloom from Epic.
- **Damage fall-off** at range for every gun. New blue **light ammo** for the SMG and Revolver.
- **Chests:** 2-3 items (3 in vault rare chests), never two of the same weapon, matching ammo with every weapon. Rolls: Weapon 49%, Heal 25%, Utility 20%, Wand 6%.
- **Knockback Grenade:** thrown like a launch pad, goes off after 1.2 s or on hitting a build or player, knocks everyone within 5 m about 6 m up and 10 m away. No damage. Drops 3, stacks to 6.
- Storm Flips can drop from Rare-or-better chests. Launch pad height trimmed to 32 m.

## 1.9.8: jump-blast toned down

- Storm wand jump-blast toned down: the launch is now 6% of the blast's strength (was 15%). A full-sprint jump-blast with the strongest Storm wand goes about 35 m/s and about 75 m. The 1-tile lift is unchanged.

## 1.9.7: jump-blast lift

- Storm wand jump-blast always lifts you at least 1 building tile (5 m) and never pushes you down. Aiming so it pushes you upward still adds more height.
- The same blast hitting you twice no longer cancels the boost (that's why it used to vanish almost instantly).
- Removed the on-screen "JUMP-BLAST" test text.

## 1.9.6: jump-blast fix

- Storm wand jump-blast fixed: the game marks a blast with the wand's ID, not yours, so the mod never knew a blast was your own. It now checks whose hand the wand is in.
- Jumps are also tracked every frame by a separate watcher, so the boost doesn't rely on the movement hook.
- "JUMP-BLAST x1.0-x3.0" shows on screen when one fires.

## 1.9.5: jump-blast fix, take 2

- **Jump-blast boost should fire now.** The mod looked for your player in a way that could miss it, so your jumps still weren't noticed. It now matches your own player directly.
- **Jump-blast logging.** Every time your own blast hits you, the game log notes whether you were in the air, whether your jump was seen and whether the boost fired, so any remaining problem can be pinned down from one test.

## 1.9.4: jumping fixed

- **You can jump again.** 1.9.2's step-by-step movement could leave the game thinking you weren't standing on the ground, and once that started you couldn't jump for the rest of the match. Now only really fast moves (being blasted) are split into steps, walking and sprinting move exactly as before, and a split move that touches the ground still counts as standing.

## 1.9.3: jump-blast fix

- **The storm wand jump-blast actually works now.** The mod only noticed your jump while something was already pushing you, so a jump made before the blast was never seen and you got a normal short push instead. Jumps are now noticed every frame, so your first blast after a jump gets the boost: the arc through the air and the skid on landing.

## 1.9.2: jump-blast arcs

- **Storm wand jump-blast reworked.** It now launches you at 15% of the blast's strength (still up to x3 when sprinting), but you keep that speed through the air: gravity curves you into an arc instead of the push fading out. When you land you skid to a stop, the speed halving every 0.1 s (about 3 tiles from top speed). Scraping along a wall still slows you quickly. The upward part of a jump-blast is capped at about 4 tiles high.
- **No more sinking into the ground.** Fast moves are done in small steps, so a big push can't carry you through the ground or a wall.

## 1.9.1: jump-blast

- **Knockback is the same at any frame rate.** Every push now halves every 0.025 s. Before, it halved every frame, so low frame rates threw you farther.
- **Storm wand jump-blast.** Jump, then hit yourself with your own storm wand blast while in the air: that push halves every 0.1 s instead, and your speed in the direction it pushes you multiplies it (x1 standing, about x2 walking, x3 at a full sprint). Once per jump. A common storm wand sprint-jump-blast goes about 43 m, a gold one about 108 m.
- **Heart wand shields stop bullets.** Gun shots stop at someone else's shield and do no damage behind it.
- **Lake camera fix.** The tinted underwater overlay no longer flickers on while wading; the lake looks the same from every angle.

## 1.9.0: storm cave intel

- The storm cave hologram now shows three lines: **purple** for where the storm wall really is right now, **white** for the next circle (the one on everyone's map), and **yellow** for the circle after that, which only the cave can show. The storm now picks each circle one phase early so the yellow one is always right.
- A radar machine in a corner of the storm cave: a zoomed-in map of the slope around the crack under the green sweep. It only sees players within 50 m of the crack.
- Storm Flip bubbles are twice as big: 20 m across.
- Opening the mod settings (F2) in a match now writes every wand's real spell stats to the game log.

## 1.8.9: stacking fixes

- Launch pads and Storm Flips now stack properly: the one in your hands pulls in matching ones from any slot, up to 3.
- Full potions stack to 2.

## 1.8.8: the storm cave

- **Storm cave on Winter Mountain:** a narrow crack in the mountain's side with a faint purple glow. Walk into it to slip through sideways (the screen squeezes shut, then opens inside). Walk back into the crack at the end of the passage to get out.
  - A storm-lit ice cavern: purple crystals, icicles, creeping mist, a storm vortex on the ceiling and lightning flashes.
  - A hologram of the island over a stone table: the storm now in white, the next circle in yellow, and the cave as a red dot.
  - A gold chest that always has a gold (legendary) storm wand.
  - A pedestal with 3 Storm Flips, the only ones in the match.
- **Storm Flip** (new throwable, stacks to 3): aim and throw like a launch pad. Where it lands a bubble grows to 10 m across over 4.5 s, holds 10 s, then collapses.
  - Thrown into the safe zone: a purple storm bubble. Anyone inside takes 2 damage a second.
  - Thrown into the storm: a blue air bubble. Anyone inside takes no storm damage.
- **Stronger storm:** a tall swirling purple wall with lightning flickers marks the storm's edge from far away. Inside the storm: a heavier purple tint, fog, crackling, and the screen edges pulse with each hit.

## 1.8.7: tweaks

- Launch pads stack up to 3 in one slot (shown as x2, x3), and only 7% of chests have one. The middle gold vault chest still always does.
- Generators drain your mana 1 every 0.1 s down to 0 instead of all at once.
- While drinking a potion you can't sprint and you walk at 60% speed.
- The big map shows each area's name (the areas are shuffled every match, so the names follow them).
- The vault and lake room radars face into the room, and are bigger and brighter.

## 1.8.6: launch pads and hideout gadgets

- **Launch pad** (new item, 15% from any chest; the middle gold vault chest always has one). Hold fire to aim (an arc and a ghost pad show where it lands), let go to throw. It lasts 30 seconds. Step on it to fly about 40 m up; the glider opens by itself at the top. No weapons until you land, and the glider isn't forced open near the ground.
- **Energy from chests:** every chest drops a glowing crystal worth 30 building energy. Walk over it to pick it up.
- **Quick build keys:** the Wall key (Z) turns build mode on with the wall picked; Slot 1 (1) while building goes back to your first item.
- **Lake hatch** moved under the stilt house.
- **Lake water:** the camera stays just above the surface while you're in the water, so the lake keeps its crystal look instead of turning to fog.
- **Generator** in the vault and the lake room: press E to start it and every 30 s to keep it going. While it runs, the storm doesn't hurt anyone in that room. Whoever fuels it has their mana held at 0, and it only starts coming back 10 s after the generator stops.
- **Radar** in a corner of both rooms: a green sweep covering that whole area. Players only show (or move) when the sweep line passes them.
- **Loot shelf** in both rooms: every minute, if it's empty, it gets ammo or 30 energy.
- **Periscope** in the lake room: press E to look out over the lake from above the hut (E or Esc to stop).

## 1.8.5: vault fixes

- The mine opening only pulls you in when you walk into the black opening itself, not when you're just nearby.
- The vault's teleporter was inside a pillar; it's now in the open.
- More vault chests: 3 rare and 6 normal.
- Chests throw items to the front and away from walls, so items no longer get stuck in walls (all chests, for every player).
- The room under the lake is bigger (30×30) with a 22×22 glass ceiling that shimmers like water. While you're inside, the lakebed is hidden so you can see the water and anyone wading above.

## 1.8.4: the secret vault

- **Secret vault.** Walk into the black mine opening at the top of the rail ramp in Cavernous Cliffs to enter a mine tunnel that leads to a vault.
  - 2 rare chests: 3 items each, blue or better, more wands, big potions and ammo.
  - 3–4 normal chests and some ammo boxes.
  - Walk into the daylight at the end of the tunnel to get back out.
- **Teleporter.** Stand on the vault's pad for 1 second to go to a hidden room under the lake by the middle stilt hut in Lake of Mana, and back. Anyone nearby sees the swirl and hears it.
- **Lake room.** Has a glass ceiling, so you can watch anyone wading through the lake above. Get in or out through a hatch beside the hut's ramp.
- Fixed: the storm did no damage if you were outside the circle without walking out through its edge (e.g. landing outside it, or standing on high ground).
- Fixed: the mouse stayed locked after you were eliminated.

## 1.8.3: update check reads its file properly

- The update check could reach GitHub but couldn't read the version file ("latest.json didn't make sense"). It now reads it with its own reader.
- Copies on 1.8.2 or older need this version once by hand; after that, updates install from the menu.

## 1.8.2: updater fix

- The update check now always runs and shows its result at the bottom left of the menus ("up to date", "couldn't check" with the reason), with a **Check for updates** button.
- It tries again when you return to the menu after a failed check, and gives up on a stuck check after 20 seconds.
- Copies on 1.8.0 or 1.8.1 can't update themselves (their checker never started): they need this version once by hand.

## 1.8.1: camera and icon fixes

- Fixed the camera shaking when it was pulled in by walls, builds or the ground.
- You can now look straight down.
- Gun icons on the item bar are much bigger: they fill the slot, side-on, lit like the other items.

## 1.8.0: guns, loot and healing

- **Guns.** Assault rifle and pump shotgun in grey, green, blue, purple and gold.
  - Hitscan bullets with bloom, which grows while firing, moving or in the air. Headshots count above the neck.
  - **AR:** magazine 30, 0.15 s between shots, 2.5 s reload.
  - **Shotgun:** magazine 5, 0.9 s between shots, 10 pellets. Loads one shell every 0.5 s, and shooting stops the reload.
    - Full damage out to 7 m, falling to 35% at 22 m. Nothing past 30 m.
  - Damage by rarity, grey to gold:

    | Gun | Body | Head |
    |---|---|---|
    | AR | 5/5/6/6/7 | 8/8/9/10/11 |
    | Shotgun (all pellets) | 20/21/22/23/24 | 30/32/33/35/36 |

  - Bullets damage builds as well as players.
  - R reloads (rebindable; shares R with build Rotate).
  - Detailed models in the hand, on the ground (glow, plus a beam for blue and up) and on the item bar.
  - Tracers, muzzle flash and light, sparks, dust, bullet holes, shell casings and a shotgun pump. Gun sounds and a headshot ding.
  - HUD: magazine and reserve, a crosshair that opens with bloom, and a reload bar.
- **Ammo.** AR ammo comes in boxes of 60, shells in boxes of 10. Walk over a box to take it. You can carry at most 250 of each.
- **Chests** drop 2-4 items, plus ammo most of the time. Guns are most of the loot, then potions. Wands are rare: only Storm, Vortex and Heart.
- **Potions heal over time.** One click starts drinking, and the potion is used up right away. Full and half take 5 s, quarter 3 s, mini 2 s. Letting go or taking damage doesn't stop it. Switching items does.
- **Storm:** 1 s of grace each time you enter it.
- **Damage numbers.** Hits on the same player add up into one big number above their head, shown through walls. It fades and resets 1 s after the last hit. Yellow for headshots.
- **Auto-update.** At the main menu the game checks for a newer mod version. Click **Update** and it downloads it, checks it, closes, installs it and opens again.
- Only players on the same mod version are matched together.

## 1.7.3: camera

- **Camera collision:** the third-person camera no longer passes through walls, builds or the ground. With your back to a wall you're close to first person, and your own body hides so it doesn't block the view (its shadow stays).
- **Look up:** you can look almost straight up (88 degrees, was 65).

## 1.7.2: storm screen and full map

- The purple storm screen now shows exactly while you're taking storm damage. Before, it could come on near the storm's edge without any damage.
- The full map (M) now shows the next circle, the storm edge and the guide line.

## 1.7.1: edit grid fit

- The edit grid fits the piece: sized to the build cell and sitting right on its face.
- Stairs tiles follow the stairs' walking surface, and edited stairs keep their slope.
- Nicer tiles: rounded, see-through, with a bright rim. The tile you aim at pulses, and tiles pop in when you start editing.
- Edited pieces keep their texture like the originals.

## 1.7.0: editing builds

Editing of your own walls, floors and stairs.

- **Edit:** look at one of your pieces and press **G**. Blue tiles appear: 3×3 on walls, 2×2 on floors and stairs. Click or drag to select tiles; selected tiles turn grey and are cut out. Press **G** again to confirm. **Right-click** resets the piece, **Esc** cancels. Other players' pieces flash red.
- **Walls** (tiles numbered 1-9 like a keypad):
  - one tile in the top or middle row: window;
  - middle and bottom of one column: door, which opens and closes with **E** for anyone and swings away from you; add the top tile for a tall door;
  - any 3-tile corner (1-2-4, 2-3-6, 4-7-8, 6-8-9): peanut butter, cutting the wall diagonally in half;
  - a 2×2 bottom corner: half arch;
  - the bottom two rows: arch;
  - anything else: square holes where you cut.
- **Floors:** each cut tile is a quarter hole.
- **Stairs:** drag across two tiles to turn the stairs that way. Drag along the way they go for half-width stairs. Drag an L over three tiles for corner stairs with a landing.
- **Settings > Editing:** rebind the keys, **Simple edit** (G cycles door, window, half wall, arch, peanut butter, whole) and **Auto-confirm** (the edit applies when you let go of the mouse).
- Edits are shared with everyone in the match, including players who join late.

## 1.6.5: menu, HUD and map fixes

- The settings window is solid and no longer overlaps the exit menu or Options panel.
- The Settings button sits inside the exit menu.
- Storm panel lines no longer overlap or get cut off.

## 1.6.4: glider close and reopen

- While dropping, Space closes the glider so you freefall again, and opens it again, as often as you like. Once you're 120 above the ground it opens by itself and stays open.

## 1.6.3: storm high up

- The screen no longer turns purple when you're high above the safe zone (dropping, gliding, tall builds), and you don't take storm damage up there. Only your distance from the centre counts.

## 1.6.2: crash fix

- Fixed the crash when pressing 3 and the crash during the drop.

## 1.6.1: fixes

- Settings moved into the game's menus.
- Z / X / C build wall / floor / stairs.
- Crash guard: an error in the player's per-frame code is logged and the game keeps running instead of shutting down.

## 1.6.0: glider drop and inventory

Everyone in the match needs this version.

| Time | What happens |
|---|---|
| 0:00–0:20 | Place your pin on the map |
| 0:20 | You spawn 450 above your pin (was 150) |
| 0:20–0:50 | Drop: freefall, then the glider, which opens by itself 120 above the ground or earlier with Space. No storm shows. |
| 0:50 | Phase 1 starts and the first circle appears |

- The glider is an orange and white paraglider that unfolds, banks into turns and folds away on landing. Everyone sees everyone's glider.
- No fall damage and no redeploy.
- Pickups go to your first open slot or top up a matching potion stack, and only swap with what you're holding when all 5 slots are full.
- Picking something up in build mode no longer replaces the build wand.
- **Tab** opens the inventory: click a slot, then another, to swap them.
- Storm panel: "Pick your landing spot", then "Dropping", then the phase, with seven phase boxes and the current damage and circle size.

## 1.5.0: settings screen

- **Key bindings** for movement, combat, building and other controls. Red means two actions share a key.
- **Mouse & view:** sensitivity (0.1x to 4x), invert Y and field of view (50 to 120).
- Build pieces default to Z (wall), X (floor), C (stairs). Controls help moved to F1.
- Settings are saved and kept between games.

## 1.4.0: HUD

- **Damage numbers** over the players you hit, and your match total on the end screen.
- **Kill feed** on the right, your eliminations in yellow.
- **Storm panel** at the top, e.g. "Phase 3/7 · closes in 0:42", plus how far the safe zone is when you're outside it.
- **FPS and ping** top left. F3 hides or shows them.

## 1.3.0: map and fixes

- The map and minimap show the storm's current edge as a purple circle, and the next circle as a white ring.
- Esc closes the big map.
- Fixed error spam from the build wand when you're outside the build grid.

## 1.2.0: slower early storm

- Phases 1-3 give more time to loot and set up: phase 1 waits 120 s and closes over 120 s, phase 2 waits 90 s and closes over 75 s, phase 3 waits 60 s.

## 1.1.0: solo mode

When you're the only player in a match:

- The drop starts after 15 seconds instead of waiting for a second player.
- You can't win; only the storm or falling off the island ends your run.
- "Solo mode" shows at the top, and the end screen shows how long you survived and the storm phase you reached.

Also: the storm clock starts when the drop begins, and modded copies from different versions don't share matches.

## 1.0.0: storm

The storm runs in seven set phases, shows the next circle ahead of time and closes completely.

| Phase | Wait | Closing time | Width after | Damage per tick |
|---|---|---|---|---|
| 1 | 120 s | 120 s | 800 | 1 |
| 2 | 90 s | 75 s | 500 | 1 |
| 3 | 60 s | 45 s | 300 | 2 |
| 4 | 30 s | 30 s | 150 | 3 |
| 5 | 20 s | 30 s | 75 | 5 |
| 6 | 10 s | 20 s | 25 | 5 |
| 7 | 10 s | 15 s | 0 | 10 |

- The next circle shows on the map and minimap as soon as the previous one finishes closing, with a line pointing to it while you're outside.
- The host picks each circle, so everyone sees the same storm.
- Modded and unmodded copies are kept in separate matches.
