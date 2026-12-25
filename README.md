# Four units: build instructions for OpenCode

This repo holds the designs and build instructions for four game units. It is **not** the game project. Build inside the game project, which has the `kaykit/` folder and the `units/shark-troopers/` example.

| Unit | Instructions | Weapon |
|---|---|---|
| Raptor Axe Leapers | `units/raptor-axe-leapers/README-OPENCODE.md` | huge axe |
| Armoured Bulls | `units/armoured-bulls/README-OPENCODE.md` | hammer and tower shield |
| Capybara Tank | `units/capybara-tank/README-OPENCODE.md` | cannon and mini capybara projectile |
| Volcano Tortoise Mortar | `units/volcano-tortoise-mortar/README-OPENCODE.md` | cannon and fireball |

Each unit folder also has 8 reference images in `images/`.

## 1. Check before starting

Stop and tell the user if any of these is missing:

- You are in the game project: `kaykit/tools/BUILD-GUIDE.md`, `kaykit/tools/unit_kit.py`, `kaykit/tools/setup_unit.py`, `kaykit/tools/check_unit.py`, `kaykit/tools/preview_unit.py` and `units/shark-troopers/build_shark.py` all exist.
- Blender runs. The unit instructions expect `/Applications/Blender.app/Contents/MacOS/Blender`. If it is somewhere else, use that path instead.
- Your model can look at images. The work depends on comparing renders with the designs.

## 2. Copy the units into the game project

Download this repo to a folder **outside** the game project. For each of the four units, check whether `units/[unit-name]` already exists in the game project:

- **It does not exist:** copy that unit's folder there.
- **It already exists:** do not change or overwrite it. Stop for that unit and ask the user. Keep the other units going.

## 3. Build all four at the same time

Run four parallel workers, one per unit, started together. Do not queue them one after another. If you cannot run four at once, say so before building.

- Each worker writes only inside its own `units/[unit-name]` folder. If you use git worktrees, first make sure each one contains `kaykit/` and that unit's folder.
- Run each Blender build as its own background process with its own `.blend` file.
- Treat `kaykit/` and `units/shark-troopers/` as read-only.
- Do not change game balance, unit names, weapons or designs.

Each worker:

1. Reads `kaykit/tools/BUILD-GUIDE.md` in full, then `units/shark-troopers/build_shark.py`.
2. Reads its unit's `README-OPENCODE.md` in full and looks at every image.
3. Builds the unpainted model, weapons included.
4. Renders it, compares it with the designs and improves it. Repeat at least **three** times.

## 4. STOP for approval

Stop all four before colours, animations and final export. Show the user, for **all four** units:

- images of the unpainted model next to its design (`images/00_target.png` and `images/01_front.png`), including a side view next to `images/02_left.png`
- what is still different from the design
- what changed in each of the three or more improvement rounds
- the folder path, the build or checker status so far, and any failure or blocker
- whether the four really ran at the same time

Then wait. Continue a unit to colours, animations and export only after the user approves **that unit**.

## 5. Known problems in the unit instructions

The unit instructions are unchanged, so these are still in them. Keep the overall finished sizes, adjust the parts to fit, and report every adjustment at the stop point.

- **Volcano Tortoise Mortar, height:** the listed `muzzle_socket` puts the top of the cannon at about 3.6 m, but the finished height is 3.40 m. Lower or slide back the cannon, keeping the 38 degree angle.
- **Volcano Tortoise Mortar, length:** the parts add up to about 4.95 m from nose to tail, but the finished length is 4.60 m.
- **Volcano Tortoise Mortar, head images:** all three heads in `04_head.png` show the same angle. Use `01_front.png` and `02_left.png` for the front and side.
- **Capybara Tank, length:** the parts add up to about 3.9 m from cannon tip to rear, but the finished length is 4.60 m.
- **Capybara Tank, cannon position:** the text says the cannon is below the chin, but `01_front.png` and `02_left.png` show it coming out of the open mouth. Follow the images, because the instructions say `01_front` decides the look. Point this out at the stop point.
- **Raptor Axe Leapers, rider legs:** the parts table uses rider leg bones that have no listed positions. Place them from the images.
- **Raptor Axe Leapers, axe bone:** the parts table says `handslot.r`, but the bone list calls it `rider_handslot.r`. Use `rider_handslot.r`.
