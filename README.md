# Untitled Ghost Game (prototype)

Maxwell's personal adventure/action game. Separate from Dune Wanderer, not a
hackathon entry. Live at https://maximusdigitals.github.io/ghost-club/
(repo Maximusdigitals/ghost-club). Local build in this folder; parent pushes
with Maxwell watching.

## Run it

Serve this folder with any static server, then open it on a phone or desktop:

    cd ~/workspace/adventure-game
    python3 -m http.server 8000

Plain static files, GitHub Pages ready. Three.js is vendored in `vendor/`.

## Level 1: School Grounds (first crossover)

A progressing level, not waves. About 5 minutes normal, about 3 skilled.
Journey north through zones: The Gate, The Court, Classroom Blocks, The
Keeper (mini boss), School Steps, The Warden (main boss). Clear a zone, the
white gate line opens, objective line tells you where to push. Level clear
screen shows time and shapes cleared, Level 2 The Park teaser unlocks, and
progress plus best time save in localStorage. Death retries the current zone.

Story: solid shapes are taking over places people love, one location at a
time, all in the same city. Each orb has their own arc; crossover levels
bring them to the same place. Level 1 is the first crossover: all three
arrive at the school gate for different reasons. Story only before and
after the level: intro talk at the gate (warnings about the court,
classrooms, Keeper and Warden folded in), then pure play with no dialogue
boxes, pauses or barks, then outro talk after the Warden falls, with the
shapes fleeing to the Park. Intro and outro shift by picked orb. Death
retry goes straight back to the zone with no story replay. No orb names
yet: UI and dialogue use power labels. Story bible: `STORY.md`. All lines
live in the `STORY` data in `index.html`, easy to rewrite.

## Orbs and powers (unique sets, icons change per orb)

- Slash-Fire (cyan, horns): thin white curved slash (rapid lines, slow long
  line charges a destructive slash) plus small fire explosion fireballs.
- Magnet (magenta, halo): Magnetize. Tap a thing, it glows red with sparks.
  Tap a second thing, it glows blue. A thin lightning link pulls them
  together; farther apart means a harder smash. Enemy to enemy, enemy to
  prop, prop to prop, or enemy to a ground anchor. Heavy buildings anchor,
  bosses drag slow and take reduced collision damage.
- Swap-Bomber (amber, crystal): Swap trades places with a monster and leaves
  a blinking bomb on it (bosses resist: orb blinks to their side, bomb stays
  where the orb was, boss bomb damage reduced). Plant: tap up to 4 points,
  the orb dashes point to point leaving blinking bombs, counter pips on the
  icon, then cooldown. At full aura the Swap icon becomes Nuke: a giant bomb
  at the field centre, wide shockwave, consumes all aura.
- Pulse for every orb: shockwave ring and particles in the orb colour,
  knockback focused, modest damage, cooldown.
- Aura energy: hold the energy ball button to charge. Aura flames rise in
  the orb colour, ground ring expands, meter and ball fill, tiers at about
  a third, two thirds and full. More aura means harder attacks (up to about
  2.5x, bombs capped lower); attacks spend aura, it decays slowly, getting
  hit loses some, and charging slows movement and blocks attacks.

## World

- Real 3D school field at dusk: court as one area, grass, paths, parking
  edge, classroom blocks, sheds, school building with clock tower, lamps,
  trees, fences. 31 destructible school props with cracks, leaning, smoke,
  rubble. Prop system is scene sets: park gets swings and toys later, city
  gets parked cars and buildings.
- Enemies are solid opaque shapes: flying pyramids, tumbling tetrahedrons,
  stomping cubes, octahedron Keeper, spiked dodecahedron Warden. No damage
  numbers. Thin health bars appear on damage then fade; boss bars stay.
- 10 tiny chess piece bystanders flee the action. Companions appear beside
  you during dialogue. Pristine indie style throughout; magnet red and blue
  marks are the one deliberate colour pop.

## Controls

- Bottom third: invisible joystick, hold and drag to move, flick to dash.
- Top two thirds: tap or draw per armed ability icon on the right.
- Hold the Aura ball to charge. Desktop: WASD, mouse, 1 and 2 arm powers,
  3 Pulse, hold C for aura, Shift or double tap A/D to dash, Esc pause.
- Settings: Sound and Vocals toggles saved; vocals gates dialogue blips.

## Placeholder vs real

Placeholder: title (Ghost Club), orb looks, all balance numbers, story lines,
Level 2 Park (teaser only). Real: layout, controls, level progression,
dialogue system, unique power sets, aura, destructibles, bystanders, saves.

## Verify

    node verify.mjs

Plays Level 1 end to end headless at 390x844 (test hooks for zone kills),
checks intro dialogue advance and skip before play, zero dialogue or barks
during zones and boss fights, outro dialogue before the clear screen,
crossover variants, icon sets per orb,
aura charging, magnetize distance scaling and prop pairing, pulse knockback,
swap, plant and nuke, bosses in order, level clear and saved progress, no
damage numbers, zero console errors. Screenshots land in `screenshots/`.
Phone gesture feel and real pacing still need Maxwell's playtest.
