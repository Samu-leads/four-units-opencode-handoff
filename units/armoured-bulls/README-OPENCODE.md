# Armoured Bulls: Blender build instructions for OpenCode
Read BUILD-GUIDE, this, every picture.
## Which source wins
Skeleton joints, 01_front look, parts sizes. Thicker not longer.
## Where to find everything
|Target|`units/armoured-bulls/images/00_target.png`|bull hammer tower shield|
|Images|`units/armoured-bulls/images/01_front.png` to `07_palette.png`|views/head/parts/weapon/palette|
|KayKit|`kaykit/adventurers/Characters/gltf/Barbarian_Large.glb`|LARGE guide remove|
|Original|`kaykit/adventurers/SOURCE/Barbarian_Large.blend`|read-only|
|Samples|`kaykit/adventurers/Samples/`|shape|
|Weapon compare|`kaykit/adventurers/Assets/gltf/axe_1handed_Large.gltf`, `shield_round_barbarian_Large.gltf`|hammer/shield grip size|
|Animations|`kaykit/character-animations/Animations/gltf/Rig_Large/`|Idle_A, Walking_A, Running_A, Melee_1H_Slash, Melee_2H_Slam, Melee_Blocking, Melee_Block_Attack, Hit_A, Death_A|
|Build guide|`kaykit/tools/BUILD-GUIDE.md`|full first|
|Tools|`kaykit/tools/setup_unit.py`, `unit_kit.py`, `check_unit.py`, `preview_unit.py`|setup/build/check|
|Example|`units/shark-troopers/build_shark.py`|finished|
|Body guides|`kaykit/tools/body-guide-medium.png`, `body-guide-large.png`|large used|
|Example instructions|`kaykit/tools/EXAMPLE-shark-README.md`|detail only|
|Folder|`units/armoured-bulls/`|output|
## Unit
Armoured Bulls one soldier cloned squad4 tank frontline, hammers body/tower shields Brace, advance under artillery, attack-move not freeze. LARGE Rig_Large Barbarian_Large tail, wide shoulders long arms. Finished height **2.90m horn tips**, unscaled design4.39m scale**0.66**. 3000 tris incl hammer+shield.
## Design
Chunky Toy Low-Poly Mobile Strategy Shark style. Brown bull man cream curved horns gold crown plate ears square tan muzzle black square eyes stern, gold chestplate pauldrons arm guards belt skirt knee guards, brown body legs dark split hooves tail tuft. Right huge gold hammer brown handle, left tall gold tower shield bull-head emblem.
## Colours
#8A4B2A brown body; #E8DCC8 horns; #D9A441 gold armour hammer shield; #C98A5A muzzle; #111820 eyes nostrils; #3A2A24 hooves; #6B3F22 hammer handle tail; #F2C14E bright gold trim emblem. Palette exact.
## Images
00 target hammer+shield. 01 front empty hands authoritative. 02 left profile tail near arm camera. 03 back tail/armour. 04 head row. 05 target crops parts. 06 hammer+shield front/edge crops dimensions win. 07 palette. Mismatch head blockier in back, follow01/04; shield emblem relief simplify.
## Joint positions
Rig_Large before scale mirror right: hips0,0,1.041 spine0,0,1.425 chest0,0,2.175 head0,0,3.316 upperarm.l0.884,0,2.674 lowerarm.l1.464,0.033,2.674 wrist.l2.087,0,2.674 hand.l2.264,0,2.674 handslot.l2.495,0,2.536 upperleg.l0.342,0,1.269 lowerleg.l0.342,-0.016,0.700 foot.l0.342,0.037,0.290 toes.l0.342,-0.193,0.052 tail_01 0,0.51,1.28 tail_02 0,1.28,1.10.
## Parts table
Large metres before0.66 scale. Whole arm/leg one piece thickness arm shoulder0.72 elbow0.62 wrist0.52 leg hip0.72 knee0.64 ankle0.54. Head side outline nose-back y,z,thick: muzzle-0.78,3.55,0.42 nose top-0.70,3.78,0.55 forehead-0.45,4.05,0.80 crown0,4.22,0.90 horn tip0.25,4.39,0.28 back head0.55,3.80,0.95 jaw0.35,3.35,0.70.
|Part|Shape|Size|Centre|Colour|Bone|
|---|---|---|---|---|---|
|pelvis_skirt|gold belt skirt panels|1.35,1.0,0.85|0,0,1.35|gold/brown|hips|
|torso|huge barrel gold chestplate|1.55,1.05,1.35|0,0,2.15|brown/gold|blend hips/spine/chest|
|pauldron_L/R|layered gold shell|0.75,0.8,0.6|±0.95,0,2.75|gold|chest|
|head|blocky bull head|1.05,0.95,1.0|0,-0.05,3.72|brown|head|
|muzzle|square tan box nostrils|0.72,0.45,0.48|0,-0.62,3.58|tan/black|head|
|horn_L/R|curved cream tapered top4.39|0.75,0.55,1.05|±0.72,0,4.02|cream|head|
|crown_ears|gold plate + ears|1.15,0.5,0.45|0,0,4.12|gold/brown|head|
|arm_L/R whole|one huge piece gold guards|1.45,0.68,0.68|±1.55,0,2.674|brown/gold|blend upper/lower|
|hand_L/R|mitten fist|0.52,0.45,0.5|±2.32,0,2.62|brown|hand|
|leg_L/R whole|one thick piece gold knee|0.68,0.78,1.05|±0.36,0,0.72|brown/gold|blend upper/lower|
|hoof_L/R|split dark hoof|0.58,0.85,0.38|±0.36,-0.12,0.19|dark|foot|
|tail|thin tail tuft|0.28,1.15,0.65|0,0.95,1.05|brown|tail_01/02 blend|
|hammer|separate below|1.85 long|right grip|gold/brown|handslot.r|
|tower_shield|separate tall shield|1.25x2.65|left grip|gold|handslot.l|
## Weapon
Hammer separate origin grip, head tip+Z, striking face -X. Length1.85 before scale handle1.15 dia0.16 head0.85x0.62x0.62 gold. Right handslot.r compare axe_1handed_Large. Tower shield separate origin grip centre back, top+Z face forward after attach, 1.25 wide2.65 tall0.16 thick bull emblem relief, left handslot.l compare shield_round_barbarian_Large. attach_weapon() unit_kit both never hand; hammer standing head forward face down, strike face first. Shield brace front body.
## Animations table
30fps idle Idle_A1.97 loop shield front hammer low; move Walking_A1.07 loop advance shield wall, run Running_A1.07; attack Melee_1H_Slash1.57 hammer hit~0.85 confirm; slam Melee_2H_Slam2.83 special hit~1.60 shield stays left report if pose breaks; brace Melee_Blocking1.07 loop; block_attack Melee_Block_Attack1.03; hit Hit_A0.70; death Death_A1.67 tail/shield floor check.
Clips Idle_A,Walking_A,Running_A,Melee_1H_Slash,Melee_2H_Slam,Melee_Blocking,Melee_Block_Attack,Hit_A,Death_A
## Setup command
```bash
/Applications/Blender.app/Contents/MacOS/Blender -b --factory-startup --python-exit-code 1 --python kaykit/tools/setup_unit.py -- --character Barbarian_Large --scale 0.66 --tail --clips Idle_A,Walking_A,Running_A,Melee_1H_Slash,Melee_2H_Slam,Melee_Blocking,Melee_Block_Attack,Hit_A,Death_A --out units/armoured-bulls/work/start.blend
```
## Build steps
BUILD-GUIDE+build_shark, instructions/images, setup build_armoured_bulls.py unit_kit, unpainted head/horns/shield silhouette first improve3x, stop unpainted next design approval, colours hammer shield animations export checker:
```bash
/Applications/Blender.app/Contents/MacOS/Blender -b --factory-startup --python-exit-code 1 --python kaykit/tools/check_unit.py -- --file units/armoured-bulls/work/armoured-bulls.glb --height 2.90 --weapon hammer
```
No blade hammer blunt. Fix FAIL finished not right/Godot untested.
## What makes this unit look right
Cream horns, square bull muzzle, gold armour, huge hammer, tall tower shield bull emblem, dark hooves tail. Stubborn tank mood. Side: muzzle block, horn curve up, massive chest/pauldron, tail behind.
