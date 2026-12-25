# Volcano Tortoise Mortar: Blender build instructions for OpenCode

Read `kaykit/tools/BUILD-GUIDE.md` first, then this file and every image. Use an image-capable model.

## Which source wins

This is a CUSTOM animal, no KayKit skeleton. `images/01_front.png` decides look, `02_left.png` decides length/cannon angle, parts table decides finished sizes. Target `00_target.png` decides detail feel. Cannon must point forward, head up.

## Where to find everything

| File | Path | Use |
|---|---|---|
| Target | `units/volcano-tortoise-mortar/images/00_target.png` | Samuel selected volcano tortoise, cannon/fireball included |
| Images | `units/volcano-tortoise-mortar/images/01_front.png` to `07_palette.png` | front/left/back/head/parts/weapon/palette |
| Build guide | `kaykit/tools/BUILD-GUIDE.md` | read full, shape/colour/check rules |
| Tools | `kaykit/tools/setup_unit.py`, `unit_kit.py`, `check_unit.py`, `preview_unit.py` | setup does not apply CUSTOM; use unit_kit/check/preview where guide says |
| Example script | `units/shark-troopers/build_shark.py` | finished build script example |
| Body guides | `kaykit/tools/body-guide-medium.png`, `body-guide-large.png` | not used, CUSTOM animal |
| Example instructions | `kaykit/tools/EXAMPLE-shark-README.md` | earlier detail only |
| Unit folder | `units/volcano-tortoise-mortar/` | output |

Everything in `kaykit/` read-only. No KayKit character/animation.

## Unit

- Name: **Volcano Tortoise Mortar**
- Role: single largest slowest artillery, cost 4, cap 1. Long-range arcing fireball, huge shell, weak if flanked/swarmed/close. Do not change balance.
- Type: **CUSTOM** four-legged animal, simple custom skeleton, hand animations 30fps.
- Finished size: height **3.40 m** to cannon muzzle top, width **3.20 m**, length **4.60 m** nose to tail. Build at finished metres, scale 1.00.
- Triangle limit **3,000** including cannon and fireball socket mesh, aim 2,200-2,900.
- Z up, faces -Y, left +X, feet ground z0, origin centre under shell.

## Design

Chunky Toy Low-Poly Mobile Strategy style same Shark: chunky stylized low-poly, toy vinyl finish, bevelled simplified geometry, large planar facets, saturated flat colour blocking, matte stylized-PBR-lite, bold far silhouette. Huge tan tortoise, blocky stern head up front, angled black brows, white eyes, gold brow/jaw plates, dark cheek plates. Four pillar tan legs, gold knee plates, dark toe blocks. Enormous dark basalt shell made of large rock plates, glowing orange lava cracks, gold brackets around rim. Rocky volcano crater on shell with lava pool. Huge black mortar cannon mounted centre shell, angled forward/up about 38 degrees, octagonal muzzle, glowing orange bore, gold bands/rivets, side trunnion plates. Fireball projectile separate glowing orange/yellow rock ball, spawned from muzzle in game.

## Colours

| Hex | Parts |
|---|---|
| `#D9A85C` | tan head neck legs |
| `#3A3A40` | basalt shell plates cheek plates toes |
| `#242428` | cannon body dark rock shadow |
| `#FF5A00` | lava cracks crater muzzle glow fireball outer |
| `#FFB000` | lava hot centre fireball core |
| `#B7791F` | gold brackets bands brow knee plates |
| `#F4FAFF` | eyes |
| `#6B4A2F` | brown under-shell leg shadow straps |
Palette order exact.

## Images

- `00_target.png`: selected three-quarter, cannon forward-left, head up.
- `01_front.png`: authoritative front, head centre, cannon muzzle centre top.
- `02_left.png`: left side facing left, cannon forward/up, shell length.
- `03_back.png`: back shell/cannon breech/tail.
- `04_head.png`: head front/three-quarter views; third is not true back, follow 01/02 for back neck.
- `05_parts.png`: target crops head/shell/cannon/leg, detail only.
- `06_weapon.png`: cannon crop, squashed edge crop, fireball colour circle; dimensions below win.
- `07_palette.png`: exact colours.

Mismatch: lava crack pattern varies, use large readable cracks texture; rock count simplify to triangle limit.

## Joint positions

Custom skeleton bones, finished metres, faces -Y:
root 0,0,0.90; body 0,0.10,1.25; neck 0,-1.55,1.05; head 0,-1.95,1.20; leg_front_left 1.05,-1.05,0.85; leg_front_right -1.05,-1.05,0.85; leg_rear_left 1.10,1.25,0.85; leg_rear_right -1.10,1.25,0.85; tail 0,2.05,0.95; cannon_pitch 0,0.15,2.25; muzzle_socket 0,-0.95,3.20 approx after pitch, confirm visually.

## Parts table

Finished metres. Size X/Y/Z centre x/y/z. Whole leg one piece each, thickness hip0.72 knee0.66 ankle0.60. Head side outline nose-back y,z,thickness: nose -2.35,1.15,0.42; brow -2.20,1.48,0.55; crown -1.85,1.62,0.68; cheek -1.62,1.25,0.72; jaw -1.95,0.88,0.60; neck back -1.45,1.05,0.78.

