# Tiny Deity (working title)

A small VR god game prototype for Meta Quest, built with three.js and WebXR.
You look after a tiny planet and win its villagers over with rain, lightning,
a hand that lifts and throws them, and new huts for your followers.

## Play

Open the GitHub Pages link for this repo in the Meta Quest Browser and tap
**Enter VR** (or **Mixed reality** on Quest 3 for passthrough). It also plays
in a desktop browser with a mouse.

## Controls

- **Quest controllers:** trigger uses the current power, grip and drag turns
  the world, thumbstick spins it, A/X and B/Y switch powers, pressing the
  thumbstick recenters.
- **Hand tracking:** point and pinch to use a power, pinch the orbs below the
  planet to switch powers, and pinch empty ground with the Hand to turn the world.
- **Desktop:** left mouse uses the power, right drag turns the world, scroll
  zooms, keys 1 to 4 pick a power.

## Powers

1. **Hand:** pick up a villager and hold them to win them over, or throw them.
2. **Rain:** waters fields and soaks wanderers until they join you.
3. **Lightning:** costs 5 faith; a near miss impresses people, a direct hit does not.
4. **Hut:** costs 25 faith and brings a field and two new followers.

Everything is in `index.html`; three.js loads from the jsDelivr CDN.
