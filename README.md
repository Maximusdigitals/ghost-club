# Untitled Ghost Game (prototype)

Maxwell's personal adventure/action game. Separate from Dune Wanderer, not a hackathon entry.
Local only for now. Nothing here is published.

## Run it

Serve this folder with any static server, then open it on a phone or desktop browser:

    cd ~/workspace/adventure-game
    python3 -m http.server 8000

Then open http://localhost:8000 (or the machine's LAN address on a phone).
It is plain static files, so it is ready for GitHub Pages later when Maxwell says go.
Three.js is vendored in `vendor/`, so it also works with no internet.

## What is in this build

- Vertical portrait layout. Home screen: Start Game, Character Select, Settings only.
- Settings: Sound on/off and Vocals on/off, both saved in localStorage.
  Sound is simple WebAudio effects. Vocals is saved now, voices come later.
- Character Select: 3 placeholder orbs (Orb 1/2/3) with Tap shot, Draw slash
  and Hold charge move types. The pick is saved and changes the orb in game.
- One test field: a bigger school ground at dusk in real 3D, not just a court.
  The painted court is one area inside it, with grass, paths, a parking edge,
  classroom blocks, sheds, brick school building with lit windows, clock tower
  and entrance, lamps, trees, fences and school props. Soft shadows, tone mapping.
- Environmental damage: 31 destructible school props (classroom blocks, sheds,
  trash cans, benches, planters, bike racks, cones, crates, lamps, fences,
  trees) with cracks, darkening, leaning, smoke, collapse into rubble and
  debris. Props reset on retry, next wave and restart. The prop system is
  built as scene sets: park later gets swings and toys, city later gets parked
  cars and buildings, same damage system.
- Bystanders: 10 tiny chess piece people (head on a cone body, smaller than
  the orb and the monsters, muted colors, no health bars) who wander the field
  and flee monsters, fireballs, slashes and explosions. Ambient life only.
- Playable characters are little glossy orbs (pivot 2026-12-14, so focus goes
  on abilities, not character models): cyan striped with horns, magenta spotted
  with a halo, amber swirl with a crystal shard. Rolling, squash and stretch,
  idle bob, glow trail, bright ground ring.
- Enemies are solid opaque geometric shapes, angular and matte, darker than
  the orbs so the view never intertwines: flying pyramids, tumbling
  tetrahedrons, a stomping cube, an octahedron mini boss and a spiked
  dodecahedron main boss. Glowing eyes, soft neutral ground rings. No damage numbers anywhere:
  feedback is hit flash, particles, knockback, shatter and health bars.
  Regular shapes show a thin health bar only briefly after damage, then it
  fades and vanishes. Bosses keep a steadier bar plus a thin top boss bar
  and a telegraphed pulse attack. Death shatters
  a shape into solid fragments.
- Wide gameplay camera, zoomed further out: orb small and low in frame, a big
  stretch of field visible, all 9 shapes visible at wave start.
- HUD: player health, timer, wave, shapes left, pause. Wave clear and knockout screens.
- Small ability icons on the right side (46px): Fire, Slash and Pulse.
  Fire and Slash arm a gesture ability. Pulse is the kept special with cooldown.

## Controls

- Bottom third of the screen: invisible movement joystick. Touch, hold and drag to move.
  A quick flick left or right dashes that way, with a trail.
- Top two thirds: gesture attack zone. Tap the Fire icon, then tap monsters
  or props to shoot fireballs, rapid taps fire rapidly. Tap the Slash icon,
  then draw: quick short strokes are rapid thin white curved slash lines, a
  slow long drawn line charges up (thin white meter) and releases a clean
  white destructive slash that can destroy buildings it crosses. Fireballs
  are compact flames with ember trails and a small fire explosion on impact.
- Desktop fallback: WASD or arrows to move, mouse click and draw to attack,
  Shift or double-tap A/D to dash, 1 for Fire, 2 for Slash, 3 for Pulse,
  Esc to pause.

## Where to edit

Orb setups live in the `CHARACTERS` array near the top of the script in
`index.html`: name, move type, pattern, feature, speed, power, colors, special
names. Add an orb by adding one object. Enemy shape stats live in `MONSTER_TYPES`.

## Placeholder vs real

Placeholder: the working title (Ghost Club), orb names and looks, special names,
the single test arena, enemy shape designs, wave layout, all numbers.
Real: the layout, controls, gesture abilities, environmental damage, bystanders, dash, settings saving,
character select system, health/timer/wave loop.

## Verify

    node verify.mjs

Clicks through every screen at 390x844, checks settings saving, character pick,
movement, fireball damage, rapid slash damage, charged slash building destruction, dash, Pulse cooldown, prop reset, pause, no damage numbers, and health bars appearing then fading, and writes
screenshots to `screenshots/`. It uses the Playwright install from the
dune-wanderer project. Phone feel still needs Maxwell's own playtest.
