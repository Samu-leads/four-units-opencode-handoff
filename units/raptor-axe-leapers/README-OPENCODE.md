# Raptor Axe Leapers: Blender build instructions for OpenCode
Read BUILD-GUIDE, this, every picture.
## Which source wins
01_front/02_left look and bipedal pose win, parts table sizes, custom skeleton bones below. FAIL if quadruped/horse/forelimbs touch ground.
## Where to find everything
|Target|`units/raptor-axe-leapers/images/00_target.png`|approved leap axe included|
|Images|`units/raptor-axe-leapers/images/01_front.png` to `07_palette.png`|front/left/back/heads/parts/axe/palette|
|Weapon compare|`kaykit/adventurers/Assets/gltf/axe_2handed.gltf`|axe grip/size|
|Build guide|`kaykit/tools/BUILD-GUIDE.md`|full first|
|Tools|`kaykit/tools/unit_kit.py`, `check_unit.py`, `preview_unit.py`|build/check; setup_unit does NOT apply CUSTOM|
|Example|`units/shark-troopers/build_shark.py`|script style|
|Body guides|`kaykit/tools/body-guide-medium.png`, `body-guide-large.png`|not used CUSTOM|
|Example instructions|`kaykit/tools/EXAMPLE-shark-README.md`|detail only|
|Folder|`units/raptor-axe-leapers/`|output|
## Unit
Raptor Axe Leapers squad4 cost3 Lizard Kingdom fast cavalry flankers, fastest frail, Leap Charge rear/flank chop retreat. One rider+raptor model cloned4. CUSTOM mount+rider no KayKit base, build finished metres scale1. Total height **3.40m rider head top**, raptor head2.55, saddle2.05, nose-tail length4.40. 3000 tris incl axe aim2200-3000. Faces -Y, Z up, left+X.
## Design
Chunky Toy Low-Poly Mobile Strategy Shark style. Tall lean teal bipedal raptor, two huge springy hind legs only, small forelimbs tucked chest off ground, cream belly/throat, long tail dark back spikes, yellow eyes orange claws. Emerald lizard-man rider long snout yellow eyes, bronze/gold armour collar pauldrons, tan saddle/saddlebags brown straps boots. Huge grey axe brown handle right hand.
## Colours
#1FA67A teal raptor/rider; #0E6B4F dark teal shadows/spikes tint; #F0E2B6 cream belly; #26343B spikes eyes; #C9972B bronze armour; #8A5A33 saddle handle boots; #FFD23F eyes claws; #8A94A6 axe blade. Palette exact.
## Images
00 approved leap axe. 01 front neutral bipedal empty rider hands. 02 left facing left authoritative side, forelimbs tucked. 03 back tail/saddle. 04 raptor+rider heads. 05 target crops rider/saddle/raptor/leg. 06 axe crop front/edge dimensions win. 07 palette. Mismatch front tail side, centre behind; parts crops small.
## Joint positions
CUSTOM bones metres finished: root0,0,0; raptor_hips0,0.25,1.75; raptor_spine0,-0.25,2.05; raptor_neck0,-0.95,2.35; raptor_head0,-1.25,2.50; tail_01 0,0.85,1.80; tail_02 0,1.65,1.65; tail_03 0,2.35,1.55; hind_upper.l0.34,0.20,1.70; hind_lower.l0.38,0.05,0.95; hind_foot.l0.38,-0.10,0.18; fore_upper.l0.30,-0.72,1.95; fore_lower.l0.34,-0.82,1.62; saddle0,0,2.10; rider_hips0,0,2.25; rider_spine0,0,2.62; rider_head0,-0.05,3.15; rider_upperarm.r-0.34,0,2.78; rider_lowerarm.r-0.58,-0.10,2.72; rider_handslot.r-0.78,-0.18,2.70; mirror left legs/arms +X. One bone per moving part.
## Parts table
Finished metres whole hind leg/arm one piece thickness hind hip0.52 knee0.42 ankle0.30, rider arm shoulder0.24 elbow0.21 wrist0.18. Raptor head side outline nose-back y,z,thick: nose-1.72,2.48,0.22 jaw-1.45,2.38,0.34 eye-1.28,2.58,0.42 skull-1.02,2.62,0.48 neck-0.78,2.42,0.52 spikes-0.55,2.55,0.30. Rider head: snout-0.42,3.12,0.18 eye-0.22,3.24,0.30 skull0.02,3.34,0.38 back0.24,3.18,0.36 jaw0.05,3.02,0.30 collar0.10,2.92,0.42.
|Part|Shape|Size|Centre|Colour|Bone|
|---|---|---|---|---|---|
|raptor_torso|lean tapered barrel cream belly|0.78,1.55,0.95|0,-0.15,1.95|teal/cream|raptor_spine|
|raptor_neck_head|long snout head|0.48,1.05,0.55|0,-1.25,2.48|teal/cream|raptor_head|
|back_spikes|dark triangular row neck-tail|0.10,2.90,0.28|0,0.55,2.18|dark|spine/tail blend|
|tail|long tapered 3 sections|0.42,2.30,0.48|0,1.45,1.70|teal/cream|tail_01-03|
|hind_leg_L/R whole|springy thigh shin foot orange claws|0.46,0.72,1.78|±0.37,0.05,0.90|teal/yellow claws|hind upper/lower/foot blend|
|forelimb_L/R whole|small tucked arm claws off ground|0.22,0.42,0.62|±0.34,-0.78,1.78|teal|fore upper/lower|
|saddle_bags|tan saddle side bags straps|0.92,0.78,0.55|0,0,2.08|tan/brown|saddle|
|rider_torso|armoured torso|0.58,0.46,0.72|0,0,2.58|emerald/bronze|rider_spine|
|rider_head|long snout gold collar|0.44,0.62,0.52|0,-0.08,3.16|emerald/gold|rider_head|
|rider_arm_L/R whole|one piece pauldron|0.72,0.26,0.26|±0.52,-0.05,2.74|emerald/bronze|upper/lower blend|
|rider_leg_L/R whole|bent riding leg boot stirrup|0.30,0.55,0.78|±0.42,-0.05,2.02|tan/brown|rider leg bones|
|axe|separate below|1.55 long|right grip|grey/brown|handslot.r|
## Weapon
Huge axe separate origin grip, tip/top +Z, cutting edge -X. Length1.55 handle diameter0.09 blade0.72 tall0.52 wide0.08 thick. Right rider hand compare axe_2handed. attach_weapon() unit_kit if compatible custom handslot else parent bone same orientation report; standing edge down/forward, landing chop edge first. Axe included idle/run/leap.
## Animations table
CUSTOM hand-made 30fps snappy squash stretch. idle1.07 loop breathing tail sway forelimbs tucked; move/run0.67 loop two hind legs alternating long strides tail counterbalance rider bounce axe ready, forelimbs never ground; leap_charge1.10 crouch0-0.25 launch0.35 airborne legs tucked tail stream rider axe raised, land0.95; attack/land_chop0.93 axe raised start, chop hit0.55 confirm, recover; hit0.67 raptor/rider jolt; death1.33 fall side legs fold tail floor rider slump axe drops beside, no floor clip.
## Setup command
CUSTOM setup_unit.py does not apply. Start new Blender file 30fps finished metres custom skeleton. No KayKit character/clips.
## Build steps
BUILD-GUIDE+build_shark, instructions/images, write build_raptor_axe_leapers.py unit_kit where applies, unpainted raptor/rider heads first improve3x verify bipedal, stop unpainted next design approval, colours axe animations export checker:
```bash
/Applications/Blender.app/Contents/MacOS/Blender -b --factory-startup --python-exit-code 1 --python kaykit/tools/check_unit.py -- --file units/raptor-axe-leapers/work/raptor-axe-leapers.glb --height 3.40 --weapon axe --blade
```
Fix FAIL show finished/Godot untested. If checker assumes KayKit rig report exact error, still export/check manually height/tris/anims.
## What makes this unit look right
Tall bipedal teal raptor two hind legs, tucked forelimbs, cream belly long spiked tail, lizard-man gold armour, tan saddle, huge axe. Brave reckless mood. Side: long snout, arched neck, rider high, springy hind leg, tail straight back.
