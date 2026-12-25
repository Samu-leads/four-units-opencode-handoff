# Capybara Tank: Blender build instructions for OpenCode
Read BUILD-GUIDE, this, every picture. Image model.
## Which source wins
CUSTOM skeleton/pivots in this file win, 01_front look wins, parts table sizes win. No KayKit base/setup_unit.
## Where to find everything
|Target|`units/capybara-tank/images/00_target.png`|approved capybara head/banner|
|Images|`units/capybara-tank/images/01_front.png` to `07_palette.png`|views/head/parts/cannon+projectile/palette|
|Build guide|`kaykit/tools/BUILD-GUIDE.md`|read full first|
|Tools|`kaykit/tools/unit_kit.py`, `check_unit.py`, `preview_unit.py`|build/check/preview; setup_unit does not apply CUSTOM|
|Example|`units/shark-troopers/build_shark.py`|script example|
|Body guides|`kaykit/tools/body-guide-medium.png`, `body-guide-large.png`|style/proportion only, no base|
|Example instructions|`kaykit/tools/EXAMPLE-shark-README.md`|detail only|
|Folder|`units/capybara-tank/`|output|
## Unit
Capybara Tank (Brad internal), one tank cloned squad4, 3 elixir cap2, heavy frontline/artillery, shoots explosive mini capybara souls from cannon, ground slam close. Brave magical chaotic. CUSTOM vehicle/animal, finished metres no scale: height **2.60m ear tips**, hull width2.40, hull length3.40, cannon tip to rear4.60. 3000 triangles tank+projectile, aim2200. Z up faces -Y, left+X, ground0.
## Design
Chunky Toy Low-Poly Mobile Strategy Shark style. Giant orange-brown capybara head is turret front/top, round ears, big black eyes, broad muzzle nostrils, purple glowing mouth/teeth. Cream/tan armoured hull, purple/gold triangular front banner cute capybara emblem, gold bolts, dark tracks/wheels, central dark cannon below chin purple glowing muzzle. Cannon fires visible mini capybara projectile: brown body, head low, ears flat, legs retracted tucked under body, green dome helmet/crest, saddle, eye/nose/tooth. Not a shell.
## Colours
#C47A35 capybara orange; #8A552E dark brown muzzle/tracks shade; #E8DCC2 cream hull; #5B2A86 purple banner; #D9A441 gold trim/bolts/emblem; #333A42 cannon/tracks; #B33AFF purple glow mouth/muzzle; #3F7A3E projectile helmet. Palette exact.
## Images
00 target head/banner. 01 front authoritative cannon toward camera. 02 left facing left cannon length/tracks. 03 back head/hull, ignore duplicated front banner on rear: rear plain hatch, small purple panel only. 04 head row. 05 crops parts. 06 cannon crop + mini capybara projectile side diagram legs retracted head low, dimensions win. 07 palette.
## Joint positions
CUSTOM simple skeleton 30fps bones: root0,0,0; hull0,0,0.75; turret_head0,0.25,1.55; cannon0,-0.55,1.35 pivot; muzzle0,-2.05,1.35; track_l0.95,0,0.45; track_r-0.95,0,0.45; banner0,-1.62,0.95; ear_l0.72,0.25,2.35; ear_r-0.72,0.25,2.35; projectile_spawn0,-2.15,1.35. One bone per moving part.
## Parts table
Finished metres size X/Y/Z centre. Head side outline nose-back y,z,thick: nose-1.05,1.75,.55 muzzle-0.85,1.95,.85 forehead-0.45,2.35,1.05 ear top0.15,2.60,.28 head back0.85,2.05,1.15 jaw0.45,1.35,.95.
|Part|Shape|Size|Centre|Colour|Bone|
|---|---|---|---|---|---|
|hull|bevelled armoured box sloped front|2.05,3.30,0.95|0,0,0.82|cream|hull|
|track_L/R whole|one rounded track loop each, wheels texture/raised discs|0.48,3.45,0.92|±0.98,0,0.46|dark/brown/gold|track_l/r|
|fenders|flat bevelled strips|2.45,3.35,0.16|0,0,1.02|cream|hull|
|front_banner|triangular purple cloth/plate gold border capybara emblem texture|1.25,0.08,0.95|0,-1.68,0.88|purple/gold|banner|
|rear_hatch|plain bevelled panel|1.20,0.08,0.70|0,1.68,0.90|cream/purple small|hull|
|turret_ring|cylinder|1.55,1.55,0.28|0,0.25,1.38|dark/gold|turret_head|
|capybara_head|huge rounded block cheeks|1.72,1.75,1.25|0,0.18,1.98|orange|turret_head|
|muzzle|broad rounded box nostrils|0.88,0.55,0.72|0,-0.78,1.82|brown|turret_head|
|mouth_glow|purple open mouth teeth|0.78,0.18,0.34|0,-0.92,1.48|purple/white teeth texture|turret_head|
|eyes|black discs highlights|0.24,0.08,0.28|±0.55,-0.72,2.12|black/white|turret_head|
|ear_L/R|round disc inner|0.42,0.18,0.42|±0.72,0.25,2.42|orange/brown|ear_l/r|
|cannon|separate barrel below chin|0.34,1.65,0.34|0,-1.35,1.35|dark/purple muzzle|cannon|
|gold_bolts|raised discs front/sides|0.18,0.08,0.18|±0.78,-1.70,1.05|gold|hull|
|mini_capybara_projectile|separate stretched body head low legs retracted helmet saddle|0.55,1.25,0.55|spawn0,-2.15,1.35|brown/green|projectile_spawn|
## Weapon
Cannon separate object origin pivot at turret/chin mount, barrel tip +Z own space then orient forward -Y in scene, no cutting edge. Length1.65 diameter0.34 muzzle ring0.46 purple glow disc. Attach parent cannon bone, do not use hand attach_weapon (CUSTOM no hand); if unit_kit helper supports bone use it, report. Mini capybara projectile separate object origin body centre, head/front +Z own space, legs retracted flat under body, ears flat, head low aligned body, green helmet. Game spawns at muzzle, visible slower arc, explosive soul impact. Include projectile in glb as separate object/animation visibility or second glb if checker/guide requires, report exact.
## Animations table
Hand-made CUSTOM 30fps. idle1.2 loop: start neutral, mid head bob/ears twitch/banner sway, end neutral. move1.0 loop: tracks rotate/scroll texture, hull bob, head steady. attack1.6: start aim cannon up slight, mid0.55 recoil hull back purple flash mini capybara exits muzzle, end cannon return reload mouth glow. reload1.4: cannon dip, head chew/glow pulse, new mini capybara silhouette loads. slam1.1: hull rises front, drops, dust/shockwave game effect, tracks squash. hit0.6: hull shake head wobble. death2.0: cannon droop, head tilt, tracks stop, banner fall, purple soul glow fade, lies stable no floor clip.
## Setup command
CUSTOM: setup_unit.py does not apply. New Blender file 30fps, write build script below, output work/start.blend by script if guide allows.
## Build steps
1 BUILD-GUIDE full then build_shark.py. 2 instructions/images. 3 write `units/capybara-tank/build_capybara_tank.py` unit_kit where applicable, CUSTOM skeleton. 4 unpainted head/cannon/tracks first improve3x. 5 stop show unpainted next design differences approval. 6 colours cannon projectile animations export checker:
```bash
/Applications/Blender.app/Contents/MacOS/Blender -b --factory-startup --python-exit-code 1 --python kaykit/tools/check_unit.py -- --file units/capybara-tank/work/capybara-tank.glb --height 2.60 --weapon cannon
```
No blade. Fix FAIL, show finished, say not right/Godot untested.
## What makes this unit look right
Giant capybara head turret, round ears/big eyes/purple mouth, cream hull purple-gold banner, dark tracks, central purple cannon, mini capybara projectile legs tucked head low. Mood brave magical chaotic cute. Side: muzzle/head high front, cannon long forward, low long hull/tracks.