| Part | Shape | Size | Centre | Colour | Bone |
|---|---|---|---|---|---|
| shell_main | huge domed faceted rock shell | 3.20,3.40,1.55 | 0,0.15,1.55 | basalt/lava cracks | body |
| shell_rim | thick rim band gold brackets | 3.30,3.50,0.34 | 0,0.15,1.02 | basalt/gold | body |
| belly | tan/brown underside | 2.35,2.90,0.70 | 0,0.10,0.82 | brown/tan | body |
| volcano_crater | rocky ring cone lava pool top | 1.85,1.85,0.75 | 0,0.25,2.28 | basalt/lava | body |
| rock_spikes | 10-14 large rock chunks around crater/shell | each 0.35-0.65 | ring crater | basalt | body |
| neck | thick tapered | 0.85,0.85,0.85 | 0,-1.62,1.05 | tan | neck |
| head | blocky tortoise head | 1.05,0.95,0.85 | 0,-2.02,1.22 | tan | head |
| brow_jaw_plates | gold plates black brows eyes | 0.95,0.18,0.55 | 0,-2.42,1.34 | gold/black/white | head |
| cheek_plate_L/R | dark faceted plates | 0.16,0.55,0.55 | ±0.56,-1.95,1.18 | basalt | head |
| leg_FL/FR/RL/RR whole | one pillar leg gold knee dark toes | 0.72,0.78,1.05 | ±1.08,-1.05 or 1.25,0.52 | tan/gold/dark | leg bones |
| tail | short tapered | 0.42,0.65,0.42 | 0,2.12,0.92 | tan/basalt | tail |
| volcano_cannon | separate object below | 1.05 diameter,2.05 long | shell centre pitch | black/gold/lava | cannon_pitch |
| fireball | separate projectile sphere rock | 0.62 diameter | muzzle socket hidden default | orange/yellow | muzzle_socket |

## Weapon

Volcano cannon included, separate object `volcano_cannon`, origin at pitch trunnion centre, barrel tip/muzzle along +Z in own space, top gold band faces -X, no cutting edge. Barrel length2.05, muzzle diameter1.05, bore0.72 glowing lava disc inside, breech diameter0.92, gold bands at muzzle/middle/breech, side trunnion plates. Mount cannon_pitch, rest angle forward/up 38 degrees from horizontal, muzzle highest point total height3.40. Attach/parent per BUILD-GUIDE custom rules; if attach_weapon() applies use it, otherwise parent bone cannon_pitch and report. Fireball separate `fireball`, origin centre, hidden in idle/move, game spawns arcing projectile from muzzle_socket; attack animation shows glow scale up in muzzle then recoil, do not bake long flight into model animation.

## Animations table

Hand-made 30fps, snappy pose-to-pose, heavy slow weight.

| Final | Length | Loop | Start / middle / end |
|---|---:|---|---|
| idle | 2.00s | yes | breathing shell rise tiny, head up blink/brow, lava glow pulse texture if possible, cannon still |
| move | 1.60s | yes | slow diagonal legs FL+RR then FR+RL, body roll, head bob, cannon sway small, feet plant no slide |
| attack | 2.20s | no | brace legs/head down slight, muzzle glow grows, fire at 1.10s recoil cannon/body back, lava flash, recover |
| reload | 2.40s | no | cannon dips, crater lava bubbles/glow rises into breech, head watches forward, cannon raises ready |
| hit | 0.80s | no | shell jolt side, head flinch, cannon wobble, lava crack flash |
| death | 2.60s | no | legs fold, shell crashes floor, head lowers side, cannon tips down, lava dims, hold final |

## Setup command

CUSTOM: `setup_unit.py` does not apply. Start new Blender file 30fps, build finished size, simple skeleton one bone per moving part. Write `units/volcano-tortoise-mortar/build_volcano_tortoise_mortar.py` using `kaykit/tools/unit_kit.py` where guide allows.

## Build steps

1. Read `kaykit/tools/BUILD-GUIDE.md` full, then `units/shark-troopers/build_shark.py`.
2. Read instructions, look every image.
3. CUSTOM new file 30fps, build script, simple skeleton.
4. Unpainted shape head/shell/cannon first, compare improve at least three times.
5. Stop show Samuel unpainted next to design, differences, wait approval.
6. Colours cannon fireball animations export checker:
```bash
/Applications/Blender.app/Contents/MacOS/Blender -b --factory-startup --python-exit-code 1 --python kaykit/tools/check_unit.py -- --file units/volcano-tortoise-mortar/work/volcano-tortoise-mortar.glb --height 3.40 --weapon volcano_cannon
```
No `--blade`. Fix FAIL, show finished, say not right/Godot untested.

## What makes this unit look right

Largest unit, huge dark lava-cracked shell, volcano crater, giant forward mortar cannon glowing muzzle, stern tan tortoise head up front, pillar legs gold brackets. Mood grumpy ancient artillery beast. Side outline: head low front, shell mountain rising middle, cannon diagonal forward/up highest, short tail back.
